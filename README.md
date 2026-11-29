# Flow by GetMeAudio - FFmpeg source offer

Flow 0.1.2 and later includes a copy of **FFmpeg**, licensed under the GNU Lesser General Public
License version 3 or later (**LGPL-3.0-or-later**). FFmpeg is built without GPL or non-free
components (`--disable-gpl --disable-nonfree --enable-version3`). Flow starts FFmpeg as a separate
program; Flow's own code is not part of it. FFmpeg is a trademark of Fabrice Bellard.

This page identifies the exact source of the FFmpeg files shipped in Flow 0.1.2+, and the build
recipe. Questions or requests for a copy of any source: support@getmeaudio.com

## Replacing FFmpeg

You may build your own FFmpeg from the sources below. Flow uses the FFmpeg program found in its
installation folder (`resources/ffmpeg/`); you may replace that file with your own compatible
build.

## macOS (Apple Silicon and Intel)

Built from the **FFmpeg 9.0.2** release with the script `macos/build-ffmpeg-macos.sh` in this
repository.

- FFmpeg source: https://ffmpeg.org/releases/ffmpeg-9.0.2.tar.xz
- SHA-256: `8c3850283eb25fa026482078a04051e0be17347b09ef81a0849bec15a96e002e`
- GPG signature: `ffmpeg-9.0.2.tar.xz.asc`, verified against FFmpeg's release signing key
  (`FCF9 86EA 15E6 E293 A564 4F10 B432 2F04 D676 58D8`, published at
  https://ffmpeg.org/ffmpeg-devel.asc)
- `./configure` arguments (also in `macos/configure.txt`):

```
--disable-gpl --disable-nonfree --enable-version3 --enable-libass --enable-libmp3lame --enable-videotoolbox --enable-audiotoolbox --disable-ffplay --disable-ffprobe --disable-sdl2 --disable-doc --disable-debug --disable-xlib --disable-libxcb --disable-lzma --disable-bzlib --disable-iconv --arch=<arm64 or x86_64> --pkg-config-flags=--static --extra-cflags='-I<deps>/include -mmacosx-version-min=12.0' --extra-ldflags='-L<deps>/lib -mmacosx-version-min=12.0' --extra-libs=-lc++
```

Libraries linked statically into the macOS `ffmpeg` executable, each built by that script from the
exact source archive listed (download link and SHA-256 in `macos/ffmpeg-checksums.json`, under
`macDeps`):

| Library | Version | Licence | Project |
|---|---|---|---|
| FreeType | 2.13.3 | FTL | https://freetype.org |
| FriBidi | 1.0.16 | LGPL-2.1-or-later | https://github.com/fribidi/fribidi |
| HarfBuzz | 10.4.0 | MIT | https://github.com/harfbuzz/harfbuzz |
| libunibreak | 8.0 | Zlib | https://github.com/adah1972/libunibreak |
| libass | 0.17.3 | ISC | https://github.com/libass/libass |
| LAME | 3.100 | LGPL-2.0-or-later | https://lame.sourceforge.io |

`macos/ffmpeg-checksums.json` records the SHA-256 of the FFmpeg source archive and of every
library source above.

## Windows (x64)

Flow ships the unmodified BtbN "lgpl" FFmpeg build (FFmpeg-Builds), which is built without GPL or
non-free components.

- Release tag: `autobuild-2026-11-25-12-41`
- Archive: `ffmpeg-n9.0.2-963-g4d831360c9-win64-lgpl-9.0.zip` - a copy is attached to this
  repository's Releases (one release per FFmpeg version shipped, with every source archive listed
  here); originally published at
  https://github.com/BtbN/FFmpeg-Builds/releases/download/autobuild-2026-11-25-12-41/ffmpeg-n9.0.2-963-g4d831360c9-win64-lgpl-9.0.zip
- SHA-256: `cedd96689764e82bd1f77cf85aeaffc69c2a87ce4356bb7ed68b708c4548a415`
- FFmpeg source: git tag/commit `n9.0.2-963-g4d831360c9` of https://git.ffmpeg.org/ffmpeg.git
  (mirror: https://github.com/FFmpeg/FFmpeg)
- Build scripts and the sources of the libraries inside the build:
  https://github.com/BtbN/FFmpeg-Builds (repository state at the release tag above)

## Licence texts

`licenses/LGPL-3.0.txt` and `licenses/GPL-3.0.txt` (incorporated by the LGPL). Licence texts for
every library are also in `THIRD-PARTY-NOTICES.html`, installed with Flow.
