TrailerClipper needs three things: the library or the tool from nuget.org, a .NET runtime that can run it, and `ffmpeg` with `ffprobe` on the same machine.

## What runs where

| Runtime | How it was checked |
|---|---|
| .NET 10 (the package's net10.0 build) | every C# example and command on this wiki, on Windows 11 and on Ubuntu 26.04 in WSL (in .NET's invariant globalization mode, as that system had no ICU library) |
| .NET 8 (the netstandard2.0 build) | every C# example, on Windows |
| .NET Framework 4.8 (the netstandard2.0 build) | every C# example, on Windows |
| `tclipper` (needs the .NET 10 runtime or later) | on Windows and on Linux |
| macOS | not tested |
| .NET Framework 4.6.2 to 4.7.2, .NET Core 2.x and 3.x, Mono, Unity | not tested (netstandard2.0 says they can load it) |

On .NET 8 and .NET Framework 4.8 every example printed the same as on .NET 10, except that argument exceptions word their parameter differently: see [Errors and edge cases](Errors-and-Edge-Cases#argument-errors).

## Install the library

```sh
dotnet add package TrailerClipper
```

The package depends on [FFMpegCore](https://www.nuget.org/packages/FFMpegCore) 5.5.0, which starts the ffmpeg processes; the netstandard2.0 build also depends on System.Text.Json 10.0.12. Neither brings ffmpeg itself.

## Get ffmpeg

TrailerClipper runs `ffmpeg` and `ffprobe`; it never downloads them. Install them with your system's package manager (`winget install --id Gyan.FFmpeg -e` on Windows, `brew install ffmpeg` on macOS, `sudo apt install ffmpeg` or `sudo dnf install ffmpeg` on Linux), or let the tool do it with `tclipper --install-ffmpeg` ([Commands](Commands#--install-ffmpeg)). To see which folder TrailerClipper will use:

```csharp
Console.WriteLine(FFmpegLocator.Find() ?? "ffmpeg not found");
```

On the Windows machine these pages were made on, ffmpeg came from winget (`<home>` is the user's profile folder):

```text
<home>\AppData\Local\Microsoft\WinGet\Packages\Gyan.FFmpeg_Microsoft.Winget.Source_8wekyb3d8bbwe\ffmpeg-9.0.1-full_build\bin
```

The search order and the ways to override it are on [Configuration](Configuration#where-ffmpeg-is-looked-for).

## The first call

```csharp
var clipper = new TrailerClipper();
clipper.RemoveTrailers("Episodes", 2000m);
```

On .NET 10 it prints:

```text
Starting on file: Episodes\ep1.mp4
Finished on trimming file, output: <cwd>\Episodes\clipped\ep1.mp4
Starting on file: Episodes\ep2.mp3
Finished on trimming file, output: <cwd>\Episodes\clipped\ep2.mp3
Starting on file: Episodes\ep3.wav
Finished on trimming file, output: <cwd>\Episodes\clipped\ep3.wav
Starting on file: Episodes\ep4.m4b
Finished on trimming file, output: <cwd>\Episodes\clipped\ep4.m4b
```

and leaves:

```text
Episodes/clipped/ep1.mp4: 8.000 s; video h264, audio aac
Episodes/clipped/ep2.mp3: 8.000 s; audio mp3
Episodes/clipped/ep3.wav: 8.000 s; audio pcm_s16le
Episodes/clipped/ep4.m4b: 8.011 s; audio aac
Episodes/ep1.mp4: 10.000 s; video h264, audio aac
Episodes/ep2.mp3: 10.000 s; audio mp3
Episodes/ep3.wav: 10.000 s; audio pcm_s16le
Episodes/ep4.m4b: 10.000 s; audio aac
Episodes/extra.mkv: 10.003 s; video h264, audio vorbis
Episodes/notes.txt: 10 bytes, not media
```

The .NET 8 and .NET Framework 4.8 runs printed the same lines and left the same files. `<cwd>` stands for the full path of the current folder: the library prints the full output path even when you pass a relative input path. On Linux the separators are `/`.

The namespace is `TrailerClipperLib` (the package name is TrailerClipper), so a file needs `using TrailerClipperLib;`.

## From F#

```fsharp
#r "nuget: TrailerClipper, 2.0.0"
open TrailerClipperLib

let clipper = TrailerClipper()
clipper.RemoveTrailers("Episodes", 2000m)
```

`dotnet fsi --quiet` on that script printed the same eight lines and left the same files as the C# call.

## Install the tool

`tclipper` is a .NET tool, so it needs the .NET SDK to install and the .NET 10 runtime (or later: the tool rolls forward to newer majors) to run. Most people install it for the user:

```sh
dotnet tool install -g TrailerClipper.Tool
```

That form was not run for these pages. They used a tool path, which installs the same package into a folder you name; you then run `tclipper` from that folder:

```console
$ dotnet tool install TrailerClipper.Tool --version 2.0.0 --tool-path tools
You can invoke the tool using the following command: tclipper
Tool 'trailerclipper.tool' (version '2.0.0') was successfully installed.
$ echo $?
0
$ dotnet tool list --tool-path tools
Package Id               Version      Commands
----------------------------------------------
trailerclipper.tool      2.0.0        tclipper
$ echo $?
0
```

The package holds only the tool, under `tools/`; it carries its own copy of the library and FFMpegCore:

```text
tools/net10.0/any/DotnetToolSettings.xml
tools/net10.0/any/FFMpegCore.dll
tools/net10.0/any/Instances.dll
tools/net10.0/any/TrailerClipperLib.dll
tools/net10.0/any/TrailerClipperLib.pdb
tools/net10.0/any/TrailerClipperLib.xml
tools/net10.0/any/tclipper.deps.json
tools/net10.0/any/tclipper.dll
tools/net10.0/any/tclipper.pdb
tools/net10.0/any/tclipper.runtimeconfig.json
```

`tclipper` has no `--version` option ([Commands](Commands#arguments-it-cannot-use)); `dotnet tool list` shows the installed version.

## Uninstall the tool

```console
$ dotnet tool uninstall TrailerClipper.Tool --tool-path tools-u
Tool 'trailerclipper.tool' (version '2.0.0') was successfully uninstalled.
$ echo $?
0
```

For a global install the command is `dotnet tool uninstall -g TrailerClipper.Tool` (not run here). Uninstalling the tool leaves ffmpeg installed: `--install-ffmpeg` installs it through your package manager, and the package manager removes it.

Next: [Commands](Commands) for the tool, [How files are clipped](How-Files-Are-Clipped) for what a call does.
