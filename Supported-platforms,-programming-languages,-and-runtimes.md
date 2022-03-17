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
* Python, but magic-trace will only decode the C call frames.

We want to eventually support everything under the sun. Community contributions which expand this list will be welcomed with open arms.