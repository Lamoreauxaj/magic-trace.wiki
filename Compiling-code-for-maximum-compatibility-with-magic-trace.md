To maximize compatibility compatibility with magic-trace:

- Enable debug info (e.g. `gcc -g`)
- Do not enable compressed debug info (e.g. `gcc -gz=zlib`)
- Do not enable split debug info (e.g. `gcc -gsplit-dwarf`)
- [Install debug symbols](https://wiki.debian.org/DebugPackage) of system libraries you want to trace
- In JITed languages, turn on perf maps (e.g. [for java](https://github.com/jvm-profiling-tools/perf-map-agent), [COMPlus_PerfMapEnabled=1 for C#](https://docs.microsoft.com/en-us/dotnet/core/runtime-config/debugging-profiling))