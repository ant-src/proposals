# Proposal: images

2026-12-08 · draft · the first built-in package; follows `packages-2.md`

## Summary

A built-in package `ant/image` decodes PNG, JPEG and GIF, encodes them, and resizes, crops and
draws. It is Go's `image`, `image/png`, `image/jpeg`, `image/gif` and `golang.org/x/image/draw`,
compiled into `ant` and imported by name. An image is a plain record: a width, a height, and its
pixels as `Bytes`, four bytes to a pixel, as the web's `ImageData` holds them.

```sh
ant add ant/image
```

```ant
import "ant/image" { Image }

let photo = try Image.decode(try File.readBytes("photo.jpg"))
let small = photo.resize(320, photo.height * 320 / photo.width)
try File.writeBytes("thumb.png", try small.toPng())
```

- **One record, one layout.** `Image = { width: int, height: int, pixels: Bytes }`, with red, green,
  blue and alpha for each pixel, row by row from the top left, not premultiplied. Ant code reads and
  writes pixels by index, and every function takes and returns this one type.
- **Eleven functions** on `Image`: `new`, `decode`, `info`, `toPng`, `toJpeg`, `toGif`, `at`, `set`,
  `crop`, `resize`, `draw`. Each one is a Go call or a few.
- **Go's codecs, Go's behavior.** A file Go decodes, this decodes, and the bytes an encoder writes
  are the bytes Go writes. What Go leaves out, such as EXIF orientation and color profiles, this
  leaves out.
- **The mechanism comes with it.** Built-in packages are designed in `packages-2.md` and built with
  the first of them. This is that package, so it brings the import by name, the lock line, the
  declaration file in the binary and `ant.WithPackage`.
- **Costs 0.49 MiB** in `ant`, measured. The wasm build does not have it.

## Motivation

Programs that work with files meet images. A file manager previews them, a static site builder makes
thumbnails, a script resizes screenshots for a bug report, a test compares a rendered page with a
golden picture, and a server answers with a chart or an avatar. Ant has none of it today: `Bytes`
holds the file, and nothing reads it.

Three ways exist now, and each fails a common case:

1. **Run a tool through `Cmd`,** ImageMagick, `vips` or `chafa`. That needs the tool installed on
   every machine the script runs on, in a version with the same flags. A script that should run
   anywhere `ant` runs cannot count on it.
2. **Write the decoders in Ant.** A PNG decoder needs DEFLATE, a JPEG decoder Huffman tables and an
   inverse DCT, a GIF decoder LZW. In Go that is about 5,000 lines without encoders. In Ant it is
   also slow: a loop that turns a 1920×1080 image gray, one pixel per turn, takes 1.0 s in `ant`
   where Go takes about 2 ms. Go decodes an 8.3 MP JPEG in 204 ms, and at that rate Ant would take
   well over a minute.
3. **Embed Ant in a Go program** and add a host namespace. That works, but only for the host's own
   users, and `ant check` sees the namespace only through a declaration file beside the script.

Go has the codecs in its standard library, well tested and fuzzed, and `golang.org/x/image` adds the
scaling. Built-in packages exist for this case: Go code that many programs want, too slow or too
large to write in Ant, and not wanted by every program.

## Prior art

- **Go** has `image.Image`, an interface of `Bounds`, `ColorModel` and `At`, and a concrete type for
  each layout: `RGBA`, `NRGBA`, `Paletted`, `YCbCr`, `Gray`, `CMYK`, and 16-bit forms of the first
  ones. A decoder returns the layout of the file. `image.Decode` picks the decoder by the first
  bytes of the input, from the formats that were registered by a blank import. `DecodeConfig` reads
  only the header, and the documentation asks a program to call it first for untrusted input.
  `golang.org/x/image/draw` scales with four interpolators, `NearestNeighbor`, `ApproxBiLinear`,
  `BiLinear` and `CatmullRom`. Taken: the codecs, sniffing by the first bytes, the header read, the
  advice on untrusted input, and the scalers. Not taken: the many layouts (Alternatives).
- **The web's `ImageData`** has `width`, `height` and `data`, four bytes per pixel in the order red,
  green, blue, alpha, "row by row from top to bottom, starting with 0 for the top left pixel".
  Reading it from a canvas converts from premultiplied alpha, so its values are not premultiplied.
  Taken: the record and its layout.
