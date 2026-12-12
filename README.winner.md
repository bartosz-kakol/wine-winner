# winner-11.23

This branch is Wine 11.23 (tag `wine-11.23`) plus two downstream patches for
Winner, a macOS front end that runs Wine directly. Nothing else in the tree is changed.

## The patches

### Steam's browser

`kernelbase: Run Steam's browser with an in-process GPU thread.`
(`dlls/kernelbase/process.c`, in `CreateProcessInternalW`)

On macOS the Windows Steam client's own windows (sign-in, install dialog,
library) are solid black on Wine 11. Steam's browser, `steamwebhelper.exe`
(Chromium Embedded Framework), presents from a separate GPU process into a
window that the browser process owns. Wine can only draw into a window of
another process with winex11 (`X11DRV_GetDC`); with winemac the pixels are
dropped.

When a process named `steamwebhelper.exe` is created (other than its crashpad
handler), the patch appends

    --no-sandbox --in-process-gpu --disable-gpu --disable-stack-profiler

to its command line. The first three make Chromium run its GPU and display
compositor code inside the browser process, without GPU acceleration. The
last one turns off Chromium's stack sampling profiler, which otherwise crashes
or deadlocks the browser under Wine.

Gcenx's Wine 10.0 build carried a comparable `kernelbase` workaround; his 11.x
builds do not. This is a hack for one application and is not meant for
upstream.

### Switching to 64-bit code under Rosetta 2

`wow64cpu: Avoid ljmp for the 32/64-bit switch under Rosetta 2.`
(`dlls/wow64cpu/cpu.c`)

A 32-bit program enters Wine's 64-bit side for every system call through a
thunk that does `ljmp` to the 64-bit code selector, and returns with `ljmp`.
Under Rosetta 2 that jump can leave the CPU in 32-bit mode: the 64-bit entry
`syscall_32to64` then runs as 32-bit code and faults. Blur (2010, 32-bit,
Direct3D 9) crashes this way early at start on Gcenx's 11.23, every time, with
"page fault on read access to 00002EC5" at `wow64cpu.dll+0x1135`. Hundreds of
earlier switches in the same thread work, and the thunk and the selector are
intact when it fails.

The patch is CodeWeavers' "CW HACK 20760" from the CrossOver 26.3.0 source
(`crossover-sources-26.3.0.tar.gz`, `sources/wine/dlls/wow64cpu/cpu.c`),
taken unchanged. CodeWeavers describe it as working around a SIGUSR1 race
condition in Rosetta 2. When the processor brand string contains
`VirtualApple` (Rosetta 2), the thunk enters 64-bit mode with a far call
followed by a 64-bit jump, and the way back uses `lretq` instead of `ljmp`.
Elsewhere nothing changes. With it, Blur starts and plays its intro videos on
Gcenx's 11.23; CrossOver's own Wine 11.0 and Wine 10.0 also start it.

## Releases

A release is **not** a from-source build of this branch. It is Gcenx's
`wine-devel-11.23-macos-x64.tar.xz`
(<https://github.com/Gcenx/macOS_Wine_builds>, SHA-256
`65b8b5c9a3efce2c9048e3f1210d2e16800266fd641b4ed608a74332fad23a40`) with
exactly three files replaced by ones built from this branch:

    Contents/Resources/wine/lib/wine/x86_64-windows/kernelbase.dll
    Contents/Resources/wine/lib/wine/i386-windows/kernelbase.dll
    Contents/Resources/wine/lib/wine/x86_64-windows/wow64cpu.dll

plus a `Contents/Resources/wine/README.winner.txt`, and the bundle renamed
from `Wine Devel.app` to `Wine Devel Winner.app`. The archive is
`wine-devel-winner-11.23-macos-x64.tar.xz`.

The first release (tag `11.23-winner`) predates the `wow64cpu` patch and
replaces only the two `kernelbase.dll` files.

Nothing is re-signed. Gcenx's bundle carries no bundle-level code signature
(there is no `Contents/_CodeSignature`), so no signature covers the
replaced PE files. The signatures that individual Mach-O files carry (ad hoc,
for example on `bin/wine`) stay valid because those files are unchanged.
Winner runs `Contents/Resources/wine/bin/wine` directly and never launches the
bundle.

## Building the files

On an Apple Silicon Mac with Rosetta 2 and Homebrew's `mingw-w64` and `bison`,
in an empty build directory on APFS (not exFAT):

    PATH="/opt/homebrew/opt/bison/bin:$PATH" <this tree>/configure \
        --build=x86_64-apple-darwin --host=x86_64-apple-darwin CC="clang -arch x86_64" \
        --enable-archs=i386,x86_64 --disable-tests --without-freetype --without-x
    PATH="/opt/homebrew/opt/bison/bin:$PATH" make -j10 \
        dlls/kernelbase/x86_64-windows/kernelbase.dll dlls/kernelbase/i386-windows/kernelbase.dll \
        dlls/wow64cpu/x86_64-windows/wow64cpu.dll

Only those three targets are built; a full Wine build is not needed and would
not have feature parity with Gcenx's build (FFmpeg, GStreamer, his downstream
patches).

## Packaging

1. Unpack Gcenx's archive (check the SHA-256 above) into an empty folder.
2. Rename `Wine Devel.app` to `Wine Devel Winner.app`.
3. Replace the two `kernelbase.dll` files and the 64-bit `wow64cpu.dll` with
   the built ones and add `Contents/Resources/wine/README.winner.txt`.
4. `COPYFILE_DISABLE=1 tar -cJf wine-devel-winner-11.23-macos-x64.tar.xz "Wine Devel Winner.app"`

Winner detects the Steam fix by the UTF-16LE string `--disable-stack-profiler`
in `kernelbase.dll`. The `wow64cpu` patch can be recognised by the ASCII string
`VirtualApple` in `wow64cpu.dll`.
