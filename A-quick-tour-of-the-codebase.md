This page is a short tour of the magic-trace codebase. Its target audience is someone who wants to contribute to magic-trace, but has never looked at the code before.

Before you start poking around the code, you definitely want to make sure you have an [editor](https://ocaml.org/learn/tutorials/up_and_running.html#Editor-support-for-OCaml) that supports "show me the type of the thing under my cursor". Reading OCaml code without that is very hard; many types are inferred automatically by the compiler instead of explicitly annotated.

The entry point to magic-trace is in `src/trace.ml`.

The code that shells out to perf and interprets perf output is in `src/perf_tool_backend.ml`. The reason why it's called a "backend" is because we hope to one day integrate with perf directly instead of shelling out to it. There is the start of that work available in `direct_backend/`, but it's incomplete and we don't even build that folder by default. So for now, we have exactly one backend, and it's the "perf_tool_backend".

The code that turns the parsed perf output into a trace is in `src/trace_writer.ml`. It also happens to be where the logic that turns control flow into call stacks lives.

`demo/` contains small self-contained example programs that you can test magic-trace with.

`lib/` contains vendored dependencies, as well as `lib/magic_trace` which is an ocaml library that OCaml applications can use for "start" and "stop" trace markers.