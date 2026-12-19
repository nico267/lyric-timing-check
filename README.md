# Lyric timing check

Preview a local recording alongside synced lyrics, check the timestamps, and convert LRC to SRT. The tool runs in one HTML file with no dependencies or uploads.

## Run it

Download `index.html` and open it in a browser. Choose **Use example** to see a line that lasts just 400 milliseconds. You can also paste your own lyrics and choose a local audio file.

```text
[00:01.00]Rain taps on the window
[00:04.40]Footsteps in the hall
[00:04.80]I can hear the city waking up
[00:09.00]
```

If every line appears a quarter second early, set **Shift** to 250. If the timing drifts, correct the individual timestamps in the text box. Save the corrected LRC or download SRT for a video editor.

## Timing rules

- Supports line-level LRC and repeated timestamps. Uses a positive LRC offset to show lyrics earlier.
- Flags malformed lines, duplicate times, short cues, negative times and lines outside the track. Duplicate lines at the same time are joined with a slash.
- A blank timed line clears the display. SRT cues end at the next timestamp or the audio duration. The last cue lasts up to four seconds.
- Metadata and word-level karaoke effects are outside the scope of the export. Keep a copy of the original file.

## Tests

Run `node test.mjs` with a current Node.js release. No package installation is required.

## From audio to a finished video

This checker uses timestamps you already have. For automatic transcription, styling and rendering from a song, try [LyricVideoMaker](https://lyricvideomaker.app/). A free account includes a first 720p video with a watermark.
