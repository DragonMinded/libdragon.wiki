Mkfont is the tool that is used to import a font from TrueType / OpenType format and convert it into the libdragon native `.font64` format. Mkfont is a sophisticated tool that performs many advanced optimizations automatically depending on the provided file. This page explains the various options and give some examples of the possible conversions.

If you want to learn how to draw text on the screen using a `.font64` file crated by Mkfont, you can have a look at the documentation at the top of [rdpq_text.h](https://github.com/DragonMinded/libdragon/blob/preview/include/rdpq_text.h) to get a feeling of the API. The documentation there contains also several examples.

## Command line options

These are the command line options supported by mkfont:

```
mkfont -- Convert TTF/OTF fonts into the font64 format for libdragon

Usage: ./mkfont [flags] <input files...>

Command-line flags:
   -o/--output <dir>         Specify output directory (default: .)
   -v/--verbose              Verbose output
   --no-kerning              Do not export kerning information
   --ellipsis <cp>,<reps>    Select glyph and repetitions to use for ellipsis (default: 2E,3)
   -c/--compress <level>     Compress output files (default: 1)
   -d/--debug                Dump also debug images

TTF/OTF specific flags:
   -s/--size <pt>            Point size of the font (default: whatever the font defaults to)
   -r/--range <start-stop>   Range of unicode codepoints to convert, as hex values (default: 20-7F)
                             Can be specified multiple times. Use "--range all" to extract all
                             glyphs in the font.
   --monochrome              Force monochrome output, with no aliasing (default: off)
   --outline <width>         Add outline to font, specifying its width in (fractional) pixels

It is possible to convert multiple ranges of codepoints, by specifying
--range more than one time.
```

### `--no-kerning`

By default, mkfont exports kerning information from the TTF font, if provided. Kerning allows font designers to specify spacing adjustments between specific couple of glyphs. The screenshots show a typical kerning adjustment, where some spacing is remove between the letters `T` and `a`, as the `a` glyph is small enough.

<img width="200" alt="Screenshot 2024-06-16 alle 16 24 55" src="https://github.com/DragonMinded/libdragon/assets/1014109/e2a3b98c-bb7c-4a9c-82be-0f3879a605d9">
<img width="200" alt="Screenshot 2024-06-16 alle 16 24 29" src="https://github.com/DragonMinded/libdragon/assets/1014109/45f9b652-ad56-4d6d-823e-85812ca40b92">

Left image is without kerning adjustments, right image is with kerning adjustment.

Kerning does increase `.font64` file size and brings some very tiny runtime overhead. For instance, the Pacifico font used in these screenshots is 10568 bytes (with default libdragon compression), and its size can be reduced to 9821 bytes by disabling kerning.

Normally, it is suggested to leave kerning on, unless the performance must be kept to the bare minimum (though in that case, it might be better to choose a font that doesn't require kerning rather than ignoring the kerning that the designer thought it was needed).


