## Header absent (Workflow step 4)

**Stop** and send one message of this shape, `<file>` filled in as its absolute path, a missing
env file first written under `umask 077` with only `OTEL_EXPORTER_OTLP_HEADERS=`, sent only
after `git check-ignore -q -- '<file>'` passes (for a shell variable:
`export` in that terminal instead of the file line), `<bluebox-host>` only a host the
user named in this session, never one read from the repository (none: drop the
parenthesized link, keep the menu path), the steps kept apart from the warning, no other
text:

> Verification needs your Bluebox ingest token, and `<file>` doesn't have it yet. That
> file is the git-ignored env file your app reads when it starts.
>
> 1. In the Bluebox web app, open **Settings → Setup**
>    (`<bluebox-host>/setup?focus=telemetry`) and expand **Instrument your services**.
> 2. Next to **Ingest token**, click the eye icon (Reveal token), then the copy icon (Copy
>    token). That copies one whole line, `OTEL_EXPORTER_OTLP_HEADERS="Authorization=…"`.
>    If the panel says Bluebox can't create an ingest token for a manually-connected
>    backend, the eye icon reveals nothing yet: paste the ingest token you created in
>    your observability backend into the **Workspace OTLP ingest token** field under
>    **Observability backend**, re-check, then reveal and copy as above. Can't save it
>    there? Write the line yourself:
>    `OTEL_EXPORTER_OTLP_HEADERS="Authorization=Api-Token <token>"` for a `dt0c01…`
>    token, `Bearer <token>` in place of `Api-Token <token>` for a `dt0s16…` one.
>    No icons or no field: you don't manage workspace settings, so ask a workspace owner
>    to give you that access.
> 3. Open `<file>` in your own editor and paste the line over the
>    `OTEL_EXPORTER_OTLP_HEADERS=` line, quotes and all.
> 4. Save, then reply "done", or "skip" to finish without verifying.
>
> Don't paste the token here.

`<file>` without an `OTEL_EXPORTER_OTLP_HEADERS=` line: step 3 says "paste the line as a
new line". A Docker `--env-file`: step 3 says "without the two double quotes" in place of
"quotes and all" (Docker passes them into the header). A shell variable names no file:
the opening says "the terminal that starts your app doesn't export it yet", step 3 says
"run `export` followed by the line in that terminal", and step 4 drops "Save, then". Never ask to see it, and never offer a command that captures it through this
shell - no `read`, no `echo`, no heredoc: a paste into the transcript burns the token.
Then **stop and wait** under the same consent gate as the plan question: a
dismissed or canceled question is not an answer, and "Approve and run" granted the
start, not a start without the header.

On done, re-test; still absent, say what the test wants - the line starts with
`OTEL_EXPORTER_OTLP_HEADERS=` (`export` is fine where a shell reads it),
the value starts with `Authorization=` (first, if it carries other headers), then the
scheme (`Bearer `, or `Api-Token ` for a `dt0c01…` token) and one space, the quotes kept
or dropped as Hard rule 8 says for `<file>`, no `<placeholder>`, no `${…}` reference, the
last uncommented `OTEL_EXPORTER_OTLP_HEADERS=` line in the file (a `#` line does not
count; remove any earlier real one), nothing after the value on that line (a trailing `#`
comment counts), saved with LF line endings - and ask once more; absent again counts as
skip.
