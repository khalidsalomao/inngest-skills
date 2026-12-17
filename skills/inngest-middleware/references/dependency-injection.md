# Dependency Injection with Inngest Middleware

Detailed patterns for sharing expensive or stateful clients across all functions using Inngest middleware.

## Built-in Dependency Injection (TypeScript)

Inngest provides built-in dependency injection middleware that automatically injects dependencies into function contexts:

```typescript
import { Inngest, dependencyInjectionMiddleware } from "inngest";
import OpenAI from "openai";
import { PrismaClient } from "@prisma/client";
import { createClient } from "redis";

const redis = createClient({ url: process.env.REDIS_URL });
await redis.connect();

const inngest = new Inngest({
  id: "my-app",
  middleware: [
    dependencyInjectionMiddleware({
      openai: new OpenAI({
        apiKey: process.env.OPENAI_API_KEY
      }),
      db: new PrismaClient(),
      redis
    })
  ]
});

// Functions automatically get injected dependencies
inngest.createFunction(
  { id: "ai-summary", triggers: [{ event: "document/uploaded" }] },
  async ({ event, step, openai, db, redis }) => {
    // Use dependencies inside steps, so a retry does not repeat finished work
    const summary = await step.run("summarize", async () => {
      const completion = await openai.chat.completions.create({
        messages: [{ role: "user", content: event.data.content }],
        model: "gpt-4"
      });
      return completion.choices[0].message.content;
    });

    // Return nothing, so the updated row is not stored as step output
    await step.run("save-summary", async () => {
      await db.document.update({
        where: { id: event.data.documentId },
        data: { summary }
      });
    });

    // Cache the result
    await step.run("cache-summary", () =>
      redis.setEx(`summary:${event.data.documentId}`, 3600, summary ?? "")
    );
  }
);
```

## Custom Dependency Injection

When a dependency depends on the event, add it to `ctx` in `transformFunctionInput`. This hook runs on every request, so create expensive clients outside the class. An error thrown here fails the attempt without calling `onRunError`.

```typescript
import { Inngest, Middleware, NonRetriableError } from "inngest";
import { getApiClient } from "./api-client"; // returns a shared client per region

class RegionalClientMiddleware extends Middleware.BaseMiddleware {
  readonly id = "regional-client";

  transformFunctionInput(arg: Middleware.TransformFunctionInputArgs) {
    const region = arg.ctx.event.data?.region;
    const api = region ? getApiClient(region) : undefined;
    return { ...arg, ctx: { ...arg.ctx, api } };
  }
}

const inngest = new Inngest({
  id: "my-app",
  middleware: [RegionalClientMiddleware]
});

// `api` is typed in the handler, including `undefined`
inngest.createFunction(
  { id: "sync-order", triggers: [{ event: "order/created" }] },
  async ({ event, step, api }) => {
    if (!api) throw new NonRetriableError("Event has no region");
    await step.run("sync", () => api.sync(event.data.orderId));
  }
);
```

See [Dependency injection](https://www.inngest.com/docs-markdown/durable-execution/guides-and-advanced/middleware/dependency-injection) for the official class example.

## Python Dependency Injection

Implement dependency injection in Python using custom middleware:

```python
import inngest
import typing
from openai import OpenAI
from sqlalchemy import create_engine
from redis import Redis

class DependencyMiddleware(inngest.Middleware):
    def __init__(
        self,
        client: inngest.Inngest,
        raw_request: object,
    ) -> None:
        # Initialize shared dependencies once
        self.openai = OpenAI(api_key=os.environ["OPENAI_API_KEY"])
        self.db_engine = create_engine(os.environ["DATABASE_URL"])
        self.redis = Redis.from_url(os.environ["REDIS_URL"])

    def transform_input(
        self,
        ctx: inngest.Context,
        fn: inngest.Function,
        steps: typing.Any,
    ) -> None:
        # Inject dependencies into context
        ctx.openai = self.openai  # type: ignore
        ctx.db = self.db_engine   # type: ignore
        ctx.redis = self.redis    # type: ignore

# Create client with dependency injection
inngest_client = inngest.Inngest(
    app_id="my_app",
    middleware=[DependencyMiddleware],
)

@inngest_client.create_function(
    fn_id="ai-analysis",
    trigger=inngest.TriggerEvent(event="data/uploaded"),
)
async def analyze_data(ctx: inngest.Context, step: inngest.StepTools):
    # Use injected dependencies
    analysis = await ctx.openai.chat.completions.create(
        messages=[{"role": "user", "content": ctx.event.data.text}],
        model="gpt-4",
    )

    # Store result in database
    with ctx.db.begin() as conn:
        conn.execute(
            "INSERT INTO analyses (id, content, result) VALUES (%s, %s, %s)",
            (ctx.run_id, ctx.event.data.text, analysis.choices[0].message.content)
        )

    # Cache result
    ctx.redis.setex(
        f"analysis:{ctx.run_id}",
        3600,
        analysis.choices[0].message.content
    )

    return {"analysis": analysis.choices[0].message.content}
```

## Best Practices

### Resource Management

- **Pool connections**: Use connection pools for databases
- **Reuse instances**: Don't create new clients on every function call
- **Handle cleanup**: Close connections in your own shutdown code. TypeScript v4 middleware has no teardown hook

### Testing

Pass fakes to `dependencyInjectionMiddleware` on a test client, the same way as real clients.
