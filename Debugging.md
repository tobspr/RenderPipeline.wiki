### The pipeline debugger

**Note**: This page is outdated. It has to get updated first.

The pipeline has a builtin debugger. You can enable it by setting `displayOnscreenDebugger=True` in the pipeline.ini.

You can then press `G` to show the debugger, `V` to show the buffer viewer and `C` to show the pipe inspector.

You can also set `displayDebugStats=True`, this will show some stats at the top-right of your screen, including estimated VRAM, number of rendered lights and some additional information.

### Debugging Performance with Pstats
To debug the performance of your application, first make sure you have `pstats-gpu-timing #t` enabled in your configuration.prc. You can then connect as usual to pstats, select your gpu at the topbar and check what takes the most time.


### Bug Reports
The pipeline comes with a bug reporter tool, you can press `F7` to fill out a bug report. The pipeline will then collect all neccessary data and create a ZIP-Archive which you can send me. The archive will be stored at `BugReports/<report-id>`.