- **p5.js and Processing** give a sketch `pixels`, a flat array with "four elements in the `pixels`
  array, one for each RGBA value", which a sketch changes in a loop and writes back. That is the
  common way a beginner touches pixels. Taken: pixels as plain data to index.
- **Bun** ships `Bun.Image` since 1.3.14, "a chainable image pipeline for decoding, resizing,
  rotating, and re-encoding". Its JPEG, PNG and WebP codecs are linked into the binary, and other
  formats come from the operating system where it has them. Its resize defaults to Lanczos3. Taken:
  a runtime builds images in. Not taken: formats that depend on the operating system, since then a
  script decodes a file on one machine and fails on another.
- **Deno** has the web's `createImageBitmap`, with a decoder built on Rust's `image` crate and no
  encoder. **Node** has nothing built in. `sharp`, which wraps the native `libvips`, is what people
  install.
- **Rust's `image` crate** reads a file into a `DynamicImage`, an enum of layouts, and most code
  turns it into `RgbaImage`, an `ImageBuffer<Rgba<u8>, Vec<u8>>`. `resize` keeps the aspect ratio
  and `resize_exact` does not. Its filters are `Nearest`, `Triangle`, `CatmullRom`, `Gaussian` and
  `Lanczos3`. Taken: one 8-bit RGBA buffer is the common case.
- **Python** has no image decoding in its standard library. It removed `imghdr`, which only guessed
  a format, in 3.13. People install Pillow, written in C, whose `Image.open` "is a lazy operation"
  that reads the header first.
- **Java** has `javax.imageio` in the JDK, which reads and writes BMP, GIF, JPEG, PNG, TIFF and
  WBMP.
- **Odin** has `core:image` in its core library, with codecs written in Odin for PNG, JPEG, BMP,
  QOI, TGA, Netpbm and BNG, each with `load` and `save`.
- **Dart's `image` package** is "written in pure Dart with no native dependencies". It is the case
  of codecs written in the language itself, which Ant cannot afford yet (Motivation).

## Decisions

| Decision                                                  | Why                                                                                      |
| --------------------------------------------------------- | ---------------------------------------------------------------------------------------- |
| A built-in package, not part of the prelude               | Most programs never touch an image, and those that do say so in `ant.json`               |
| Go's codecs and scalers, as they are                      | Tested and fuzzed, and the rule for the library is to follow Go                          |
| One record type with 8-bit RGBA pixels, not premultiplied | Ant code indexes `Bytes` directly, and every function takes one type                     |
| A record, not an opaque type                              | Pixels are data to read and write, `==` compares two images, and nothing hides behind it |
| Color channels are `int`                                  | `Color{ r: 255, g: 0, b: 0 }` checks with no conversion, as `Bytes.fromArray` takes ints |
| One encoder for each format                               | Each takes only its own options, as `png.Encode` and `jpeg.Encode` do                    |
| Formats are named by strings in `Info`                    | They are Go's names, `png`, `jpeg`, `gif`, read from a file to print or compare          |
| Filters are types, defaulting to `CatmullRom{}`           | The checker sees a wrong name, and the default is the sharpest scaler Go has             |
| Only what an Ant module could declare                     | The package can be rewritten in Ant, or wrapped, and no caller can tell                  |
| PNG, JPEG and GIF, and no other format                    | Go's standard library has these three. WebP and the rest are later, measured (Costs)     |
| `ant/image@0` first                                       | The API can change with the first users, and `ant/image@1` then keeps it                 |

## The package

The path is `ant/image`, as `packages-2.md` names built-in packages: `ant/` and one word. A project
adds it with `ant add ant/image`, which names the entry by its path, `ant/image`, and writes the
highest version the binary has:

```json
{ "dependencies": { "ant/image": "ant/image@0" } }
```

and the lock gets the line

```
ant/image 0 builtin
```

The code imports it by that name, `import "ant/image" { Image }`, as any package.

A script with no project pins it in the import: `import "ant/image@0" { Image }`. Nothing is
fetched, and a program that only uses built-in packages needs no network.

The package is one module, a declaration file inside `ant`, and a Go function for each `func` in it.
`ant check`, `ant doc` and the editors read the file from the binary, as they read `prelude.d.ant`.

