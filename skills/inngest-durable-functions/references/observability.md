# Observability and Extended Traces

Comprehensive guide to monitoring, tracing, and observing Inngest functions with OpenTelemetry integration.

## Extended Traces Setup

### Basic Extended Traces Configuration

```typescript
// IMPORTANT: Import and run extendedTracesMiddleware() FIRST
import { extendedTracesMiddleware } from "inngest/experimental";
const extendedTraces = extendedTracesMiddleware();

// Then import everything else
import { Inngest } from "inngest";

const inngest = new Inngest({
  id: "my-app",
  middleware: [extendedTraces]
});
```

### Advanced Extended Traces Configuration

```typescript
import { extendedTracesMiddleware } from "inngest/experimental";
import { PrismaInstrumentation } from "@prisma/instrumentation";

const extendedTraces = extendedTracesMiddleware({
  // Provider behavior options
  behaviour: "auto", // "auto" | "extendProvider" | "createProvider" | "off"

  // Custom instrumentations
  instrumentations: [
    new PrismaInstrumentation()
    // Add other custom instrumentations
  ]
});

export const inngest = new Inngest({
  id: "my-app",
  middleware: [extendedTraces]
});
```

### Integration with Existing Providers (Sentry Example)

```typescript
import * as Sentry from "@sentry/node";
import { extendedTracesMiddleware } from "inngest/experimental";

// Initialize Sentry first
Sentry.init({
  dsn: process.env.SENTRY_DSN,
  tracesSampleRate: 1.0
});

// Extended traces will extend Sentry's provider
const extendedTraces = extendedTracesMiddleware({
  behaviour: "auto" // Will extend Sentry's existing provider
});

export const inngest = new Inngest({
  id: "my-app",
  middleware: [extendedTraces]
});
```

### Manual Provider Integration

```typescript
import { Inngest } from "inngest";
import {
  extendedTracesMiddleware,
  InngestSpanProcessor
} from "inngest/experimental";
import { BasicTracerProvider } from "@opentelemetry/sdk-trace-base";
import { NodeSDK } from "@opentelemetry/auto-instrumentations-node";

// Create client with disabled auto-instrumentation
export const inngest = new Inngest({
  id: "my-app",
  middleware: [
    extendedTracesMiddleware({
      behaviour: "off" // Don't auto-instrument
    })
  ]
});

// Manually create and configure provider
const provider = new BasicTracerProvider({
  spanProcessors: [
    new InngestSpanProcessor(inngest) // Add Inngest span processor
  ]
});

// Register the provider
provider.register();

// Initialize Node SDK with custom provider
const sdk = new NodeSDK({
  traceExporter: yourTraceExporter
});

sdk.start();
```

## Automatic Instrumentation Coverage

Extended traces automatically instruments these libraries when creating a new provider:

### Network and HTTP

- `http` and `https` (Node.js built-in)
- `undici` (Node.js global fetch API)
- `@grpc/grpc-js`

### Databases

- `mongodb`
- `mongoose`
- `pg` (PostgreSQL)
- `mysql` and `mysql2`
- `redis` and `ioredis`
- `cassandra-driver`
- `knex`

### Web Frameworks

- `express`
- `koa`
- `@hapi/hapi`
- `restify`
- `connect`
- `@nestjs/core`

### Message Queues

- `amqplib`
- `kafkajs`

### Cloud Services

- `@aws-sdk/client-*` (AWS SDK v3)

### Logging

- `winston`
- `pino`
- `bunyan`

### Other

- `dns` and `net` (Node.js built-in)
- `fs` (Node.js built-in)
- `dataloader`
- `generic-pool`
- `memcached`
- `socket.io`

## Logging Best Practices

**Tip**: Use a logger with `.child()`, such as Pino or Bunyan, to get run metadata on every line automatically. A wrapped Winston logger has no `.child()`, so log `runId` yourself.

### Logger Configuration with Extended Traces

```typescript
import winston from "winston";
import { Inngest, wrapStringFirstLogger } from "inngest";
import { extendedTracesMiddleware } from "inngest/experimental";

// Configure Winston with JSON format for structured logging
const logger = winston.createLogger({
  level: "info",
  exitOnError: false,
  format: winston.format.combine(
    winston.format.timestamp(),
    winston.format.errors({ stack: true }),
    winston.format.json()
  ),
  transports: [
    new winston.transports.Console(),
    new winston.transports.File({ filename: "app.log" })
  ]
});

// Enable extended traces
const extendedTraces = extendedTracesMiddleware();

export const inngest = new Inngest({
  id: "my-app",
  logger: wrapStringFirstLogger(logger), // v4 logs (fields, message), Winston expects (message, fields)
  middleware: [extendedTraces]
});
```

