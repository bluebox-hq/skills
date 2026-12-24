## Metric keys per runtime

Any key the app exports counts as arriving. The follow-up ask names the keys the runtime's
HTTP instrumentation emits, the older or stable semconv name:
- Node (`@opentelemetry/instrumentation-http`): `http.server.duration`, `http.client.duration`
  (`http.server.request.duration`, `http.client.request.duration` with
  `OTEL_SEMCONV_STABILITY_OPT_IN=http`)
- Java agent 2.x: `http.server.request.duration`, `http.client.request.duration`
- .NET auto-instrumentation: `http.server.request.duration`, `http.client.request.duration`
- Go `otelhttp`: `http.server.request.duration` (`http.server.duration` on older contrib lines)
- Python `opentelemetry-instrument`: `http.server.duration`, `http.client.duration`
  (`http.server.request.duration`, `http.client.request.duration` with the same opt-in)
