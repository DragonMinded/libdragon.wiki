Videoconv64 is Libdragon's tool to create video/audio streams that can be used for full motion videos.

## Feature list

 * Based on [ffmpeg](https://github.com/DragonMinded/libdragon/wiki/Video-playback), so it supports basically all known video/audio formats as input for the conversion
 * Conversion of video tracks into Libdragon supported video codecs (MPEG-1 and H.264), respecting the internal implementation limits.
 * Automatic support for anamorphic and letterboxed videos, fully respecting the video aspect ratio
 * Conversion of audio tracks into Libdragon supported audio codecs (VADPCM and Opus), using [Audioconv64](https://github.com/DragonMinded/libdragon/wiki/Audioconv64)
 * Conversion of subtitle tracks into Libdragon's optimized `.sub64` format, that supports basic styling and positioning
 * Simple, configurable resolution (`--width`)
 * Simple, configurable quality knob (`--quality 0..100`)
 * Support for making video/audio seekable (`--seek`), generating an external seek table (`.seek`) to allow for efficient runtime seeking

## Overview

This is videoconv64 command line help:

```
videoconv64 -- Video conversion tool for libdragon

Usage:
   videoconv64 [flags] <input_file> [audio_or_subtitle_file ...]

Options:
   -o, --output <dir>          Specify output directory (default: same as input)
   -v, --verbose               Verbose mode (repeatable)
   -h, --help                  Show this help message

Video options:
   -c, --codec <mpeg1|h264>    Video codec to use (default: mpeg1)
   -w, --width <N>             Target width (default: 320)
                               Height is auto-calculated maintaining aspect ratio
                               and enforcing codec-specific alignment.
   -r, --fps <N>               Force a specific framerate (default: auto)
   -q, --quality <0..100>      Synthetic quality scale (default: 80)
   -Q, --quick                 Quick encoding (speed up processing as much as possible)
       --seek <SEC|FILE>       Enable seeking support:
                               - if SEC is a float, request a keyframe every SEC seconds
                               - if FILE, read a list of frame indices that must be keyframes

Audio options:
       --audio-compress <N>    Pass through to audioconv64: --wav-compress <N>
       --no-audio              Disable audio extraction

Advanced options:
       --no-progress            Disable progress output
       --deinterlace <auto|on|off>
                                Control deinterlacing (default: auto)
       --profile <auto|cartoon|film|noisy|none>
                                Content profile for optimized filtering (default: auto)
       --quant-matrix <n64|std> Quantization matrix to use (default: n64)
       --audio-parms <R,C>      Audio params: RATE,CHANNELS (default: 32000,1)
       --ffmpeg-path <path>     Path to ffmpeg executable (default: ffmpeg)
       --ffprobe-path <path>    Path to ffprobe executable (default: ffprobe)
```

You are encouraged to experiment with it by running it manually on the command line. In production, though, you can integrate it with your Makefile like any other asset conversion.

## Input files

videoconv64 can receive one or multiple input files, that are meant to refer to the same video content. 

If you specify a file in a video container (eg: mkv, mp4, ogv, etc.), videoconv64 automatically tries to convert all the supported tracks in it, and specifically:

 * One video track (the first one) will be converted into h264 or mpeg1 (as specified by the `--codec` option).
 * All audio tracks will be extracted and converted into separate `.wav64` files. This is useful if the video has for instance dubbing in multiple languages.
 * All subtitle tracks will be extracted and converted into separate `.sub64` files. Again, this is useful in case subtitles are available I multiple languages.
 * All attached static images will be extracted and converted into separate `.sprite` files, after scaling them down to low resolution. This is useful to extract cover images for the video.

Example of usage:

```
$N64_INST/bin/videoconv64 -o filesystem --codec h264 --quality 80 introseq.mkv
```

Only one container can be specified as input file, as each videoconv64 invocation must process only a single video (in all its different tracks).

In addition to the container file, you can specify video, audio, subtitle or image files that are meant to augment or override the container contents. For instance:

```
$N64_INST/bin/videoconv64 -o filesystem --codec h264 --quality 80 introseq.mkv sub_eng.srt sub_spa.srt
```

In this example, the user specified additional subtitle files which will be converted and bound to the video. All subtitle tracks in `introseq.mkv` would be also processed, but this approach is normally useful when they are missing.

It is possible also to convert a video made only of separate tracks:

```
$N64_INST/bin/videoconv64 -o filesystem --codec h264 --quality 80 finale.m2v finale.aac sub_eng.vtt sub_ita.vtt cover.webm
```

The output will be something like this:

```
finale.h264
finale.wav64
finale.eng.sub64
finale.ita.sub64
finale.sprite
```

Notice that all files are renamed to the same basename (the video track name), so that at runtime they can all be treated as a "bundle", without the user having to tie them together in code.