### Function Logging Patterns

```typescript
const observableFunction = inngest.createFunction(
  { id: "observable-function", triggers: [{ event: "process/observable" }] },
  async ({ event, step, logger, runId }) => {
    logger.info({
      eventId: event.id,
      runId
    }, "Function started");

    const userData = await step.run("fetch-user-data", async () => {
      logger.info({
        userId: event.data.userId
      }, "Fetching user data");

      const data = await userService.getUser(event.data.userId);

      logger.info({
        userId: data.id,
        userType: data.type,
        dataSize: JSON.stringify(data).length
      }, "User data fetched");

      return data;
    });

    const result = await step.run("process-data", async () => {
      // Using Date.now() within a step is OK!
      const startTime = Date.now();

      try {
        const processed = await dataProcessor.process(userData);

        logger.info({
          processingTime: Date.now() - startTime,
          resultSize: processed.length
        }, "Data processing completed");

        return processed;
      } catch (error) {
        logger.error({
          processingTime: Date.now() - startTime,
          error: error.message,
          userId: userData.id
        }, "Data processing failed");
        throw error;
      }
    });

    logger.info({
      totalExecutionTime: Date.now() - event.ts,
      stepsExecuted: 2,
      resultCount: result.length
    }, "Function completed successfully");

    return result;
  }
);
```

### Structured Logging with Correlation IDs

```typescript
const correlatedLogging = inngest.createFunction(
  { id: "correlated-logging", triggers: [{ event: "process/correlated" }] },
  async ({ event, step, logger, runId }) => {
    // Create correlation context
    const correlationId = event.data.correlationId || runId;
    const baseContext = {
      correlationId,
      userId: event.data.userId,
      requestId: event.data.requestId,
      runId
    };

    logger.info(baseContext, "Starting correlated process");

    const step1Result = await step.run("external-api-call", async () => {
      logger.info({
        ...baseContext,
        step: "external-api-call",
        endpoint: "/api/user-data"
      }, "Calling external API");

      try {
        const response = await externalAPI.getUserData(event.data.userId, {
          headers: { "X-Correlation-ID": correlationId }
        });

        logger.info({
          ...baseContext,
          step: "external-api-call",
          responseStatus: response.status,
          responseTime: response.responseTime
        }, "External API call successful");

        return response.data;
      } catch (error) {
        logger.error({
          ...baseContext,
          step: "external-api-call",
          error: error.message,
          statusCode: error.status
        }, "External API call failed");
        throw error;
      }
    });

    await step.run("database-operation", async () => {
      logger.info({
        ...baseContext,
        step: "database-operation",
        operation: "upsert"
      }, "Performing database operation");

      const result = await database.users.upsert({
        id: event.data.userId,
        data: step1Result,
        correlationId // Include in database record
      });

      logger.info({
        ...baseContext,
        step: "database-operation",
        recordId: result.id,
        operation: "upsert"
      }, "Database operation completed");

      return result;
    });
  }
);
```

## Performance Monitoring

### Custom Metrics and Traces

```typescript
import { trace, context, SpanStatusCode } from "@opentelemetry/api";

const customTracing = inngest.createFunction(
  { id: "custom-tracing", triggers: [{ event: "process/traced" }] },
  async ({ event, step }) => {
    const tracer = trace.getTracer("my-app");

    const result = await step.run("traced-operation", async () => {
      // Create custom span
      return tracer.startActiveSpan(
        "business-logic-operation",
        async (span) => {
          try {
            // Add custom attributes
            span.setAttributes({
              "user.id": event.data.userId,
              "operation.type": "data-processing",
              "input.size": JSON.stringify(event.data).length
            });

            // Simulate some work with nested spans
            const processedData = await tracer.startActiveSpan(
              "data-transformation",
              async (childSpan) => {
                childSpan.setAttributes({
                  "transformation.type": "normalize"
                });

                const result = await transformData(event.data);

                childSpan.setAttributes({
                  "transformation.output_records": result.length
                });

                childSpan.setStatus({ code: SpanStatusCode.OK });
                childSpan.end();

                return result;
              }
            );

            // Another nested operation
            const savedData = await tracer.startActiveSpan(
              "data-persistence",
              async (childSpan) => {
                childSpan.setAttributes({
                  "db.operation": "bulk_insert",
                  "db.table": "processed_data"
                });

                const saveResult = await database.bulkInsert(processedData);

                childSpan.setAttributes({
                  "db.records_inserted": saveResult.insertedCount
                });

                childSpan.setStatus({ code: SpanStatusCode.OK });
                childSpan.end();

                return saveResult;
              }
            );

            // Add result attributes to main span
            span.setAttributes({
              "result.records_processed": processedData.length,
              "result.records_saved": savedData.insertedCount
            });

            span.setStatus({ code: SpanStatusCode.OK });

            return savedData;
          } catch (error) {
            span.recordException(error);
            span.setStatus({
              code: SpanStatusCode.ERROR,
              message: error.message
            });
            throw error;
          } finally {
            span.end();
          }
        }
      );
    });

    return result;
  }
);
```

