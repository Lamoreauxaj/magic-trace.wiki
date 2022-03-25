This page aims to get you to your first trace ASAP.

1. Make sure the system you want to trace is [supported](https://github.com/janestreet/magic-trace/wiki/Supported-platforms,-programming-languages,-and-runtimes). The constraints that most commonly trip people up are: VMs are mostly not supported, Intel only (Skylake or later), Linux only.

1. Grab a release binary from the [latest release page](https://github.com/janestreet/magic-trace/releases/latest).

   1. If downloading the prebuilt binary (not package), `chmod +x magic-trace`
   1. If downloading the package, run `sudo dpkg -i magic-trace*.deb`

   Then, test it by running `magic-trace -help`, which should bring up some help text.

1. [Here](https://raw.githubusercontent.com/janestreet/magic-trace/master/demo/demo.c)'s a sample C program to try out. Download that, build it with `gcc -gdwarf-4 demo.c -o demo`, then leave it running `./demo`.

1. Run `magic-trace attach -pid $(pidof demo) -output trace`. When you see the message that it's successfully attached, wait a couple seconds and <kbd>Ctrl</kbd>+<kbd>C</kbd> `magic-trace`. It will output a file called `trace` in your working directory.

1. Open [Perfetto](https://ui.perfetto.dev/), click "Open Trace File" in the top-left-hand and give it the trace file generated in the previous step.

1. Once it's loaded, expand the trace by clicking the two little arrows in the main trace area.
![](https://user-images.githubusercontent.com/128969/160144161-7c5770af-7ab2-4df8-b180-5180f3840b1b.png)

1. That should have expanded into a trace. Your screen should now look something like this:
![](https://user-images.githubusercontent.com/128969/160144538-c5470d2f-bedf-4388-b529-8efdada3ccc5.png)

1. Use <kbd>W</kbd><kbd>A</kbd><kbd>S</kbd><kbd>D</kbd> and the scroll wheel to navigate around. <kbd>W</kbd> zooms in (you'll need to zoom in a bunch to see anything useful), <kbd>S</kbd> zooms out, <kbd>A</kbd> moves left, <kbd>D</kbd> moves right, and scroll wheel moves your viewport up and down the stack. You'll only need to scroll to see particularly deep stack traces, it's probably not useful for this example. Zoom in until you can see individual calls to `libc`'s read and write functions.
![](https://user-images.githubusercontent.com/128969/160145018-0b9d4655-60f0-49af-a8bd-23cdd8c25fd4.png)

1. Click and drag on the white space around the call stacks to measure. Plant flags by clicking in the timeline along the top. Using the measurement tool, measure how long it takes this program to read and write. On my screen it takes ~650ns.
![](https://user-images.githubusercontent.com/128969/160145942-77895199-6778-4395-901b-4ded56a40c04.png)

Congratulations, you just magically traced your first program!