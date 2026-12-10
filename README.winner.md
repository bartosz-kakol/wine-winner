# winner-11.23

This branch is Wine 11.23 (tag `wine-11.23`) plus one downstream patch for
Winner, a macOS front end that runs Wine directly. Nothing else in the tree is changed.

## The patch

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

## Releases

A release is **not** a from-source build of this branch. It is Gcenx's
`wine-devel-11.23-macos-x64.tar.xz`
(<https://github.com/Gcenx/macOS_Wine_builds>, SHA-256
`65b8b5c9a3efce2c9048e3f1210d2e16800266fd641b4ed608a74332fad23a40`) with
exactly two files replaced by ones built from this branch:

    Contents/Resources/wine/lib/wine/x86_64-windows/kernelbase.dll
    Contents/Resources/wine/lib/wine/i386-windows/kernelbase.dll

plus a `Contents/Resources/wine/README.winner.txt`, and the bundle renamed
from `Wine Devel.app` to `Wine Devel Winner.app`. The archive is
`wine-devel-winner-11.23-macos-x64.tar.xz`.

Nothing is re-signed. Gcenx's bundle carries no bundle-level code signature
(there is no `Contents/_CodeSignature`), so no signature covers the two
replaced PE files. The signatures that individual Mach-O files carry (ad hoc,
for example on `bin/wine`) stay valid because those files are unchanged.
Winner runs `Contents/Resources/wine/bin/wine` directly and never launches the
bundle.

## Building the two files

On an Apple Silicon Mac with Rosetta 2 and Homebrew's `mingw-w64` and `bison`,
in an empty build directory on APFS (not exFAT):

    PATH="/opt/homebrew/opt/bison/bin:$PATH" <this tree>/configure \
        --build=x86_64-apple-darwin --host=x86_64-apple-darwin CC="clang -arch x86_64" \
        --enable-archs=i386,x86_64 --disable-tests --without-freetype --without-x
    PATH="/opt/homebrew/opt/bison/bin:$PATH" make -j10 \
        dlls/kernelbase/x86_64-windows/kernelbase.dll dlls/kernelbase/i386-windows/kernelbase.dll

Only those two targets are built; a full Wine build is not needed and would
not have feature parity with Gcenx's build (FFmpeg, GStreamer, his downstream
patches).

## Packaging

1. Unpack Gcenx's archive (check the SHA-256 above) into an empty folder.
2. Rename `Wine Devel.app` to `Wine Devel Winner.app`.
3. Replace the two `kernelbase.dll` files with the built ones and add
   `Contents/Resources/wine/README.winner.txt`.
4. `COPYFILE_DISABLE=1 tar -cJf wine-devel-winner-11.23-macos-x64.tar.xz "Wine Devel Winner.app"`

Winner detects the fix by the UTF-16LE string `--disable-stack-profiler` in
`kernelbase.dll`.
