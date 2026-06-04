## 1.0.0

- Initial release.
- Provide `LameMp3Encoder` class
- Bundle with `libmp3lame` library

## 1.0.1
- Update `dart_lame` to 1.0.3 to fix unable to encode PCM-16 data

## 1.0.2
- Fix Windows build issue.

## 1.0.3
- Fix #5: add Android plugin namespace if required
- Changed Android package id to `io.github.bestowl.flutter_lame`
- example: apply Android plugin declaratively
- example: update dependencies
- Update SDK constraint to `>=2.18.0 <4.0.0`

## 1.0.4
- Add Android 16 KB page-size support: align the `libmp3lame.so` ELF segments
  to 16 KB at link time (`-Wl,-z,max-page-size=16384`) so the native library
  loads on Android 15+ devices/emulators that use a 16 KB memory page size.
  The library name is unchanged, so `dart_lame`'s FFI loader still resolves it.