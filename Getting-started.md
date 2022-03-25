This page aims to get you to your first trace ASAP.

1. Make sure the system you want to trace is [supported](https://github.com/janestreet/magic-trace/wiki/Supported-platforms,-programming-languages,-and-runtimes). The constraints that most commonly trip people up are: VMs are mostly not supported, Intel only (Skylake or later), Linux only.

2. Log in to github

3. Go to [our CI page](https://github.com/janestreet/magic-trace/actions?query=branch%3Amaster+is%3Asuccess) and click on the top-most (aka most recent) build.

4. Download and unzip the "magic-trace" artifact that CI run created. That should have given you a single self-contained executable.

5. `chmod +x magic-trace`, then test it by running `./magic-trace -help`. That should show you some help text.

6. [Here](https://raw.githubusercontent.com/janestreet/magic-trace/master/demo/demo.c)'s a sample C program to try out. Download that, build it with `gcc -gdwarf-4 demo.c -o demo`, then leave it running `./demo`.

7. Run `./magic-trace attach -pid $(pidof demo) -output trace`. When you see the message that it's successfully attached, wait a couple seconds and control-C magic-trace. It will output a file called "trace" in your working directory.

8. Open [Perfetto](https://ui.perfetto.dev/), click "Open Trace File" in the top-left-hand and give it the trace file generated in the previous step.

9. Once it's loaded, expand the trace by clicking the two little arrows in the main trace area.
![](https://user-images.githubusercontent.com/128969/160144161-7c5770af-7ab2-4df8-b180-5180f3840b1b.png)

10. That should have expanded into a trace. Your screen should now look something like this:
![](https://user-images.githubusercontent.com/128969/160144538-c5470d2f-bedf-4388-b529-8efdada3ccc5.png)

11. Use WASD and the scroll wheel to navigate around. W zooms in (you'll need to zoom in a bunch to see anything useful), S zooms out, A moves left, D moves right, and scroll wheel moves your viewport up and down the stack. You'll only need to scroll to see particularly deep stack traces, it's probably not useful for this example. Zoom in until you can see individual calls to libc's read and write functions.
![](https://user-images.githubusercontent.com/128969/160145018-0b9d4655-60f0-49af-a8bd-23cdd8c25fd4.png)

12. Click and drag on the white space around the call stacks to measure. Plant flags by clicking in the timeline along the top. Using the measurement tool, measure how long it takes this program to read and write. On my screen it takes ~650ns.
![](https://user-images.githubusercontent.com/128969/160145942-77895199-6778-4395-901b-4ded56a40c04.png)

Congratulations, you just magically traced your first program.
