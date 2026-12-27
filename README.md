# Screen Recorder

A browser-based screen recorder built with HTML, Tailwind CSS, and the MediaRecorder API.

## Preview

[![Screen recorder with a preview player and recording controls](screenshots/preview.jpg)](screenshots/preview.jpg)

The screenshot shows the idle controls. No screen or audio was captured.

## Run locally

1. Run `python -m http.server 8000 --bind 127.0.0.1` in the repository root.
2. Open [the recorder](http://127.0.0.1:8000/) in a browser that supports screen capture.
3. Choose **Start Recording** and select a tab, window, or screen you are comfortable sharing.
4. Choose **Stop Recording**, then **Play** to review the recording or **Download** to save it.

The initial player references a placeholder video. The recorded clip replaces it after recording stops. The **New** button has no handler in the current version.
