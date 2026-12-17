# Dependency Injection with Inngest Middleware

Detailed patterns for sharing expensive or stateful clients across all functions using Inngest middleware.

## Built-in Dependency Injection (TypeScript)

Inngest provides built-in dependency injection middleware that automatically injects dependencies into function contexts:

```typescript
import { dependencyInjectionMiddleware } from "inngest";
import OpenAI from "openai";
import { PrismaClient } from "@prisma/client";
import { createClient } from "redis";

const inngest = new Inngest({
  id: "my-app",
  middleware: [
    dependencyInjectionMiddleware({
      openai: new OpenAI({
        apiKey: process.env.OPENAI_API_KEY
      }),
      db: new PrismaClient(),
      redis: createClient({
        host: process.env.REDIS_HOST,
        port: process.env.REDIS_PORT
      })
    })
  ]
});

// Functions automatically get injected dependencies
inngest.createFunction(
  { id: "ai-summary", triggers: [{ event: "document/uploaded" }] },
  async ({ event, openai, db, redis }) => {
    // All dependencies available in function context
    const summary = await openai.chat.completions.create({
      messages: [{ role: "user", content: event.data.content }],
      model: "gpt-4"
    });

    await db.document.update({
      where: { id: event.data.documentId },
      data: { summary: summary.choices[0].message.content }
    });

    // Cache the result
    await redis.setex(
      `summary:${event.data.documentId}`,
      3600,
      summary.choices[0].message.content
    );
  }
);
```

## Custom Dependency Injection

When a dependency depends on the event or needs setup of its own, add it to `ctx` in `transformFunctionInput`. This hook runs on every request of every function on the client, so create expensive clients once outside the class and allow for events that lack the field you read. An error thrown here fails the attempt without calling `onRunError`.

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
