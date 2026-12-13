# Window capture module

Standalone Windows Graphics Capture adapter derived from the YOLO project's `realtime.py`. Uses the `sky-capture` Conda environment. `windows()` lists windows; `Capture(hwnd).read()` returns `(sequence, monotonic_timestamp, RGB image)` or `None` for no new frame. Call `close()` when finished. The current capture requires a 1920x1080 client area and produces 1280x720 RGB.

The captured texture may differ by up to 2% from the client size due to Windows scaling or borders; near-16:9 textures are resized to the output dimensions. Larger mismatches are rejected.

## 置顶预览

首次使用时，在本目录的 Anaconda Prompt 中运行 `conda env create -f environment.yml`。
双击 `start.bat`，选择客户区为 1920×1080 的窗口，点击“开始预览”。列表为空时，恢复目标窗口或调整分辨率后点击“刷新”。

选择框和实时预览均置顶，不改变目标窗口的层级。预览可拖动、缩放，标题栏显示采集帧率。预览窗口获得焦点时，按 `S` 将 1280×720 原图保存到 `screenshots/`，按 `Esc` 或关闭预览窗口退出。采集过程中请保持目标窗口可见且不要最小化。

也可以在 `sky-capture` 环境中运行 `python tests/demo.py`。
