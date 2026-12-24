## Node recipe

`@opentelemetry/sdk-node` + `@opentelemetry/auto-instrumentations-node`, loaded with
`node --require ./otel.js`, versions resolved under Hard rule 9:

- **Construct no exporter, metric reader or log processor.** `new NodeSDK({ resource,
  instrumentations })` builds them from `OTEL_TRACES_EXPORTER=otlp`,
  `OTEL_METRICS_EXPORTER=otlp` and `OTEL_LOGS_EXPORTER=otlp` in the deployment entry.
- **Runtime metrics are off** (Hard rule 13): `OTEL_NODE_DISABLED_INSTRUMENTATIONS=runtime-node`
  there too. An `enabled: true` for it already in the repo is the user asking:
  keep it, set no variable, note it in the rule 13 plan row.
- **An existing bootstrap that constructs exporters** keeps the `-proto` packages
  (`@opentelemetry/exporter-trace-otlp-proto`, `@opentelemetry/exporter-metrics-otlp-proto`,
  `@opentelemetry/exporter-logs-otlp-proto`); the `-otlp-http` siblings send JSON, ingest
  answers 415 (Hard rule 7).
- **`@opentelemetry/instrumentation-console` is not in `auto-instrumentations-node`** and
  lives on its own version line (0.4.x) with its own `npm view`
  lookup: a pin copied from a sibling (`^0.53.0`) fails `npm install`. Level 3 with `console.*` logging needs
  it; a winston or pino logger takes that logger's bridge instead (Hard rule 4).
- **Nest's built-in `Logger` writes through `process.stdout`**, not `console.*`, so
  `instrumentation-console` gets none of it. At level 3 bridge the winston or pino logger
  the app hands Nest (`app.useLogger()`, or the `logger` option of `NestFactory.create`);
  with only the built-in one, the service stays at level 2 and the plan says so.
