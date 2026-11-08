# Installing

Every [release](https://github.com/YadeWira/PPA/releases/latest) carries
the `ppa` command for six platforms, each built and tested by CI on that
platform:

| platform | archive | notes |
|---|---|---|
| Linux x86-64 | `ppa-VERSION-linux-x86_64.tar.gz` | glibc 2.34 or later (Debian 12, Ubuntu 22.04, RHEL 9 and newer) |
| Linux x86 (32-bit) | `ppa-VERSION-linux-x86.tar.gz` | glibc 2.34 or later |
| Linux arm64 | `ppa-VERSION-linux-arm64.tar.gz` | glibc 2.34 or later |
| macOS arm64 (Apple silicon) | `ppa-VERSION-macos-arm64.tar.gz` | not signed, see below |
| Windows x64 | `ppa-VERSION-windows-x64.zip` | 0.1.1 checked on Windows 7 SP1 and Windows 10 |
| Windows x86 (32-bit) | `ppa-VERSION-windows-x86.zip` | 0.1.1 checked on Windows XP SP3, 7 SP1 and 10 |

Each archive holds `ppa` (`ppa.exe` on Windows), the README, the license,
the command's manual (`CLI.md`), and PJA's license and notices
(`LICENSE-PJA`, `NOTICE-PJA`: a JNG's JPEG goes through PJA's codec).
Unpack it and put `ppa` somewhere on your `PATH`; there is nothing else to
install. `ppa selftest` then checks the binary on this processor: eleven
small samples inside it, compressed and extracted on both code paths
(C and Pascal), with one thread and with two.

Since 0.1.1 the same release has, for each platform, libppa with the 7-Zip
codec (`ppa-VERSION-lib-*`: `ppa.dll`, `ppa.so` or `ppa.dylib`, `ppa.h`,
`LIBRARY.md`), see [[Library and 7-Zip|Library-and-7-Zip]]. There is no
zpaq-std plugin yet ([[The zpaq-std plugin|The-zpaq-std-plugin]]).

## Checking the download

`SHA256SUMS`, in the same release, has the checksum of every file:

```sh
sha256sum -c --ignore-missing SHA256SUMS      # Linux
shasum -a 256 -c --ignore-missing SHA256SUMS  # macOS
```

On Windows, `Get-FileHash ppa-VERSION-windows-x64.zip` in PowerShell (or
`certutil -hashfile FILE SHA256` in `cmd`) and compare by eye.

## macOS

The binaries are not signed, so Gatekeeper stops the first run. After
unpacking:

```sh
xattr -d com.apple.quarantine ppa
```

(the same for `ppa.dylib` from the library archive).

## Other platforms

To build from source, see [[Building]]. The streams are the same bytes on every platform: a `.ppa`
made on one opens on any other.
