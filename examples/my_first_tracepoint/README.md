# My First (rust) Tracepoint
This example is essentially a direct port of the
[LTTNG-2.10 user space tracing example application](http://lttng.org/docs/v2.10/#doc-tracing-your-own-user-application).
Tracepoints are defined in `build.rs` and consumed in `src/main.rs` and some effort has been made to
make the resulting `my_first_tracepoint` binary behave exactly the same way that the `hello` application
from the LTTNG example does.

## Build
Confirmed in cargo 1.91.0 (ea2d97820 2025-10-10).
With the --gc-sections option enabled, tracepoint sections not directly referenced by main are flagged as "unused code" and removed.

Building with the --no-gc-sections option ensures that examples work as expected.
`
RUSTFLAGS="-C link-arg=-Wl,--no-gc-sections" cargo build
`

Check that the section address is valid in the user log.
```
liblttng_ust_tracepoint[518184/518184]: just registered a tracepoints section from 0x59350207c938 and having 1 tracepoints (in lttng_ust_tracepoint_module_register() at tracepoint.c:960)
...
liblttng_ust_tracepoint[518184/518184]: just unregistered a tracepoints section from 0x59350207c938 (in lttng_ust_tracepoint_module_unregister() at tracepoint.c:995)
```
