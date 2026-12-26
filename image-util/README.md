# image-util

A small Kotlin/Native command-line tool, built with [Clikt](https://ajalt.github.io/clikt/), for scaling and rotating images with
[lite-image](../lite-image). It reads PNG, JPEG or BMP files and writes PNG or JPEG.

```
image-util INPUT... -o OUTPUT [scale options] [rotate options] [output options]
```

Scaling is applied first, then each rotation. When there are several rotation angles, one file is written per angle.

## Examples

```sh
# Double the size with nearest neighbor (pixel art), save as JPEG at quality 85
image-util in.png -o out.jpg --scale 2 --scale-mode nearest --quality 85

# Scale to 29.6%
image-util in.png -o small.png --scale 0.296

# Bicubic reduction with no semi-transparent edge pixels
image-util sprite.png -o small.png --scale 0.5 --scale-mode bicubic --scale-binary-alpha

# Scale to 200px wide, keeping the aspect ratio
image-util in.png -o thumb.png --width 200

# Every 45°, named by angle: out_0.png, out_45.png ... out_315.png
image-util in.png -o out -r 0..315:45 --algorithm bicubic --bicubic-kernel mitchell --naming degrees

# Three angles, numbered: out_1.png, out_2.png, out_3.png
image-util in.png -o out.png -r 10,20,30

# Pixel art: RotSprite with hard alpha edges and no new colours
image-util sprite.png -o turned.png -r 33 --rotsprite-upscale 4 --alpha binary --palette
```

## Batch conversion

Pass a directory, a quoted glob, or several files to write all results into one directory.
The output directory is created if needed.

```sh
image-util photos -o thumbnails --width 200 --format jpeg --quality 85
image-util 'sprites/*/walk-?.png' -o rotated -r 0,90 --naming degrees
image-util --batch photos/*.jpg -o converted
```

A directory selects its immediate files with a `.png`, `.jpg`, `.jpeg` or `.bmp` extension, ignoring case.
Quoted globs support `*`, `?` and bracket patterns like `[0-9]` within each path component.
Wildcards skip leading dots and `**` does not recurse. Use `--batch` for an unquoted shell glob
so that even a single expanded filename uses directory output.

Each file keeps its base name. For example, `trip.v2.bmp` becomes `trip.v2.png` by default
or `trip.v2.jpg` with `--format jpeg`. Rotation suffixes restart for each input.

The command checks all destination names before writing. If two results would share a name
(even with different capitalization), rename one input or run separate batches into different
directories. `--force` permits replacing existing outputs, but cannot resolve duplicate names
or overwrite a batch input. An empty selection is an error. Conversion stops on the first
read, processing or write error and leaves completed files in place.

## Scaling

At most one of `--scale`, `--size` or `--width`/`--height` may be given.

| Option | Meaning |
|--------|---------|
| `--scale FACTOR` | `2`, `0.296`, or `2x1.5` for separate X and Y factors. The result is rounded down to whole pixels |
| `--size WxH` | Exact size, e.g. `200x100` |
| `--width N`, `--height N` | Target size. With only one of them, the aspect ratio is kept |
| `--scale-mode MODE` | `nearest`, `bilinear`, `bicubic` or `smooth` (default: bicubic when enlarging, bilinear when reducing) |
| `--scale-binary-alpha[=CUTOFF]` | Output only opaque or transparent pixels, keeping edge colours. Pixels with alpha ≥ CUTOFF (default 128) become opaque. Works with any `--scale-mode`; bilinear if none is given. Use the `=` form to give a cutoff |

## Rotation

Angles are degrees clockwise and may be decimal or negative.

| Option | Meaning |
|--------|---------|
| `-r, --rotate ANGLES` | Repeatable. Comma-separated angles and/or ranges `START..END:STEP` (END is included when a step lands on it). Duplicates are dropped |
| `--algorithm NAME` | `nearest`, `shear`, `rotsprite` (default), `bilinear`, `bicubic`, `lanczos`, `supersample`, `smooth-shear` |
| `--rotsprite-upscale 2\|4\|8` | RotSprite only. Memory grows with the square of this value. Default 8 |
| `--bicubic-kernel K` | Bicubic only: `catmull-rom` (default), `mitchell`, `b-spline` |
| `--lanczos-lobes 2..4` | Lanczos only. Default 3 |
| `--supersample-samples 1..16` | Supersample only. Default 4 |
| `--no-clamp` | Bicubic/Lanczos: do not clamp colours to their source neighbourhood |
| `--alpha preserve\|binary` | Keep semi-transparent edges (default), or output only opaque or transparent pixels |
| `--alpha-cutoff 1..255` | Cutoff for binary alpha (implies `--alpha binary`). Default 128 |
| `--palette` | Snap colours to the nearest source colour |
| `--canvas expand\|keep` | Grow the canvas to fit (default), or keep the source size and clip |
| `--no-exact-right-angles` | Use the algorithm for multiples of 90° instead of a lossless copy |

A setting for one algorithm is rejected when a different algorithm is chosen.

### File names for several angles

| Option | Meaning |
|--------|---------|
| `--naming sequential\|degrees` | `out_1.png, out_2.png, …` (default, zero-padded to the largest number) or `out_0.png, out_22.5.png, out_-30.png` |
| `--start-index N` | First number for sequential naming. Default 1 |
| `--separator TEXT` | Text between the name and the suffix. Default `_` |
| `--always-suffix` | Add the suffix even when there is only one angle |

For a single input file, no suffix is added unless there are multiple angles or `--always-suffix` is used with a rotation.

## Output

| Option | Meaning |
|--------|---------|
| `--format png\|jpeg` | Default: from the output extension (`.png`, `.jpg`, `.jpeg`); PNG with `.png` appended if there is no extension |
| `--compression 1..9` | PNG compression level |
| `--quality 1..100` | JPEG quality |
| `--background RRGGBB` | JPEG only: colour that transparent pixels are blended onto. Default `FFFFFF` |
| `-f, --force` | Overwrite existing files. Without it nothing is written if any output exists |
| `-q, --quiet` | Do not print the files written |

## Building

Requires Java 17. lite-image `0.2.0` (core, decoder, encoder, rotate) must be in Maven Local:

```sh
(cd ../lite-image && ./gradlew :lite-image-core:publishToMavenLocal :lite-image-decoder:publishToMavenLocal \
    :lite-image-encoder:publishToMavenLocal :lite-image-rotate:publishToMavenLocal)
```

Then:

```sh
./gradlew linuxX64Test                     # tests
./gradlew linkReleaseExecutableLinuxX64    # build/bin/linuxX64/releaseExecutable/image-util.kexe
./gradlew linkReleaseExecutableMacosX64    # on macOS: build/bin/macosX64/releaseExecutable/image-util.kexe
```

The macOS executable can only be linked on macOS. Kotlin/Native compiler caches are disabled for debug and test binaries
because of a duplicate symbol between Clikt 5.1.0's `clikt` and `clikt-mordant` libraries.
Clikt stays on 5.1.0 because 5.2 requires Kotlin 2.4.
