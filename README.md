# Krypton for macOS

Build settings and workflows for the macOS version of Krypton, a free, private
browser. The browser's source is in [Krypton](https://github.com/perpetus/Krypton);
this repository holds only what belongs to macOS.

**Status: in development.** There is no release yet, and expect problems:

- **No Krypton interface yet.** Browser windows show Chromium's standard tabs and
  toolbar. The interface with the sidebar and Spaces is a Windows module so far.
- **No on-device translation, voice typing or assistant.** Their engines are
  Windows modules too.
- **No installer and no updates.** Builds here are test packages.

## Build on GitHub

Run the **Build Krypton for macOS** workflow from the Actions tab. A complete
build takes far longer than one hosted job may run, so it works in stages:

1. Each stage prepares the source, restores the newest saved progress and
   compiles for about five hours. Krypton's own and patched files come first, so
   a mistake there shows early.
2. It then saves its progress, **also when the compile failed**.
3. If much is left after the generated files, several machines compile a part
   each at the same time, and the next stage merges their work.
4. The next stage continues. When the browser is finished, the run has a test
   package to download.

To continue a failed or stopped build, fix the problem and start the workflow
again. Files that didn't change since the saved progress aren't compiled again.
Progress is kept for 30 days.

| Option | Meaning |
| --- | --- |
| `processor` | x64, arm64 or both |
| `scope` | `own-code` stops after Krypton's own and patched files |
| `browser-ref` | the Krypton revision to build |
| `fresh` | ignore the progress of earlier runs |

## Start a test package

Unpack the `.zip` file and move `Krypton.app` to your Applications folder. It needs
macOS 13 or later.

Test packages aren't signed with a developer certificate, so macOS stops the first
start. Open **System Settings > Privacy & Security** and choose **Open Anyway**. Do
this only for packages from this repository.

## Build on your own computer

You need about 60 GB of free space and several hours.
Use a Mac with Apple silicon and Xcode 26.5; add `--cpu x64` to build for Intel
Macs. You also need Python 3.10 or later, and GNU patch and zstd from Homebrew
(`brew install gpatch zstd`).

```bash
git clone --recurse-submodules https://github.com/perpetus/Krypton
git clone https://github.com/perpetus/krypton-macos
cd Krypton
python3 -m pip install requests Pillow
export PATCH_BIN=gpatch
python3 build_unix.py --platform-dir ../krypton-macos
```

The result is in `Krypton/build/src/out/Default`.

## What is here

| File | Purpose |
| --- | --- |
| `flags.macos.gn` | build settings for macOS; the shared ones are in Krypton |
| `downloads.ini` | the macOS compilers and tools, with their checksums |
| `.github/workflows/` | the staged build |

Patches that only macOS needs would go into `patches/`, listed in
`patches/series`. There are none yet.

## Report a problem

Please [open an issue](https://github.com/perpetus/krypton-macos/issues) and say
which macOS version and processor you use.

## License

Krypton is free software under the [GPL-3.0](LICENSE). See
[Credits and attribution](CREDITS.md).
