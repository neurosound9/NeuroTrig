# NeuroTrig

A drum trigger (VST3): finds the hits on a drum track and fires your samples on every hit. Free, non-commercial, part of the Neuro plugin family.

![NeuroTrig](NeuroTrig-screenshot.png)

## Features

- **Detector** with threshold, retrigger time, scan (look at the peak to get the hit strength), re-arm and HP/LP filters that only feed the detector (the audio is never filtered).
- **Three sample slots.** Drop WAV/AIFF/FLAC/OGG files onto a slot or anywhere in the window. Each slot has level, pitch, decay, offset and its own velocity range, so slots can be layered or split by hit strength.
- **MIX or REPLACE:** blend samples with the original or replace it. The scan delay is reported to the host and the dry signal stays time-aligned.
- **Sample editor** with start/end, fade in/out, zoom and a loudness-based auto split on the velocity map.
- **MIDI from hits:** records every detected hit as a note on the DAW timeline, drag the clip to a MIDI track or save a .mid file.
- Samples are stored inside the project, so it opens on another computer even without the original files.
- Resizable window (75 to 200 %). There is also a small hidden surprise.

## Download

Get the latest build from the [Releases](../../releases) page: `NeuroTrig-VST3-win64-v0.1.0.zip`.
Unzip it and copy `NeuroTrig.vst3` to `C:\Program Files\Common Files\VST3\` (administrator rights needed), then rescan plugins in your DAW.

## Status

- Windows 64-bit, VST3 only. Version 0.1.0 is an early release.
- Native AAX for Pro Tools is not available yet (it needs Avid developer signing).
- The source code is not published.

## License

Free to use for personal and professional audio work, with no warranty. See [LICENSE.txt](LICENSE.txt). Built with JUCE and the VST3 SDK.