Every name the file declares is one an Ant module could export: the types are unqualified, and every
function is declared on `Image`. An import of `{ Image }` brings all eleven functions, as an import
of a type brings the functions declared on it (`ant-lang.md` section 10). A value reaches them
through `.`, so `photo.resize(320, 180)` is `Image.resize(photo, 320, 180)`.

### The declaration

```
//! Package image decodes, encodes, and changes raster images in PNG, JPEG, and GIF.

// Image is a picture of width × height pixels. pixels holds four bytes for each pixel, red, green,
// blue, and alpha, row by row from the top left with no gaps between rows, so the pixel at x, y
// starts at byte (y * width + x) * 4. The colors are not premultiplied by alpha: a pixel with alpha
// 0 may hold any color, and is invisible.
type Image = { width: int, height: int, pixels: Bytes }

// Color is one pixel, each channel from 0 to 255, not premultiplied. Color{ r: 255, g: 0, b: 0 } is
// opaque red.
type Color = { r: int, g: int, b: int, a: int = 255 }

// Info is what the header of an encoded image says: its format, "png", "jpeg", or "gif", and its
// size in pixels.
type Info = { format: string, width: int, height: int }

// Nearest takes the nearest source pixel: fast, and blocky when it enlarges.
type Nearest = {}

// Bilinear blends the four nearest source pixels.
type Bilinear = {}

// CatmullRom uses the Catmull-Rom cubic: the slowest, and the sharpest when an image shrinks.
type CatmullRom = {}

// Filter is the way Image.resize computes a pixel.
type Filter = Nearest | Bilinear | CatmullRom

// Image.new returns an image of width × height pixels, each fill, transparent by default. It panics
// if width or height is negative, or if the pixels would be more than 2^31 − 1 bytes.
func Image.new(width: int, height: int, fill: Color = Color{ r: 0, g: 0, b: 0, a: 0 }): Image

// Image.decode decodes a PNG, a JPEG, or a GIF, telling them apart by their first bytes. Of a GIF
// with several frames it returns the first.
func Image.decode(bytes: Bytes): Result[Image, Error]

// Image.info reads only the header of a PNG, a JPEG, or a GIF. Call it first on bytes from outside
// the program: a file of a few bytes can declare an image that takes gigabytes to decode.
func Image.info(bytes: Bytes): Result[Info, Error]

// Image.toPng encodes img as a PNG, without the alpha channel when every pixel is opaque.
func Image.toPng(img: Image): Result[Bytes, Error]

// Image.toJpeg encodes img as a baseline JPEG with 4:2:0 chroma, at quality 1 to 100. A quality
// outside that range is taken as the nearest end. JPEG has no alpha: a pixel's color is
// premultiplied by its alpha first, so a transparent pixel is black.
func Image.toJpeg(img: Image, quality: int = 75): Result[Bytes, Error]

// Image.toGif encodes img as a GIF of one frame, in the 256 colors of the Plan 9 palette with
// Floyd-Steinberg dithering. A pixel's color is premultiplied by its alpha first.
func Image.toGif(img: Image): Result[Bytes, Error]

// Image.at returns the pixel at x, y. It panics if x or y is outside the image.
func Image.at(img: Image, x: int, y: int): Color

// Image.set changes the pixel at x, y to c. It panics if x or y is outside the image, or if a
// channel of c is outside 0 to 255.
func Image.set(img: Image, x: int, y: int, c: Color): void

// Image.crop returns a copy of the width × height pixels of img from x, y. It panics unless that
// rectangle lies inside img.
func Image.crop(img: Image, x: int, y: int, width: int, height: int): Image

// Image.resize returns img scaled to width × height pixels by filter. It panics as Image.new does.
func Image.resize(img: Image, width: int, height: int, filter: Filter = CatmullRom{}): Image

// Image.draw draws src over dst with its top left at x, y, blending by src's alpha. The parts of
// src that fall outside dst are left out, so x and y may be negative.
func Image.draw(dst: Image, src: Image, x: int, y: int): void
```

### Semantics

- **A malformed image is a program error.** Every function given an `Image` whose `pixels` does not
  hold `width × height × 4` bytes, or whose width or height is negative, panics before it does
  anything. The fields are public, so a program can make such a record, as it can call `Bytes.copy`
  with a range that does not fit.
