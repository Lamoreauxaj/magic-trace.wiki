magic-trace's UI is a fork of [Perfetto](http://perfetto.dev/), part of the Android Open Source Project. That fork is maintained at [janestreet/perfetto](https://github.com/janestreet/perfetto/), and you can see our changes at that link.

A short summary of our changes:

- Remove all tracking (Google Analytics)
- Support nanosecond-scale traces
- Highlight search results
- Do not calculate android_metrics
- Replace the sidebar with magic-trace specific links
- Add magic-trace examples instead of Android ones
- Fixes for bugs that we found that are on their way upstream but haven't landed yet
- Rebranding