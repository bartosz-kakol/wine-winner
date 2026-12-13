# winner-11.23

This branch is Wine 11.23 (tag `wine-11.23`) plus three downstream patches for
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

### Tick count from the server's start

`server: Count ticks from the server's start.`
(`server/fd.c`, `server/request.c`, `server/request.h`)

Wine's server publishes the host's uptime as the Windows tick count
(`GetTickCount`, the interrupt time, and the times of messages and input). On
macOS that is `mach_continuous_time`, which also counts while the Mac sleeps,
and a Mac is often not restarted for weeks. After 24.8 days the tick count is
above 0x7fffffff, and a program that treats a tick count or a difference of
two as a signed number gets a negative one. Windows has the same limit; there
a restart starts the count again.

Blur computes its first user interface frame time as
`(int)(GetTickCount() - 0)`. On a Mac that had been up for 29 days this was
about -1,776,055 seconds; the screen after the logo videos takes that as its
start timer and never begins, so the game shows a black screen with music
while it keeps rendering empty frames. `GetMessageTime` was negative as well.

With the patch the server remembers its monotonic counter at start and
subtracts it from the tick count and the interrupt time in the shared data
and from `get_tick_count()` (message and input times). Ticks then count from
the start of the Wine server, which is also what Wine reports as the boot
time. `monotonic_counter()` itself is unchanged: clients turn relative
timeouts into absolute ones with `NtQueryPerformanceCounter`, and the server
compares them with it. With a server built this way in Gcenx's 11.23, Blur
reached its start screen in three runs, and a test program saw sleeps, waits
and message times agree with each other. This is a downstream choice and is
not meant for upstream.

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

The tick count patch is in `Contents/Resources/wine/bin/wineserver`, which no
release replaces yet, and the steps below do not build it. A `wineserver`
built with the configure line below was only used for testing. It differs from
Gcenx's in three ways that a release has to settle first: its minimum macOS
is the build machine's (27.2) and not 10.15, it is not signed at all where
Gcenx's is signed ad hoc, and it is not linked with `libinotify`
(`@rpath/libinotify.0.dylib`), which Gcenx's server uses.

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
`VirtualApple` in `wow64cpu.dll`. The tick count patch leaves no string in
`wineserver` to look for.