- **Failures of data are `Err`.** A decoder's messages are Go's, such as `image: unknown format` and
  `png: invalid format: invalid checksum`. An image whose pixels would be more than 2^31 − 1 bytes,
  the limit of `Bytes`, is `Err` from `decode`, with `image: too large` and its size. An encoder
  returns Go's error for a size its format cannot hold: no side of 65,536 pixels or more in JPEG and
  GIF, and no empty image in PNG.
- **What a decoder makes.** Go returns each file in its own layout, and `decode` converts it to the
  one layout. A 16-bit PNG keeps the high byte of each channel. A paletted PNG or a GIF becomes its
  colors, and the transparent index alpha 0. A grayscale image gets three equal channels. A JPEG is
  converted from YCbCr, and a CMYK JPEG from CMYK, as Go converts them. When Go already returns the
  layout, as for an 8-bit PNG with alpha, the pixels are handed over without a copy.
- **What Go does not do.** EXIF orientation is not applied, so a photo from a phone may come out on
  its side. Color profiles, gamma and the PNG text chunks are ignored. Arithmetic-coded, 12-bit and
  lossless JPEGs are `Err`, as Go reports them.
- **Resizing and drawing blend in premultiplied alpha,** as Go does, so a transparent pixel's color
  does not bleed into its neighbors.
- **New images.** `crop` and `resize` return new pixels. `set` and `draw` change `dst` in place and
  no other function changes its argument.
- **Goroutines.** An image is a record over `Bytes`, so it is shared as `Bytes` is (`ant-lang.md`
  section 11). Two goroutines that change one image at once are a data race on its bytes.

### Examples

A terminal preview of an image, as `walk` draws one. Each character cell shows two pixels: `▄` in
the color of the lower one, on a background in the color of the upper one.

```ant
import "ant/image" { Image }

func preview(path: string, columns: int): Result[void, Error] {
  let img = try Image.decode(try File.readBytes(path))
  let rows = img.height * columns / img.width / 2
  let small = img.resize(columns, rows * 2)
  for y in Iter.range(0, rows) {
    var line = ""
    for x in Iter.range(0, columns) {
      let up = small.at(x, y * 2)
      let down = small.at(x, y * 2 + 1)
      line += "\u{1b}[48;2;${up.r};${up.g};${up.b}m\u{1b}[38;2;${down.r};${down.g};${down.b}m▄"
    }
    println(line + "\u{1b}[0m")
  }
  Result.ok(void)
}
```

Bytes from outside the program, checked by their header before they are decoded:

```ant
import "ant/image" { Image }

func load(bytes: Bytes): Result[Image, Error] {
  let info = try Image.info(bytes)
  if info.width * info.height > 50_000_000 {
    return Result.err(Error{ message: "${info.format} of ${info.width}×${info.height} is too large" })
  }
  Image.decode(bytes)
}
```

A photo in a white frame, with a logo in its corner:

```ant
import "ant/image" { Image, Color }

let photo = try Image.decode(try File.readBytes("photo.jpg"))
let logo = try Image.decode(try File.readBytes("logo.png"))
let framed = Image.new(photo.width + 20, photo.height + 20, Color{ r: 255, g: 255, b: 255 })
framed.draw(photo, 10, 10)
framed.draw(logo.resize(16, 16), framed.width - 26, framed.height - 26)
try File.writeBytes("framed.jpg", try framed.toJpeg(quality: 90))
```

Pixels by index, for what the package does not do:

```ant
import "ant/image" { Image }

// gray turns img to shades of gray in place, by the weights of ITU-R BT.601.
func gray(img: Image): void {
  let px = img.pixels
  var i = 0
  while i < len(px) {
    let y = (int(px[i]) * 299 + int(px[i + 1]) * 587 + int(px[i + 2]) * 114) / 1000
    px[i] = byte(y)
    px[i + 1] = byte(y)
    px[i + 2] = byte(y)
    i += 4
  }
}
```

Each example checks and runs with `ant` master against a module written in Ant with the same
declarations, imported as `"image"`: `ant` master takes no name with a `/` yet. The module stands
in for the package, so it shows that the signatures are what Ant code can call. It does not show
what the package does.

## The mechanism

