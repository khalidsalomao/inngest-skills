---
name: inngest-middleware
description: Use when adding cross-cutting concerns to durable functions — structured logging or tracing across all functions, error tracking with Sentry, payload encryption for sensitive data, dependency injection of clients (DB, Stripe, etc.) into function handlers, custom telemetry, or behavior that should apply uniformly across many functions. Covers Inngest middleware lifecycle, creating custom middleware, dependencyInjectionMiddleware, @inngest/middleware-encryption, @inngest/middleware-sentry, and custom middleware patterns.
---

# Inngest Middleware

Master Inngest middleware to handle cross-cutting concerns like logging, error tracking, dependency injection, and data transformation. Middleware runs at key points in the function lifecycle, enabling powerful patterns for observability and shared functionality.

> **These skills are focused on TypeScript.** For Python or Go, refer to the [Inngest documentation](https://www.inngest.com/llms.txt) for language-specific guidance. Core concepts apply across all languages.

> **Note:** v4 replaced the v3 `InngestMiddleware` object API with classes that extend `Middleware.BaseMiddleware`. Code that imports `InngestMiddleware` is v3 and fails in v4. If migrating from v3, consult the [migration guide](https://www.inngest.com/docs-markdown/reference/typescript/v4/migrations/v3-to-v4) for details on breaking changes.

> **⚠ For Realtime use the `inngest-realtime` skill, NOT this one.** Inngest v3 used `realtimeMiddleware()` from `@inngest/realtime` to inject a `publish` arg into function handlers. **v4 ships realtime natively** — `step.realtime.publish` is built-in, no middleware required. Do NOT install `@inngest/realtime` on a v4 project (it's a v3-era package and produces `TypeError: Cls is not a constructor` at runtime). See the `inngest-realtime` skill for the v4 pattern.

## What is Middleware?

Middleware allows code to run at various points in an Inngest client's lifecycle - during function execution, event sending, and more. Think of middleware as hooks into the Inngest execution pipeline.

**When to use middleware:**

- **Observability:** Add logging, tracing, or metrics
- **Dependency injection:** Share client instances across functions
- **Data transformation:** Encrypt/decrypt, validate, or enrich data
- **Error handling:** Custom error tracking and alerting
- **Authentication:** Validate user context or permissions

## Middleware Lifecycle

Middleware can be registered at **client-level** (affects all functions) or **function-level** (affects specific functions).

### Execution Order

```typescript
const inngest = new Inngest({
  id: "my-app",
  middleware: [
    loggingMiddleware, // Runs 1st
    errorMiddleware // Runs 2nd
  ]
});

inngest.createFunction(
  {
    id: "example",
    middleware: [
      authMiddleware, // Runs 3rd
      metricsMiddleware // Runs 4th
    ],
    triggers: [{ event: "test" }]
  },
  async () => {
    /* function code */
  }
);
```

**Order matters:** Client middleware runs first, then function middleware, in the order specified.

## Creating Custom Middleware

### Basic Middleware Structure

```typescript
import { Inngest, Middleware } from "inngest";

class LoggingMiddleware extends Middleware.BaseMiddleware {
  readonly id = "logging";

  // When a run starts. Can repeat if the run starts with parallel steps
  onRunStart({ ctx, fn }: Middleware.OnRunStartArgs) {
    this.client.logger.info(
      { functionId: fn.id(), eventName: ctx.event.name, runId: ctx.runId },
      "Function starting"
    );
  }

  onRunComplete({ ctx, fn }: Middleware.OnRunCompleteArgs) {
    this.client.logger.info(
      { functionId: fn.id(), runId: ctx.runId },
      "Function completed"
    );
  }

  // isFinalAttempt is false when the run will be retried
  onRunError({ ctx, fn, error, isFinalAttempt }: Middleware.OnRunErrorArgs) {
    this.client.logger.error(
      { functionId: fn.id(), runId: ctx.runId, err: error, isFinalAttempt },
      "Function failed"
    );
  }

  // Return the arg, modified or not
  transformSendEvent(arg: Middleware.TransformSendEventArgs) {
    this.client.logger.info(
      { events: arg.events.map((e) => e.name) },
      "Sending events"
    );
    return arg;
  }
}

// Pass the class, not an instance. Inngest creates one per request.
const inngest = new Inngest({ id: "my-app", middleware: [LoggingMiddleware] });
```

Hooks come in three kinds:

- `on*` hooks observe. Errors they throw are logged and do not fail the run.
- `transform*` hooks return the arg, changed or not.
- `wrap*` hooks call `next()` and return its result. Catch errors from your own code in them: in `wrapStepHandler` an uncaught error re-runs a completed step, and in `wrapStep` it can hang the request. In `wrapStep` and `wrapFunctionHandler`, `next()` may never resolve, so put no required cleanup after it.

See [Middleware lifecycle](https://www.inngest.com/docs-markdown/reference/typescript/v4/middleware/lifecycle) for when each hook runs, or the doc comments on `Middleware.BaseMiddleware` in the installed package.

### Python Implementation

Python middleware follows a similar pattern. See [Dependency Injection Reference](./references/dependency-injection.md) for complete Python examples.

## Dependency Injection

Share expensive or stateful clients across all functions. **See [Dependency Injection Reference](./references/dependency-injection.md) for detailed patterns.**

### Quick Example - Built-in DI

```typescript
import { Inngest, dependencyInjectionMiddleware } from "inngest";
import OpenAI from "openai";
import { PrismaClient } from "@prisma/client";

const inngest = new Inngest({
  id: 'my-app',
  middleware: [
    dependencyInjectionMiddleware({
      openai: new OpenAI(),
      db: new PrismaClient(),
    }),
  ],
});

// Functions automatically get injected dependencies
inngest.createFunction(
  { id: "ai-summary", triggers: [{ event: "document/uploaded" }] },
  async ({ event, step, openai, db }) => {
    // Use dependencies inside steps, so a retry does not repeat finished work
    const summary = await step.run("summarize", async () => {
      const completion = await openai.chat.completions.create({
        messages: [{ role: "user", content: event.data.content }],
        model: "gpt-4",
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
  }
);
```

## Middleware Packages

Beyond `dependencyInjectionMiddleware` (built-in, shown above), Inngest provides official middleware as **separate packages**. **See [Middleware Reference](./references/built-in-middleware.md) for complete details.**

### Encryption Middleware

```bash
npm install @inngest/middleware-encryption
```

```typescript
import { encryptionMiddleware } from "@inngest/middleware-encryption";

const inngest = new Inngest({
  id: "my-app",
  middleware: [
    encryptionMiddleware({
      key: process.env.ENCRYPTION_KEY
    })
  ]
});
```

Automatically encrypts all step data, function output, and event `data.encrypted` field. Supports key rotation via `fallbackDecryptionKeys`.

### Sentry Error Tracking

```bash
npm install @inngest/middleware-sentry
```

```typescript
import * as Sentry from "@sentry/node";
import { sentryMiddleware } from "@inngest/middleware-sentry";

Sentry.init({
  /* your Sentry config */
});

const inngest = new Inngest({
  id: "my-app",
  middleware: [sentryMiddleware()]
});
```

Captures exceptions, adds tracing to each function run, and includes function ID and event names as context. It also sends the full decrypted event to Sentry as the `inngest.event` attribute. If events hold private data, remove it with `beforeSendSpan` (Sentry 9 or later), because `beforeSend` never sees it. Requires `@sentry/*@>=8.0.0`.

## Common Middleware Patterns

### Metrics and Performance Tracking

```typescript
import { Middleware } from "inngest";
import { metrics } from "./metrics"; // your metrics client

// metrics calls must not throw, or the step runs again
class MetricsMiddleware extends Middleware.BaseMiddleware {
  readonly id = "metrics";

  // Once per step attempt, for step.run and step.sendEvent
  async wrapStepHandler({ ctx, fn, next }: Middleware.WrapStepHandlerArgs) {
    const tags = { function: fn.id(), event: ctx.event.name };
    const startTime = Date.now();
    try {
      const output = await next();
      metrics.increment("inngest.step.completed", { ...tags, status: "success" });
      return output;
    } catch (error) {
      metrics.increment("inngest.step.completed", { ...tags, status: "error" });
      throw error;
    } finally {
      metrics.histogram("inngest.step.duration", Date.now() - startTime, tags);
    }
  }
}
```

### Advanced Patterns

**Authentication:** Validate tokens and inject user context
**Conditional logic:** Apply middleware based on event type or function
**Circuit breakers:** Prevent cascading failures from external services

### Configuration-Based Middleware

To make middleware configurable, write a function that takes the options and returns the class, as `encryptionMiddleware` does.

## Best Practices

### Design Principles

1. **Keep middleware focused:** One concern per middleware
2. **Handle errors gracefully:** Don't let middleware crash functions
3. **Consider performance:** Middleware runs on every execution
4. **Use proper typing:** Let TypeScript infer middleware types
5. **Test thoroughly:** Middleware affects all functions that use it

### Common Use Cases to Implement

- **Retry logic** for transient failures
- **Circuit breakers** for external service calls
- **Request/response logging** for debugging
- **User context enrichment** from external sources
- **Feature flags** for gradual rollouts
- **Custom authentication** and authorization checks

**More detail:**

- [Creating middleware](https://www.inngest.com/docs-markdown/durable-execution/guides-and-advanced/middleware/creating-middleware), the official v4 guide
- [Dependency Injection Reference](./references/dependency-injection.md)
- [Built-in Middleware Reference](./references/built-in-middleware.md)
