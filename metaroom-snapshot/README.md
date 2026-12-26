# Metaroom Snapshot

`metaroom-snapshot` is a Kotlin Multiplatform command-line application for taking a complete snapshot of a Creatures 3 or Docking Station metaroom and stitching the resulting S16 screenshot cells into one image.

It supports JVM and native builds for macOS, Linux, and Windows.

## Requirements

For normal use:

- Creatures 3 or Docking Station must be installed.
- The game must be running for the `snapshot` command. The tool injects CAOS into the running game to create the S16 cells.
- The game must be reachable through the configured CAOS injector.

For building from source:

- JDK 17 or later (the Gradle build uses the Java 17 toolchain).
- The Gradle wrapper included in this repository.
- A native toolchain for the target when building a Kotlin/Native executable.

## Quick start

The first command takes a snapshot from a running game and writes a PNG in the current directory:

```sh
./metaroom-snapshot metaroom.png
```

`snapshot` is the default subcommand, so this is equivalent to:

```sh
./metaroom-snapshot snapshot metaroom.png
```

The output path may be relative or absolute. Relative paths are resolved from the current working directory. If no output path is supplied, the program prompts for one.

The output format is selected by the filename extension:

- `.png` (default)
- `.jpg` or `.jpeg`
- `.bmp`

## Commands

### `snapshot`

Injects the snapshot CAOS into a running game, finds the generated S16 cells, and stitches them into one image. If the game directory and world are not supplied, the tool attempts to infer them from the running game.

```text
metaroom-snapshot snapshot [options] [output]
```

Example:

```sh
./metaroom-snapshot snapshot \
  --game-name "Docking Station" \
  --gamedir "/path/to/Docking Station" \
  --world MyWorld \
  --quality 90 \
  metaroom.jpg
```

### `stitch`

Stitches S16 cells that were already created by the snapshot CAOS into an image. This is useful when the CAOS snapshot has already been taken or when you need to repeat the stitching step without taking another snapshot.

```text
metaroom-snapshot stitch --key KEY [options] [output]
```

Example:

```sh
./metaroom-snapshot stitch \
  --gamedir "/path/to/Docking Station" \
  --world MyWorld \
  --key abc123 \
  stitched.png
```

The key is the snapshot name/prefix used for the generated files in the world's `Images` directory. The world name is case-sensitive.

## Options

Options shared by both commands:

| Option | Description |
| --- | --- |
| `-d`, `--gamedir PATH` | Path to the Creatures game directory. If omitted, the tool attempts to find it. |
| `-w`, `--world NAME` | World folder name under `My Worlds`. It is case-sensitive. If omitted, the running game is queried. |
| `-q`, `--quality 1..100` | JPEG quality. Applies to `.jpg` and `.jpeg` output. |
| `-c`, `--compression 0..9` | PNG compression level. Applies to `.png` output. |
| `-o`, `--open` | Open the output image after it is written. |
| `--open-dir` | Open the directory containing the output image. |
| `--no-prompt` | Do not wait for Enter before exiting. Useful for scripts and terminals. |
| `-h`, `--help` | Show command help. |

`snapshot`-only options:

| Option | Description |
| --- | --- |
| `-g`, `--game-name NAME` | Game name or launch name from `Machine.cfg`, used for CAOS injection. Defaults to `Docking Station`. |

`stitch`-only options:

| Option | Description |
| --- | --- |
| `-k`, `--key KEY` | Required snapshot key/prefix. |
| `--delete-after` | Delete the S16 cells used by the stitch operation from the world directory. This cannot be undone. |

Global options:

```sh
./metaroom-snapshot --version
```

## Building

### JVM fat JAR

Build a self-contained JVM JAR:

```sh
./gradlew jvmFatJar
```

The JAR is written to `build/libs/metaroom-snapshot-<version>-all.jar` and can be run with:

```sh
java -jar build/libs/metaroom-snapshot-<version>-all.jar --help
```

### Native executable

Build the release executable for the host/target platform with the corresponding Gradle task:

```sh
./gradlew macosArm64Binaries   # Apple Silicon
./gradlew macosX64Binaries     # Intel macOS
./gradlew linuxX64Binaries
./gradlew linuxArm64Binaries
./gradlew mingwX64Binaries     # Windows x64
```

Native output is placed under `build/bin/<target>/releaseExecutable/`. The executable is named `metaroom-snapshot` on macOS/Linux and `metaroom-snapshot.exe` on Windows.

Run the test suite with:

```sh
./gradlew allTests
```

## Game data used by stitching

For a world named `MyWorld`, the tool reads:

```text
<game-directory>/My Worlds/MyWorld/Journal/dimensions.txt
<game-directory>/My Worlds/MyWorld/Images/<key>-<x>x<y>.s16
```

The snapshot command creates the journal entry and S16 cells. The stitch command reads those files, reconstructs the metaroom bitmap, and writes the requested image.

## Troubleshooting

- If the game directory cannot be found, pass `--gamedir`/`-d` explicitly.
- If the world cannot be inferred, pass `--world`/`-w` with the exact folder name under `My Worlds`.
- If CAOS injection cannot connect, make sure the selected game is running and that `--game-name`/`-g` matches its configured launch name.
- If stitching reports that no matching images were found, check the `--key` value and the world's `Images` directory.
- Use `--no-prompt` when launching from automation or when running the Windows executable from a command prompt.

## License

See the repository's license and project metadata for distribution terms.