`packages-2.md` (Built-in packages) designs it, and this proposal builds it as written there, for
one package. In short:

- A path of `ant/` and one word names a built-in package, and every other path whose first segment
  has no dot is reserved. `ant add ant/image`, `ant.json` and a pinned import accept one, and the
  lock line has `builtin` in place of a hash.
- `ant add` names the entry by the path, and a name of `ant/` and one word stands only for that
  built-in package, so a project imports `"ant/image"` and a script `"ant/image@0"`. The name `ant`
  alone is reserved.
- The `ant` command holds the package's declaration file and its Go functions. Loading an import of
  it binds the module from them and reads no file.
- `ant.Package` and `ant.WithPackage` let a Go host add a built-in package as it adds a namespace
  with `ant.Namespace` and `ant.WithNamespace`. `ant` adds `image` that way. A host that embeds Ant
  has no `image` until it adds it.
- `ant vendor` copies nothing for it, since its lock line has no tree, and a host that loads from an
  `fs.FS` binds it as any host does: when it added it with `ant.WithPackage`.
- The wasm build has none (Open questions).

One point is new. A host's namespace cannot give a field a default or a parameter a record literal
as its default today, "which only the standard library fills". A built-in package can. `Color.a`
defaults to 255, and `Image.new` and `Image.resize` have record defaults. The mechanism fills them
as it fills the prelude's.

## Spec changes

- `packages.md`: built-in packages, from `packages-2.md`. The paths under `ant/`, versions, the lock
  line and `ant vendor` skipping it, script pins, and a host that does not have the package.
- `ant-lang.md` section 10, Packages: a fifth form of an import path, a built-in package pinned by a
  script, `ant/image@0`. A name in the project file may stand for a built-in package. Declaration
  files: the declaration file of a built-in package, whose unqualified names are the module's
  exports and not names of the prelude.
- `image.md`, new: the package. The declaration as above, then the semantics, as `stdlib.md`
  describes a namespace. The README lists it.
- `check.md`: `missing-module` for a built-in package that the host does not have.
- The Go API: `ant.Package` and `ant.WithPackage`.
- `ant/docs`: a page for the package, as the pages under `lib/` describe a namespace, every example
  tested. The guide to packages gets a section on built-in packages. The notes for agents name the
  package.

## Implementation

In an order that keeps each step testable:

1. **The spec,** as above.
2. **The mechanism.** `ant.Package{ Path, Version, Signatures, Funcs }` and `ant.WithPackage`. The
   project and lock code accept a path without a dot. The loader binds an import of one from the
   package, the checker reads its declaration file, and `ant doc`, `ant code`, the language server
   and the debugger open that file. Tested with a small package that exists only in the tests.
3. **The package,** as the Go package `ant-lang.org/builtin/image`, which exports `Package`. Its
   declaration file is embedded from `image.d.ant`. `cmd/ant` adds it.
   - Decoding converts with `image/draw` into an `*image.NRGBA` unless the decoder already returned
     one with a stride of four times its width. `value.NewBytes` adopts the slice.
   - The encoders, `crop` and `draw` wrap the `Bytes` in an `*image.NRGBA` over `View()`, with no
     copy.
   - `resize` scales into a new `*image.NRGBA`. Go's scalers have faster paths for an `*image.RGBA`
     destination: for `Nearest` scaling into `RGBA` is about seven times faster on a large image,
     before the conversion back (Costs). The implementation measures both ways and keeps the faster
     one for each filter.
   - Tests: a corpus of small files, 8- and 16-bit PNGs of each color type, paletted, interlaced,
     baseline and progressive JPEGs, grayscale and CMYK JPEGs, a GIF with transparency and one with
     several frames, and broken files. Each decoded image is compared with Go's own decode, pixel by
     pixel. The fuzz tests run `decode` on mutated files.
4. **The docs page** and the guide.

## Costs

Measured on 2026-12-08 with ant master `ca1bd02e` and Go 1.27.1, built as a release is (no cgo,
`-trimpath`, `-s -w`), for darwin/arm64, with each Go function called so that the linker keeps it:

