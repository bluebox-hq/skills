If the user declines, or no user is present and you cannot start the stack, stop there:
those services are `blocked`, their detail opening with `not_started —` when the developer
declined or starts it, else with the one reason-set token that stopped you (`no_token`, `no_endpoint`, …),
followed by the runnable command, secrets replaced by placeholders (`--env-file <file>`, `$DT_TOKEN`),
and next steps repeats it. For `not_started`, it adds the `verify.sh ask` line of [verify.md](verify.md) § Settle,
filled in under its quoting rule, and offers that run minus the start once the developer says the app is up.

A containerized stack on a host whose probe found no usable runtime has no run and no
verification: do not look for a runtime.
Those services are `blocked` (`no_runtime — no docker, podman or nerdctl
daemon reachable; start or install one, then the plan's start command`), and Next steps carries
that start command plus the verification command. `build_failed` is for a build that ran.
Services the reachability line closed `registry_unreachable` or `endpoint_unreachable`
(Workflow step 1) skip this section the same way, whatever the question granted.
