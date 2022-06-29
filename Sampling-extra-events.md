There are many other events that perf can sample and output and magic-trace now has support for some of these. They will show up on separate tracks under the trace as arrows.

Now if you pass the `-events` flag, you can give a comma separated list of the following options: `branch-misses`, `cache-misses`. These are the same as the corresponding perf events (see `perf list`). However since these are sampled, magic-trace will not show you every single occurrence of these events, but rather every time a certain number of them occur (the period of the event). 

You can also pass a sexp of the form `((period x) (name Cache_misses))` if you wish the change the period used. If you set this low, you may risk getting throttled by the cpu and dropping data or getting numerous trace errors.