# Audio playback

To perform audio playback on libdragon, you will need to familiarize at some level with the following libraries:

 * [audio.h](https://github.com/DragonMinded/libdragon/blob/trunk/include/audio.h): low-level audio driver, whose responsibility is pushing buffers of audio samples to the DAC.
 * [mixer.h](https://github.com/DragonMinded/libdragon/blob/trunk/include/mixer.h): RSP accelerated mixer. This library exposes up of 32 channels of waveforms that can be dynamically resamples and mixed together. While it works with RAM buffers, its output is normally sent to the audio library for playback.

We also offer three libraries that implement different file formats with different capabilities:

 * [wav64.h](https://github.com/DragonMinded/libdragon/blob/trunk/include/wav64.h): Library to reproduce WAV-like files. WAV files are streamed from ROM as needed so that they don't use much RAM, and several audio compression algorithms are supported. To create wav64 files, use the `audioconv64` tool (see below).
 * [xm64.h](https://github.com/DragonMinded/libdragon/blob/trunk/include/xm.h): Library to playback XM module files, a format popularized by FastTracker II. Modules are sequenced music ad can be composed using modern tools like OpenMPT or MilkyTracker. They offer extremely accurate fidelity because they playback on PC and N64 almost identically. To create xm64 files, use the `audioconv64` tool (see below).
 * [ym64.h](https://github.com/DragonMinded/libdragon/blob/trunk/include/ym.h): Library to playback YM module files, a format for chiptune music. This format is quite niche but it can be used to give a 8-bit, retro touch to a soundtrack. YM files can be tracked used the Arkos Tracker.

There are two examples in Libdragon that focus on audio:

 * [mixertest](https://github.com/DragonMinded/libdragon/blob/trunk/examples/mixertest/mixertest.c). This is a very basic, barebone example that shows to how playback sound effects or streamed music in wav64 format.
 * [audioplayer](https://github.com/DragonMinded/libdragon/blob/trunk/examples/audioplayer/audioplayer.c). This is a full audio player of XM and YM modules, also providing statistics, allows for skipping, etc.


### wav64: VADPCM audio compression

The wav64 format supports VADPCM compression. VADPCM is a special variant of ADPCM that has been designed to be fast to decompress on RSP. VADPCM is very light on the RSP, and provides a very good audio quality, with a compression factor of ~3.8:1 for 16-bit files.

The codec was originally designed by Nintendo but not documented in its implementation; thanks to the work of Vanadium in [Skelly64](https://github.com/depp/skelly64/tree/main/lib/vadpcm), there is now a clean room, open source implementation available of both the compressor and decompressor in C, that we integrated in libdragon and rewrote in RSP for optimization. Further improvements were made, in particular there is now an additional entropy coding layer for coefficients that saves another 10% in size

Compression is performed by audioconv64 during the conversion to .wav64. It is active by default as it gives a very good balance between resource usage and quality. It is anyway controlled by the new `--wav-compress` option so that it can be disabled if needed.
The runtime code is mostly unaffected: you can call `wav64_open` and `wav64_play` just like uncompressed files. You must call the new `wav64_close` to dispose the file once it is not needed anymore.

An example of manually compressing a file with VADPCM:

```
$ $N64_INST/bin/audioconv64 -v --wav-compress 1 music.wav
Converting: music.wav => ./music.wav64 (vadpcm)
  input: 16 bits, 44100 Hz, 2 channels
  compressing into VADPCM format (52284 frames)
  huffman compressed 941112 bytes into 852021 bytes (ratio: 90.5%)
  uncompressed: 3346132 bytes, compressed: 852417 bytes (ratio: 25.5%)
```

To tune and improve VADPCM there are a few compression options that can be specified:

  * `--wav-compress 1,bits=[2,3,4]` is used to specify VADPCM variants with either 2, 3 or 4 bits per coefficient. Default is 4. Reducing to 3 or 2 will improve compression ratio but the quality will decrease (decompression time on N64 is not affected).
  * `--wav-compress 1,huffman=0` disables the additional Huffman compression for VADPCM coefficients. This will increase the compressed file size, have no impact on quality, and slightly reduce the CPU time using during decompression.

For instance, this is the same file compressed with 2-bit VADPCM:

```
$ $N64_INST/bin/audioconv64 -v --wav-compress 1,bits=2 music.wav
Converting: music.wav => ./music.wav64 (vadpcm)
  input: 16 bits, 44100 Hz, 2 channels
  compressing into VADPCM format (52284 frames)
  huffman compressed 941112 bytes into 458083 bytes (ratio: 48.7%)
  uncompressed: 3346132 bytes, compressed: 458479 bytes (ratio: 13.7%)
```