| Linked into `ant`                                  | Size     | Added     |
| -------------------------------------------------- | -------- | --------- |
| Nothing more, as today                             | 11.8 MiB |           |
| The three decoders                                 | 12.0 MiB | +0.18 MiB |
| And the three encoders                             | 12.2 MiB | +0.36 MiB |
| And the scalers and `draw`: **this proposal**      | 12.3 MiB | +0.49 MiB |
| And WebP decoding, `golang.org/x/image/webp`       | 12.4 MiB | +0.61 MiB |
| And BMP and TIFF, `golang.org/x/image/bmp`, `tiff` | 12.5 MiB | +0.68 MiB |

The same for the wasm build, which this proposal leaves without the package: +1.03 MiB as built,
+0.23 MiB compressed with gzip, on 21.8 MiB and 5.3 MiB today.

- `ant version` starts in 5.4 ms with the package linked and in 5.9 ms without, which is the noise
  of the measurement.
- `golang.org/x/image` becomes the third module outside Go's standard library that `ant` links,
  beside `golang.org/x/text` and `golang.org/x/mod`. Version 0.48.0 needs `golang.org/x/text`
  0.44.0, one minor version above what `ant` has.
- The code is estimated, not measured: about 500 lines of Go for the mechanism and about 400 for the
  package, without tests.
- **Memory.** Four bytes for each pixel, where Go keeps a JPEG in YCbCr at 1.5 bytes. An 8.3 MP
  photo takes 32 MiB, and the conversion takes 45 ms.
- **A 16-bit PNG loses its low byte.**

The speed is Go's, on the same 3840×2160 JPEG of 8 MiB, on an Apple M4 Pro:

| Step                                                    | Time             |
| ------------------------------------------------------- | ---------------- |
| Decode the JPEG                                         | 204 ms           |
| Convert to the one layout                               | 45 ms            |
| Read the header only                                    | < 0.1 ms         |
| Encode as PNG                                           | 577 ms           |
| Decode that PNG                                         | 200 ms           |
| Encode as JPEG, quality 75                              | 151 ms           |
| Encode a 640×360 copy as GIF                            | 56 ms            |
| Resize to 160×90, `Nearest` / `Bilinear` / `CatmullRom` | 0.2 / 30 / 61 ms |
| Resize to 1920×1080, the same three                     | 36 / 68 / 103 ms |

The same resizes into Go's premultiplied `RGBA` take 0.04 / 30 / 61 ms and 5 / 60 / 96 ms. Ant code
that touches each pixel runs at about 2 million pixels a second (Motivation), so a loop over a
thumbnail is instant, and a loop over a photo takes seconds.

## Non-goals

- **Image processing.** Blur, sharpen, rotation, color adjustment, histograms. Ant packages can
  build them on `pixels`, and the ones that need Go's speed get a proposal of their own.
- **Formats that Go does not have,** such as HEIC and AVIF, and formats the operating system
  provides. A script decodes the same files on every machine.
- **Vector graphics, fonts and text.** `golang.org/x/image/font` and `vector` exist, and drawing
  text is a larger API than this one.
- **Layouts beyond 8-bit RGBA,** for images with 16 bits a channel or in a color space other than
  sRGB.

## Later

- **WebP decoding,** +0.13 MiB measured, from `golang.org/x/image/webp`, which decodes and does not
  encode. Much of the web serves WebP, so a program that fetches images meets it.
- **BMP and TIFF,** +0.07 MiB together, from `golang.org/x/image`.
- **Animated GIFs,** with Go's `DecodeAll` and `EncodeAll`: the frames, their delays and how each
  one is disposed. Go returns frames that are not composited, and a useful API would composite them.
- **EXIF orientation,** as a function that reads it, and rotation and mirroring to apply it.
- **The PNG compression level.** Go's encoder has four, and the default is the slowest above.

## Alternatives considered

- **In the prelude,** as an `Image` namespace beside `Json`. No `ant add`. But every program would
  carry it, and the prelude has no versions, so the API could never break and never be replaced.
- **Codecs written in Ant,** as an ordinary package. No Go code, and the wasm build could have it.
  But it is 5,000 lines of Go to port, and hundreds of times slower (Motivation). The API keeps this
  open: everything it declares is something an Ant module can declare.
- **Go's model:** an interface `Image` with a type for each layout. No conversion, and a 16-bit PNG
  keeps its bits. But Ant code that reads pixels would branch on the type, and a function on pixels
  would be written once for each layout. The web, p5.js and most Rust code settle on one buffer.
