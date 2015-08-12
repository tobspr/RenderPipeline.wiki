### The pipeline debugger
The pipeline has a builtin debugger. You can enable it by setting `displayOnscreenDebugger=True` in the pipeline.ini.

You can then press `G` to show the debugger, and `V` to show the buffer viewer.

You can also set `displayDebugStats=True`, this will show some stats at the top-right of your screen, including estimated VRAM, number of rendered lights and some additional information.

### Debugging Performance with Pstats
To debug the performance of your application, first make sure you have `pstats-gpu-timing #t` enabled in your configuration.prc. You can then connect as usual to pstats, select your gpu at the topbar and check what takes the most time.
