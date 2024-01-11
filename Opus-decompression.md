Libdragon unstable features a realtime Opus (CELT) decompressor that can be used for compressed audio. This page explains how to use it and give some technical details.

## How to compress a WAV file

Opus compression is transparently integrated in the `audioconv64` tool and the `wav64` file format. Audioconv64 is libdragon's tool to convert input WAV files into libdragon's optimized `wav64` file format. Through the command line option `--wav-compress`, it is possible to select different compression levels for the `wav64` file:

 * Level 0: uncompressed audio. This should be used mainly only for debugging (eg if you feel there might be a bug in libdragon, you could try with uncompressed audio to see if it still triggers).
 * Level 1: VADPCM (default). This is the default compression level, that uses a specialized ADPCM algorithm that is then efficiently implemented on the RSP for decompression. The compression ratio is 3.5:1, and it uses almost zero CPU time at runtime to decompress, so it makes sense to use it as default.
 * Level 2: currently unused.
 * Level 3: Opus. By selection this level, the file will be compressed using the Opus codec. Opus has a gazillion of possible configurations, so audioconv64 tries to select good defaults for you for most internal parameters. The expected compression ratio is around 16:1.

## How to playback

At runtime, all wav64 can be played back exactly in the same way, irrespective of the compression level. See the `wav64.h` header file for an overview of the API, and the `mixertest` example as a simple audio playback example.

## Technical details

The opus format is built upon two different codecs: CELT and SILK. Simplifying, CELT is used for music and audio in general (so it is the default codec for wideband audio), while SILK is more specialized for speech (and thus narrowband audio). Opus is also able to actually mix CELT and SILK in this same audioframe. Libdragon's implementation of Opus only uses CELT. SILK is more resource intensive and only makes sense in specific use cases (speech at very low bitrates). A 16 Khz speech audio file compressed with CELT will still produce very good audio quality, while still providing a 16:1 compression ratio.

By default, Opus internally works at a sample rate of 48 Khz; this notwithstanding, it is indeed possiblt
