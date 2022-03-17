Magic trace uses [Intel Processor Trace](https://man7.org/linux/man-pages/man1/perf-intel-pt.1.html), which only really starts to be functional on relatively recent Intel CPUs. That means we don't support ARM, and we don't support AMD. There are known bugs on Broadwell, and we didn't bother trying anything older than that.

In general, that means "anything at least as recent as [Skylake](https://en.wikipedia.org/wiki/Skylake_(microarchitecture))". We regularly test on:

* Skylake
* Ice Lake
* Tiger Lake