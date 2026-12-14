Avro Keyboard for macOS
=======================

Phonetic Bangla input method: type `ami` → `আমি`.

Compatibility
-------------

- macOS 13 Ventura or later
- Every Apple Silicon Mac (M1, M2, M3, M4 and later) and Intel Macs: the release is a
  universal binary that runs natively on both, so Rosetta is not needed

Installation
------------

1. Download `Avro-Keyboard.tar.gz` from the [Releases section](https://github.com/MokammelTanvir/iAvro/releases)
2. Double-click it to extract `Avro Keyboard.app`
3. In Finder press `⌘⇧G`, paste `~/Library/Input Methods/` and press Return
4. Move `Avro Keyboard.app` into that folder
5. The app is not notarized by Apple, so macOS blocks downloaded copies. Run this once in Terminal:

   ```bash
   xattr -dr com.apple.quarantine ~/Library/Input\ Methods/Avro\ Keyboard.app
   ```

6. Log out and back in (or restart)
7. Open **System Settings → Keyboard → Input Sources → Edit… → +**, choose **Bangla → Avro Keyboard**, then **Add**
8. Switch to Avro from the input menu in the menu bar

Building from source
--------------------

Only the Command Line Tools are needed (`xcode-select --install`); Xcode itself is optional.

```bash
./scripts/build.sh            # universal app in build/
./scripts/build.sh --install  # build and install into ~/Library/Input Methods
ARCHS=arm64 ./scripts/build.sh  # Apple Silicon only, faster
```

Pushing a tag such as `v1.6.0` to GitHub builds the universal app with GitHub Actions and
publishes it as a release (`.github/workflows/release.yml`).
