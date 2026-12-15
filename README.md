# Hum to Piano

Turn a hummed tune into a two-handed piano arrangement. The browser follows your melody with the right hand and adds bass notes or broken chords with the left.

## Try it

1. [Download Hum-to-Piano.html](https://github.com/Ali91154216138/Hum-to-Piano/raw/refs/heads/main/Hum-to-Piano.html) (24.8 MB) and open it in a desktop browser such as Edge or Chrome. The app runs offline.
2. Choose **Try demo** to hear the synthesized tune *Window Light*, then **Make Piano**. Compare the original hum, the melody alone and both hands. Select a note to adjust its pitch or try a different accompaniment.
3. Save both hands as a stereo **MP3** (256 kbps), **WAV** or **MIDI** with a separate track for each hand.

## Use your own melody

Record up to 45 seconds with microphone permission, or import a 0.4–60 second audio clip up to 60 MB. If your browser blocks the microphone on local files, try **Import Audio** with a WAV or MP3. Playback requires a browser that can decode FLAC.

Hum one clear melody in a quiet room. Background music, overlapping voices and fast pitch changes can confuse the note detector. Recordings and edits stay in the tab, so export your arrangement before starting over or closing it.

## Checks

In Microsoft Edge on Windows, **Try demo** played *Window Light*, **Make Piano** found 20 melody notes, and playback started in **Full Piano**.

Standalone tests checked synthetic microphone input, all 70 embedded audio assets, both accompaniment patterns and both harmony settings. They also parsed the two MIDI tracks and decoded the stereo MP3 and WAV exports. A live microphone, browser downloads and phones remain untested in this build.

## Credits and source

- The adapted [Salamander Grand Piano v3](https://sfzinstruments.github.io/pianos/salamander/) recordings by Alexander Holm, remapped by kinwie, are under [CC BY 3.0](https://creativecommons.org/licenses/by/3.0/). The 69 samples were trimmed, tuned, filtered, balanced and converted to FLAC.
- DM Sans and Fraunces use the SIL Open Font License 1.1.
- MP3 uses [LAME](https://lame.sourceforge.net/) through `@breezystack/lamejs` 1.2.7, a fork of the JavaScript port by Alex Zhukov and contributors, under GNU LGPL v3. [Download the corresponding encoder source and build files](https://github.com/gideonstele/lamejs/archive/1fb0ef5fa177413107e2e107d054a9b994e3f79c.zip).

The HTML includes the app source, full notices and license texts in `htp-licenses`, and instructions for replacing the separate `htp-lamejs` encoder. You may relink the app with a modified encoder and reverse engineer the combination to debug those modifications.
