### Why do my stack frames stairstep downwards and just generally look very broken?

magic-trace reconstructs stack frames from a history of your program's control flow. That job is straightforward if your program creates and closes stack frames with `call` and `ret` instructions, but magic-trace is easily confused by non-trivial control flow like exceptions.

We've done some work to fix this problem in limited situations (like exceptions in OCaml, unless one uses `raise_notrace`). But, in general, there is limited support in magic-trace for custom control flow and your stack frames will look a little wonky if they're traced. There's no general answer for this, we'll need to add some explicit code in magic-trace for every language and every runtime's custom control flow. We appreciate any incremental progress towards that goal from the community.

You might be thinking: "perf doesn't have this problem, why does magic-trace?". The reason is that perf samples your program at regular intervals and walks the stack. magic-trace doesn't have that luxury. It doesn't actually walk the stack, it merely gets a copy of your program's control flow and reconstructs stack frames from that.

### Why do I see trace data following a stop symbol?

We SIGUSR2 a perf process, scheduling, etc. We could filter it out, but figured that most users would rather have the extra data than not have it. There's a search bar at the top of perfetto if you're having trouble finding your stop symbol.