## External Service Integration

### Datadog Integration

```typescript
import winston from "winston";
import { Inngest, wrapStringFirstLogger } from "inngest";
import { extendedTracesMiddleware } from "inngest/experimental";

const datadogLogger = winston.createLogger({
  level: "info",
  format: winston.format.combine(
    winston.format.timestamp(),
    winston.format.json()
  ),
  transports: [
    new winston.transports.Console(),
    new winston.transports.Http({
      host: "http-intake.logs.datadoghq.com",
      path: `/api/v2/logs?dd-api-key=${process.env.DD_API_KEY}&ddsource=inngest&service=my-app&ddtags=env:${process.env.NODE_ENV}`,
      ssl: true
    })
  ]
});

export const inngest = new Inngest({
  id: "my-app",
  logger: wrapStringFirstLogger(datadogLogger),
  middleware: [extendedTracesMiddleware()]
});
```

## Observability Best Practices

### Key Metrics to Track

- **Function execution time**: Total duration from trigger to completion
- **Step execution time**: Individual step performance
- **Retry rates**: Which steps/functions fail most often
- **Queue depth**: How many functions are waiting to execute
- **Error rates**: Function and step failure percentages
- **Throughput**: Functions processed per minute/hour

### Health Check Functions

```typescript
const healthCheck = inngest.createFunction(
  { id: "health-check", triggers: [{ cron: "*/5 * * * *" }] }, // Every 5 minutes
  async ({ step, logger }) => {
    const healthStatus = {
      services: {}
    };

    // Check database connectivity
    healthStatus.services.database = await step.run(
      "check-database",
      async () => {
        try {
          const result = await database.query("SELECT 1");
          return { status: "healthy" };
        } catch (error) {
          return { status: "unhealthy", error: error.message };
        }
      }
    );

    // Check external API connectivity
    healthStatus.services.externalAPI = await step.run(
      "check-external-api",
      async () => {
        try {
          const startTime = Date.now();
          const response = await externalAPI.healthCheck();
          return {
            status: "healthy",
            apiStatus: response.status
          };
        } catch (error) {
          return { status: "unhealthy", error: error.message };
        }
      }
    );

    // Send health status to monitoring
    await step.run("report-health-status", async () => {
      const overallHealth = Object.values(healthStatus.services).every(
        (service) => service.status === "healthy"
      )
        ? "healthy"
        : "degraded";

      await monitoringService.reportHealth({
        ...healthStatus,
        overallStatus: overallHealth
      });

      if (overallHealth === "degraded") {
        await alertingService.send({
          level: "warning",
          message: "System health check detected issues",
          healthStatus
        });
      }
    });

    return healthStatus;
  }
);
```

## Debugging and Troubleshooting

### Debug Logging Configuration

```typescript
const debugFunction = inngest.createFunction(
  { id: "debug-function", triggers: [{ event: "debug/test" }] },
  async ({ event, step, logger }) => {
    // Enable debug logging conditionally
    const isDebugMode =
      event.data.debug || process.env.NODE_ENV === "development";

    if (isDebugMode) {
      logger.debug({
        eventId: event.id,
        environment: process.env.NODE_ENV
      }, "Debug mode enabled");
    }

    const result = await step.run("debug-operation", async () => {
      const startTime = Date.now();

      if (isDebugMode) {
        logger.debug({ eventId: event.id }, "Starting debug operation");
      }

      try {
        const result = await someOperation(event.data);

        if (isDebugMode) {
          logger.debug({
            eventId: event.id,
            executionTime: Date.now() - startTime
          }, "Operation completed");
        }

        return result;
      } catch (error) {
        logger.error({
          error: error.message,
          stack: isDebugMode ? error.stack : undefined,
          eventId: event.id
        }, "Operation failed");
        throw error;
      }
    });

    return result;
  }
);
```

This comprehensive observability setup ensures you have full visibility into your Inngest functions' performance, errors, and behavior across all environments.
