## Supported operating systems

Magic-trace only supports Linux. It relies on [perf](https://perf.wiki.kernel.org/index.php/Perf_tools_support_for_Intel%C2%AE_Processor_Trace), which is linux specific. We do not think this is a fundamental limitation of magic-trace, and would welcome patches to support other operating systems.

## Recent Intel CPU

Magic-trace relies on [Intel Processor Trace](https://man7.org/linux/man-pages/man1/perf-intel-pt.1.html), which only really starts to be functional on relatively recent Intel CPUs. That means *it doesn't support ARM*, and *it doesn't support AMD*. There are known bugs on Broadwell, and we didn't bother trying anything older than that.

In general, that means "anything at least as recent as [Skylake](https://en.wikipedia.org/wiki/Skylake_(microarchitecture))". We regularly test on:

* Skylake
* Ice Lake
* Tiger Lake

## Supported runtimes and programming languages

* OCaml
* C
* C++
* Rust
* Python, but magic-trace will only decode C frames

**Exceptions are not currently supported**, but support (at least for some runtimes) is planned. Currently, an exception occurring within a trace is likely to totally confuse the trace viewer. 

We want to eventually support everything under the sun. Community contributions which expand this list will be welcomed with open arms.