Mkfont is the tool that is used to import a font from TrueType / OpenType format and convert it into the libdragon native `.font64` format. Mkfont is a sophisticated tool that performs many advanced optimizations automatically depending on the provided file. This page explains the various options and give some examples of the possible conversions.

In addition to TrueTypes, mkfont also supports bitmap fonts in the [BMFont format](https://www.angelcode.com/products/bmfont/doc/file_format.html). AngelCode BMFont is a tool that is normally used to convert TrueTypes to bitmaps, but it has also become a standard for providing bitmap fonts in PNG format and their associated metadata (list of glyphs, positions within the picture, etc.). Notice that you shouldn't use the BMFont to convert TrueType fonts (mkfont has many more N64-specific optimizations); the support is meant just for bitmap formats.

To quickly test a font, just drop it among the assets of the [fontgallery example](https://github.com/DragonMinded/libdragon/tree/preview/examples/fontgallery) and rebuild it. You can tweak conversions options in the `Makefile` if needed, but default conversion often gives a first reasonable result.

If you want to learn how to draw text on the screen using a `.font64` file crated by Mkfont, you can have a look at the documentation at the top of [rdpq_text.h](https://github.com/DragonMinded/libdragon/blob/preview/include/rdpq_text.h) to get a feeling of the API. The documentation there contains also several examples.

## Supported font types

rdpq_font currently supports 5 different font types:

| Name | High contrast | Low contrast |
| -- |  -- | -- |
| **Monochrome**. Old school fonts, hand drawn pixel by pixel. Each pixel is either solid or transparent, there is no aliasing. Today they are shipped in TTF format. These fonts lack an outline so typically they don't look very well in a low contrast setting. | <a href="https://github.com/DragonMinded/libdragon/assets/1014109/beac397f-afa9-4d01-b25c-bafc095caf1f"><img width="700" alt="Screenshot 2024-06-24 alle 13 59 49" src="https://github.com/DragonMinded/libdragon/assets/1014109/beac397f-afa9-4d01-b25c-bafc095caf1f"></a> | <a href="https://github.com/DragonMinded/libdragon/assets/1014109/7d651152-b17a-496a-a345-fecdc53ed94c"><img width="700" alt="Screenshot 2024-06-24 alle 13 59 52" src="https://github.com/DragonMinded/libdragon/assets/1014109/7d651152-b17a-496a-a345-fecdc53ed94c"></a> |
| **Monochrome with outline**. mkfont allows to add an outline to monochrome fonts during conversion. Doing this to monochrome fonts usually helps a lot with readability in low-contrast setting, at the expense of making the font roughly twice as big in memory. Both the color of the fill and the color of the outline can be changed at runtime. | <a href="https://github.com/DragonMinded/libdragon/assets/1014109/2ab62366-60c1-4ac0-ba12-8d4ed265f9c3"><img width="752" alt="Screenshot 2024-06-24 alle 13 57 11" src="https://github.com/DragonMinded/libdragon/assets/1014109/2ab62366-60c1-4ac0-ba12-8d4ed265f9c3"></a> | <a href="https://github.com/DragonMinded/libdragon/assets/1014109/c085d8cb-50fe-40cc-bcb2-39d23732a67a"><img width="752" alt="Screenshot 2024-06-24 alle 13 57 34" src="https://github.com/DragonMinded/libdragon/assets/1014109/c085d8cb-50fe-40cc-bcb2-39d23732a67a"></a> |
| **Aliased**. This is a standard, modern font face. While technically the font is still made of a single color, the font is fully anti-aliased (as each pixel encodes a transparency factor, like an alpha channel). Aliased fonts look extremely beautiful and round on CRTs even at 320x240, but sometimes they look a bit "blurry" in emulators (especially without upscaling). | <a href="https://github.com/DragonMinded/libdragon/assets/1014109/2170799c-3504-4b39-a5ff-f7606bd8d67a"><img width="752" alt="Screenshot 2024-06-24 alle 13 58 23" src="https://github.com/DragonMinded/libdragon/assets/1014109/2170799c-3504-4b39-a5ff-f7606bd8d67a"></a> | <a href="https://github.com/DragonMinded/libdragon/assets/1014109/304f19b0-6e8b-469a-80b8-2fd66ff720de"><img width="752" alt="Screenshot 2024-06-24 alle 13 58 26" src="https://github.com/DragonMinded/libdragon/assets/1014109/304f19b0-6e8b-469a-80b8-2fd66ff720de"></a> |
| **Aliased with outlines**. Just like for monochrome fonts, mkfont also allows to create outlines for aliased fonts. In this case, the size of the outline can be tuned with subpixel precision, so for instance it is possible to request a 1.5 pixel outline for a slightly bolder look. Both the outline color and the fill color can be changed at runtime. | <a href="https://github.com/DragonMinded/libdragon/assets/1014109/d4dde1b1-8fa6-499a-b9fc-32b7d4fc8b85"><img width="752" alt="Screenshot 2024-06-24 alle 15 48 45" src="https://github.com/DragonMinded/libdragon/assets/1014109/d4dde1b1-8fa6-499a-b9fc-32b7d4fc8b85"></a> | <a href="https://github.com/DragonMinded/libdragon/assets/1014109/91b0b964-ee5f-4552-84a6-4d71dcfd450a"><img width="752" alt="Screenshot 2024-06-24 alle 15 48 51" src="https://github.com/DragonMinded/libdragon/assets/1014109/91b0b964-ee5f-4552-84a6-4d71dcfd450a"></a> |
| **Bitmap fonts**. These fonts do not come from TTF files but rather BMFont files, so they are shipped as PNGs. This gives full creativity to the designer, as the font can embed gradients, or colors of any sort. Obviously, the font color cannot be changed at runtime, as it is pre-colored. At the same time, the font can contain outlines or drop-shadows to help in low contrast settings. | <a href="https://github.com/DragonMinded/libdragon/assets/1014109/f7267f13-f150-41d2-b17c-b171f54bf29f"><img width="752" alt="Screenshot 2024-06-24 alle 15 51 13" src="https://github.com/DragonMinded/libdragon/assets/1014109/f7267f13-f150-41d2-b17c-b171f54bf29f"></a> | <a href="https://github.com/DragonMinded/libdragon/assets/1014109/88c12afb-16cb-4ecf-8eae-1382a722902e"> <img width="752" alt="Screenshot 2024-06-24 alle 15 51 19" src="https://github.com/DragonMinded/libdragon/assets/1014109/88c12afb-16cb-4ecf-8eae-1382a722902e"></a>

## Basic mkfont usage

In its most basic usage, just call `mkfont` specifying the truetype font:

```
$ $N64_INST/bin/mkfont Roboto-Medium.ttf
```

This will generate a file called `Roboto-Medium.font64` in the same directory, that can be directly used with rdpq. For instance:

```C
const int ROBOTO = 1;

rdpq_text_register_font(ROBOTO, rdpq_font_load("rom:/Roboto-Medium.font64"));

[...]

rdpq_text_printf(NULL, ROBOTO, 100, 100, "Hello, %s!", "world");
```

You will normally want to run this as part of your Makefile (see fontgallery's [Makefile](https://github.com/DragonMinded/libdragon/blob/preview/examples/fontgallery/Makefile) for an example), but running `mkfont` manually can be useful to test its features.

> [!TIP]
> If you use libdragon docker, remember to use `libdragon exec mkfont` to run mkfont, or any other tool.

## Command line options

These are the command line options supported by mkfont:

```
mkfont -- Convert TTF/OTF/BMFont fonts into the font64 format for libdragon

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

BMFont specific flags:
   --format <format>         Specify the output texture format. Valid options are:
                             RGBA16, RGBA32, CI4, CI8 (default: RGBA16)
```

### `--size`

This is probably the most common option that you will likely need to use. It specifies the font height in pixels at which the font should be exported. Notice that, contrary to most TrueType fonts, font64 fonts are composed with bitmaps so they cannot be resized at runtime (well they could, but they'd look horrible). The bigger the size, the bigger will be the font64 file and thus the number of different textures that the font will be split upon.

For instance, the ASCII subset of Roboto at size 13 can be exported into a single 86x64 font atlas:

``` 
$ $N64_INST/bin/mkfont -v --size 13 Roboto-Medium.ttf
Converting: Roboto-Medium.ttf -> ./Roboto-Medium.font64
asc: 13 dec: -4 scalable:1 fixed:0
processing codepoint range: 0020 - 007F
aliased glyphs detected (format: 4 bpp)
created atlas 0: 86 x 64 pixels (94 glyphs)
collecting kerning information
compressed: ./Roboto-Medium.font64 (4680 -> 3459, ratio 73.9%)
```

<img width="258" src="https://github.com/DragonMinded/libdragon/assets/1014109/e4b0f818-3801-4c77-be4c-655dc626f506">

But if you try to raise the size to 16, it ends up being split into two atlases:

```
$ $N64_INST/bin/mkfont -v --size 16 Roboto-Medium.ttf
Converting: Roboto-Medium.ttf -> ./Roboto-Medium.font64
processing codepoint range: 0020 - 007F
aliased glyphs detected (format: 4 bpp)
created atlas 0: 126 x 64 pixels (83 glyphs)
created atlas 1: 14 x 60 pixels (11 glyphs)
collecting kerning information
compressed: ./Roboto-Medium.font64 (6592 -> 4699, ratio 71.3%)
```

First atlas:<br/>
<img width="378" src="https://github.com/DragonMinded/libdragon/assets/1014109/e32b84f3-2c5f-4b6a-952a-e7c9709f9412">
<br/>Second atlas:<br/>
<img width="42" src="https://github.com/DragonMinded/libdragon/assets/1014109/d10c1c40-fcff-47c7-8c7c-0ea9f31897aa">

Multiple atlases are handled just as well at runtime by minimizing texture loads and switches, but they are still more resource intensive to handle.

#### `--size` and bitmap fonts

`--size` is optional: if it is not specified, the font will be output to the default size decided by the font designer. In case of a modern, aliased TrueType fonts like those used on modern PCs, this size is pretty arbitrary and probably has little to do with your needs. On the other hand, especially in the retro gaming niche, there can be found many TTF fonts which are actually "bitmap" fonts, that is, they were hand-drawn into a 2D editor and then converted into the TTF format. In this case, assuming the conversion was done accurately, the default size will be the one at which the font reproduces itself correctly.

This is how a modern font like Roboto looks like in the Mac font previewer:

<img width="627" alt="Screenshot 2024-06-17 alle 17 25 53" src="https://github.com/DragonMinded/libdragon/assets/1014109/c78d32b6-1a77-4d9c-9283-87103e95b3e5">

The high resolution of the glyphs show that this is a vectorial font. This is how the atlas looks like after conversion by mkfont, with a zoom:

<img width="153" alt="Screenshot 2024-06-17 alle 17 27 24" src="https://github.com/DragonMinded/libdragon/assets/1014109/014d2265-d86c-4ea2-82e9-51dfc31a4f95">
<img width="115" alt="Screenshot 2024-06-17 alle 17 27 57" src="https://github.com/DragonMinded/libdragon/assets/1014109/5995e4da-89eb-4036-9c66-7bc7c63c85f5">

Looking at it in the context of an emulator will give to the font a blurred look:

<img width="407" alt="Screenshot 2024-06-17 alle 17 30 02" src="https://github.com/DragonMinded/libdragon/assets/1014109/61cb932a-5f9d-42c4-af09-fd92d7af8de1">

Emulators seem to somehow highlight the artifacts of aliasing at a low resolution. Things improve by turning on upscaling (eg: in Ares, turn on the "UHD Quality" option):

<img width="416" alt="Screenshot 2024-06-17 alle 17 29 29" src="https://github.com/DragonMinded/libdragon/assets/1014109/abb36113-c452-47f1-8096-f620448c7eb4">

This same text looks instead perfect on a CRT: it is very sharp and there doesn't seem to be evident aliasing artifacts.

This is instead an example a bitmap font in TTF format, when displayed in the Mac preview tool:

<img width="608" alt="Screenshot 2024-06-17 alle 17 36 45" src="https://github.com/DragonMinded/libdragon/assets/1014109/8e033f2a-3d51-4fdb-99d6-2e25b86320df">

It's pretty clear that this font was drawn pixel by pixel, and it is indeed a bitmap font. This is one of the atlases generated by mkfont, exporting at the font native size (that can be obtained by *not* specifying `--size` on the mkfont command line):

<img width="378" alt="Screenshot 2024-06-17 alle 17 39 12" src="https://github.com/DragonMinded/libdragon/assets/1014109/8a1a297d-79c8-4a5a-8a9e-8540c5b4db2e">

Glyphs are tightly packed but you can still tell each letter if you look closely. You can see that there is no antialiasing here, and each pixel is either fully solid or fully transparent.

Notice that sometimes, bitmap fonts like the one above are incorrectly converted to ttf format without specifying their native size. In this case, even if you don't specify `--size` on the command line, a wrong size will be automatically selected and the font will have aliasing artifacts. This is an example of the above font, forced at a non native size, and you can see that there is indeed aliasing:

<img width="894" alt="Screenshot 2024-06-17 alle 17 50 32" src="https://github.com/DragonMinded/libdragon/assets/1014109/b532687e-0421-4b71-a15b-5665fccc428a">

Even without looking at the atlas itself, you can check the output of mkfont in verbose mode. For bitmap fonts, you should see something like this:

```
monochrome glyphs detected (format: 1bpp)
```

while aliased fonts will make mkfont output this line instead:

```
aliased glyphs detected (format: 4 bpp)
```


### Technical details on atlas generations

Internally, mkfont and rdpq_font handle 4 different types of fonts, with different atlases:

 * Aliased, no outline: in this case, atlases are generated using the I4 texture format (4 bpp). Each texel encodes up to 16 levels of transparency (coverage) that are used to reproduce the aliasing effect. As described above, the effect happens to work much better on CRTs than on emulators.
 * Aliased, outline: in this case, atlases are generated using the IA8 texture format (8 bpp). Each texel encodes up to 16 levels of transparency in the alpha channel, and up to 16 color gradients interpolating between the fill color and the outline color.
 * Monochrome, no outline: in this case, atlases are generated using a special 1 bpp packed format, since each texel requires just 1 bit to encoded. While RDP does not natively support 1 bpp, a trick is used by encoding 4 layers into a CI4 atlas and then using special palettes to isolate each layer. Fonts packed in this format are extremely tight.
 * Monochrome, outline: in this case, atlases are generated using a special 2 bpp packed format. In fact, for each texel we have 3 possible values to encode: either the texel is transparent, or it is part of the outline, or it is part of the glyph. This means that 2 bits are enough, and using a trick similar to the previous one, we can encode two layers into a CI4 atlas.

In all the above cases, fonts are encoded without specific colors, and it is possible to choose the colors at runtime.

### Choosing the look on N64: `--monochrome` and `--outline`

These two options control the way the font will look like on the N64. Specifically:

 * `--monochrome` will force the font to be fully monochromatic (1 color without alpha). This means that there will be no aliasing performed on glyphs contours, as each pixel will be either "full" or "empty". This option is automatically selected when the provided TTF is a "bitmap" font, which is common 







### `--range` and Unicode

By default, `mkfont` only exports glyphs in the ASCII range. Nonetheless, rdpq_text and mkfont are fully Unicode aware: all printing functions accept UTF-8 strings, and mkfont is able to generate fonts with glyphs coming from the full Unicode range.

To export more glyphs, you must explicitly use `--range`, possibly multiple times, to specify range of glyphs that you want to be exported. Please refer to an [Unicode range table](https://jrgraphix.net/r/Unicode/) to quickly find interesting ranges of codepoints.

For instance, if you want to also export Hiragana and Katakana glyphs to be able to write Japanese text, use:

```
$ $N64_INST/bin/mkfont -v --size 13 --range 20-7F --range 3000—30FF arial-unicode-ms.ttf
Converting: arial-unicode-ms.ttf -> ./arial-unicode-ms.font64
processing codepoint range: 0020 - 007F
monochrome glyphs detected (format: 1bpp)
created atlas 0: 64 x 20 pixels (94 glyphs)
processing codepoint range: 3000 - 30FF
created atlas 1: 64 x 64 pixels (151 glyphs)
created atlas 2: 112 x 21 pixels (89 glyphs)
compressed: ./arial-unicode-ms.font64 (10464 -> 6385, ratio 61.0%)
```

In the above example, mkfont generates one atlas for the ASCII range, and two of them for the Katakana range. mkfont will always generate disjoint atlases for different ranges. This is because normally characters from different ranges are less likely to be used in the same text (eg: how many times the same text will mix Japanese and Greek glyphs?), with the obvious exceptions of ASCII characters.

After exporting, using Unicode glyphs is as easy as referencing them in your source code:

```C
rdpq_text_printf(NULL, FONT_ARIAL_UNICODE, 100, 100, "いつ にほんに いきますか。");
```

The string must be written in UTF-8 in the source code, which should be the default of any modern programming editor.

<img width="360" alt="Screenshot 2024-06-17 alle 12 31 08" src="https://github.com/DragonMinded/libdragon/assets/1014109/c0bec270-f94f-4764-aa1f-523bc5969361">


### `--no-kerning`

By default, mkfont exports kerning information from the TTF font, if provided. Kerning allows font designers to specify spacing adjustments between specific couple of glyphs. The screenshots show a typical kerning adjustment, where some spacing is remove between the letters `T` and `a`, as the `a` glyph is small enough.

<img width="200" alt="Screenshot 2024-06-16 alle 16 24 55" src="https://github.com/DragonMinded/libdragon/assets/1014109/e2a3b98c-bb7c-4a9c-82be-0f3879a605d9">
<img width="200" alt="Screenshot 2024-06-16 alle 16 24 29" src="https://github.com/DragonMinded/libdragon/assets/1014109/45f9b652-ad56-4d6d-823e-85812ca40b92">

Left image is without kerning adjustments, right image is with kerning adjustment.

Kerning does increase `.font64` file size and brings some very tiny runtime overhead. For instance, the Pacifico font used in these screenshots is 10568 bytes (with default libdragon compression), and its size can be reduced to 9821 bytes by disabling kerning.

Normally, it is suggested to leave kerning on, unless the performance must be kept to the bare minimum (though in that case, it might be better to choose a font that doesn't require kerning rather than ignoring the kerning that the designer thought it was needed).

### `--ellipsis`

This option allows to configure the glyph to use as ellipsis when drawing in the `WRAP_ELLIPSES` word wrap mode. rdpq_text allows to specify several word wrap modes:

```C
typedef enum {
    WRAP_NONE = 0,         ///< Truncate the text (if any)
    WRAP_ELLIPSES = 1,     ///< Truncate the text adding ellipsis (if any)
    WRAP_CHAR = 2,         ///< Wrap at character boundaries 
    WRAP_WORD = 3,         ///< Wrap at word boundaries 
} rdpq_textwrap_t;
```
which can be specified as text parameters:

```C
typedef struct rdpq_textparms_s {
    int16_t width;           ///< Maximum horizontal width of the paragraph, in pixels (0 if unbounded)
    int16_t height;          ///< Maximum vertical height of the paragraph, in pixels (0 if unbounded)
    [...]
    rdpq_textwrap_t wrap;    ///< Wrap mode
```

When `WRAP_ELLIPSES` is specified, the text is truncated to the specified width, and the ellipsis character is inserted to show elision:

<img width="467" alt="Screenshot 2024-06-16 alle 22 45 54" src="https://github.com/DragonMinded/libdragon/assets/1014109/4ed6275c-758f-4be2-9ed3-d11da6038a21">

By default, three ASCII full stops (U+2E `.`) are inserted as ellipses, but `--ellipses` allows to configure this. It is possible in fact to specify a custom codepoint to use for ellipses and the number of repetitions. For instance, the use the more compact Unicode ellipsis character (U+2026 `…`), the syntax to use is `--ellipses 2026,1`.






