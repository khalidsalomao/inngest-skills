# Inngest Middleware Reference

Inngest provides `dependencyInjectionMiddleware` as a built-in export from the `inngest` package. Encryption and Sentry middleware are available as **separate packages** that must be installed independently.

> **Important:** `encryptionMiddleware` is from `@inngest/middleware-encryption` and `sentryMiddleware` is from `@inngest/middleware-sentry` — they are **not** exported from the core `inngest` package.

## Encryption Middleware (`@inngest/middleware-encryption`)

Install the package:

```bash
npm install @inngest/middleware-encryption
```

```typescript
import { Inngest } from "inngest";
import { encryptionMiddleware } from "@inngest/middleware-encryption";

const inngest = new Inngest({
  id: "my-app",
  middleware: [
    encryptionMiddleware({
      key: process.env.ENCRYPTION_KEY, // Encryption key from environment
    })
  ]
});
```

**What gets encrypted by default:**
- All step data
- All function output
- Event data in the `data.encrypted` field (customizable via `eventEncryptionField`)

**Additional options:**
- `eventEncryptionField`: Customize which event data field to encrypt (default: `data.encrypted`)
- `decryptOnly`: Disable encryption while maintaining decryption for migration scenarios
- `fallbackDecryptionKeys`: Array of previous keys for key rotation support

```typescript
// Key rotation example
encryptionMiddleware({
  key: process.env.NEW_ENCRYPTION_KEY,
  fallbackDecryptionKeys: [process.env.OLD_ENCRYPTION_KEY],
})
```

## Sentry Middleware (`@inngest/middleware-sentry`)

Install the package:

```bash
npm install @inngest/middleware-sentry
```

Version 1 requires `inngest` v4 and Sentry 8 or later.

```typescript
import * as Sentry from "@sentry/node";
import { Inngest } from "inngest";
import { sentryMiddleware } from "@inngest/middleware-sentry";

Sentry.init({
  dsn: process.env.SENTRY_DSN,
  environment: process.env.NODE_ENV,
});

const inngest = new Inngest({
  id: "my-app",
  middleware: [sentryMiddleware()]
});
```

**What it provides:**
- Captures exceptions for reporting
- Adds tracing to each function run
- Includes context like function ID and event names with each exception and trace

## Custom Error Tracking

Without Sentry, extend `Middleware.BaseMiddleware` and report from `onRunError` or `onStepError`. Check `isFinalAttempt` to skip errors that Inngest will retry. The logging example in [SKILL.md](../SKILL.md) shows the class form, and [Creating middleware](https://www.inngest.com/docs-markdown/durable-execution/guides-and-advanced/middleware/creating-middleware) covers the other hooks.

## Combining Middleware

Use multiple middleware together:

```typescript
import { Inngest, dependencyInjectionMiddleware } from "inngest";
import { encryptionMiddleware } from "@inngest/middleware-encryption";
import { sentryMiddleware } from "@inngest/middleware-sentry";

const inngest = new Inngest({
  id: "my-app",
  middleware: [
    // Order matters - dependencies first (built-in export from "inngest")
    dependencyInjectionMiddleware({
      db: new PrismaClient(),
      redis: createRedisClient()
    }),

    // Then encryption for data protection (from "@inngest/middleware-encryption")
    encryptionMiddleware({
      key: process.env.ENCRYPTION_KEY,
    }),

    // Finally error tracking (from "@inngest/middleware-sentry"). It sends the decrypted event
    sentryMiddleware()
  ]
});
```

## Best Practices

### Middleware Ordering

1. **Dependencies first** - Inject services other middleware might need
2. **Data transformation** - Encryption, validation, enrichment
3. **Observability** - Logging, metrics, error tracking
4. **Business logic** - Custom middleware for specific use cases

### Error Handling

- Always wrap error tracking in try-catch blocks
- Don't let middleware errors crash your functions
- Log middleware failures for debugging
- Provide fallbacks when external services are unavailable

### Performance Considerations

- Built-in middleware is optimized for common use cases
- Custom middleware should be lightweight and fast
- Consider the overhead of external API calls in middleware
- Use caching and connection pooling appropriately