- **An opaque `Image`** with `width`, `height` and `pixels` as functions. Its invariant could not be
  broken. But `pixels` would have to return a copy, or a `Bytes` that changes the image, which is
  the record again. And private fields are a proposal of their own.
- **Channels as `byte`.** The type of what `pixels` holds. But `Color{ r: 255 }` then needs
  `byte(255)`, since a literal takes a field's type only in a declaration, and arithmetic on a
  channel overflows at 255.
- **One package for each format,** `png`, `jpeg` and `gif`, as Go splits them. But a program reads
  files whose format it does not know, so it would import all three, and the sniffing needs all
  three in one place anyway.
- **One encoder with a format argument,** `img.encode("jpeg", quality: 90)`. One function instead of
  three. But `quality` would mean nothing to two formats of three.
- **Formats as types** in `Info`, `Png | Jpeg | Gif`. The checker would see a misspelled format. But
  a program prints or compares the name it read from a file, and every new format would add a type.
- **Lanczos3,** which Bun and `walk` use. Go's `x/image/draw` has no Lanczos kernel, so it would be
  code of Ant's own. `CatmullRom` is a cubic close to it.
- **A size limit in `decode`,** a parameter for the most pixels to accept. Safer by default for
  untrusted input. But Go has none, and `info` answers the same question before the decode, as Go's
  documentation advises.

## Open questions

Each has the answer that this text assumes.

1. **The wasm build.** `packages-2.md` gives it no built-in package, because a browser has no
   sockets and no files and size counts there. Neither reason holds for `image`, which needs only
   memory, and it costs 0.23 MiB compressed. The online editor and the playground could show images
   in a page. Assumed: none, as `packages-2.md` has it, until a program in the browser needs it.
2. **`ant/image@0` or `ant/image@1`.** `@0` makes no promise, and the API can still change. Assumed:
   `@0` for the first release with the package.
3. **WebP now.** It is 0.13 MiB, decoding only. Assumed: later, so that the first release has Go's
   standard library alone.
4. **The name of the record.** `import "ant/image" Img` gives `Img.Image`, as Go has
   `image.Image`. The examples import `{ Image }`, which reads better. Assumed: `Image`.

## Sources

Read on 2026-12-08, with the sentences in quotation marks taken from them:

- Go's `image` packages: `image/format.go`, `image/png`, `image/jpeg`, `image/gif` in Go 1.27.1, and
  `golang.org/x/image/draw` and `webp` at v0.48.0: <https://pkg.go.dev/golang.org/x/image/draw>,
  <https://pkg.go.dev/golang.org/x/image/webp>
- `ImageData` and premultiplied alpha:
  <https://html.spec.whatwg.org/multipage/imagebitmap-and-animations.html#the-imagedata-interface>,
  <https://html.spec.whatwg.org/multipage/canvas.html>
- p5.js `pixels`: <https://p5js.org/reference/p5/pixels/>,
  <https://p5js.org/reference/p5/loadPixels/>
- `Bun.Image`: <https://bun.com/docs/runtime/image>, <https://bun.com/blog/bun-v1.3.14>
- Deno's `createImageBitmap`: <https://docs.deno.com/api/web/~/createImageBitmap>,
  <https://github.com/denoland/deno/blob/main/ext/image/01_image.js>
- Node and `sharp`: <https://nodejs.org/api/index.html>, <https://sharp.pixelplumbing.com/>
- Rust's `image` 0.25.10: <https://docs.rs/image/latest/image/enum.DynamicImage.html>,
  <https://docs.rs/image/latest/image/imageops/enum.FilterType.html>
- Python: <https://docs.python.org/3/library/imghdr.html>,
  <https://pillow.readthedocs.io/en/stable/reference/Image.html>
- Java's Image I/O:
  <https://docs.oracle.com/en/java/javase/25/docs/api/java.desktop/javax/imageio/package-summary.html>
- Odin's `core:image`: <https://pkg.odin-lang.org/core/image/>
- Dart's `image` 4.13.1: <https://pub.dev/packages/image>

Measured for this proposal: the sizes and times under Costs, and the loop in Ant under Motivation,
which turns 1920×1080 pixels gray in 1.0 s with `ant` at `5a4d45c3`.
