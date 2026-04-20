# Plan: Bulletproof Encoder Core (Fixing 0 Packets)

The critical issue causing the "0 packets" failure at the end of recording is that if the browser tab does not emit active audio immediately (even if "Share Audio" was checked), the Audio Encoder never starts. When you click Stop, the `mp4-muxer` crashes because it tries to build an MP4 file with a missing expected audio track. This crash also brings down the Video generation.

I will completely rebuild the core initialization to be bulletproof.

## User Review Required

> [!CAUTION]
> **Core Rewrite**: I will restructure how the video and audio engines start. They will now both explicitly start at second `0.0`.
> 
> **Silence Injection**: To prevent the "missing audio" crash, the system will inject 0.5 seconds of absolute silence into the audio track the exact moment you click "INICIAR". This guarantees that the audio track exists and is valid, even if the radio takes a few seconds to start playing.

## Proposed Changes

### Core Engine (`main.js`)
- **[MODIFY] [RecorderSlot.startRecording]**:
    - Instantiate and `configure` the `AudioEncoder` immediately alongside the `VideoEncoder`.
    - Generate a silent `f32-planar` `AudioData` chunk and feed it to the encoder right away to "kickstart" the multiplexer.
    - Remove the overly complex `timerWorker` (which can stall in Chrome) and replace it with a direct, stable `setInterval` for capturing video frames on the main thread.
- **[MODIFY] [RecorderSlot.stopRecording]**:
    - Ensure the flush system waits patiently for the final frames before calling `muxer.finalize()`.

## Verification Plan

### Manual Verification
1.  Refresh the app.
2.  Start recording on any channel (even selecting a tab that is currently muted or has no sound playing).
3.  Stop the recording after exactly 5 seconds.
4.  Confirm the "DESCARGAR MP4" button appears.
5.  Open the downloaded MP4 and verify it plays 5 seconds of video, even if the audio is silent.
