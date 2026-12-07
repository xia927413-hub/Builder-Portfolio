# Video Intelligence

**Stage:** Local prototype

Video Intelligence explores how to turn a video link or file into structured notes that can be traced back to the video. I started with a view where I could review the transcript and sampled frames alongside their timestamps.

## What works locally

- Imports local video files. Windows acceptance testing also verified importing one single-video Bilibili link.
- Uses FFmpeg to extract media and a local Whisper model to transcribe the audio on CPU. A controlled clip with spoken audio verified the transcription path.
- Samples frames across the video and lets users review frames and transcript segments in a local browser interface, jump to timestamps, and export the available evidence as partial Markdown.

The prototype uses FastAPI and SQLite. The local regression suite passed 10 tests. Model calls in the suite use test doubles.

## In development

The vision-analysis code pairs sampled frames with nearby transcript excerpts and links generated notes to their source evidence. A complete learning report produced by a live vision model remains unverified. A Douyin import encountered an access restriction, and import of multipart Bilibili videos remains unverified.

[Back to the portfolio](../README.md)
