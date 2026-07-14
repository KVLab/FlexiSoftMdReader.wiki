# Release Process

This page describes the clean manual release process.

The source repository should stay clean. Build output and release packages should be uploaded to GitHub Releases, not committed to the repository.

## 1. Check repository state

```bat
git switch master
git pull --ff-only
git status
```

Expected:

```text
nothing to commit, working tree clean
```

## 2. Check tag

For v1.0, the tag should point to the same commit as `master`.

```bat
git show --no-patch --oneline master
git show --no-patch --oneline v1.0
```

If the tag must be moved to the current commit:

```bat
git tag -d v1.0
git push origin --delete v1.0

git tag v1.0
git push origin v1.0
```

## 3. Build executable

Build:

```text
Release | Win32
```

Verify XP-compatible output:

```bat
dumpbin /headers FlexiSoftMdReader.exe | findstr /i "subsystem machine"
```

Expected:

```text
14C machine (x86)
5.01 subsystem version
2 subsystem (Windows GUI)
```

## 4. Prepare release ZIP

The release ZIP should contain:

```text
FlexiSoftMdReader_v1.0_win32_xp/
  FlexiSoftMdReader.exe
  README.md
  examples/
    assets/
      sample_image.png
      warning_icon.png
    fonts/
      NotoSans-Regular.ttf
    markdown_basic.md
    markdown_images.md
    markdown_tables.md
```

## 5. Calculate SHA256

```bat
certutil -hashfile FlexiSoftMdReader.exe SHA256
certutil -hashfile FlexiSoftMdReader_v1.0_win32_xp.zip SHA256
```

Create:

```text
SHA256SUMS.txt
```

with:

```text
<hash>  FlexiSoftMdReader.exe
<hash>  FlexiSoftMdReader_v1.0_win32_xp.zip
```

## 6. Create GitHub release

Create a release from tag:

```text
v1.0
```

Release title:

```text
FlexiSoftMdReader v1.0
```

Upload only:

```text
FlexiSoftMdReader.exe
FlexiSoftMdReader_v1.0_win32_xp.zip
SHA256SUMS.txt
```

The release description should be pasted into the GitHub release text field.

Do not upload release notes as a separate `.md` asset unless intentionally needed.

## 7. Do not commit generated files

Do not commit:

```text
dist/
release/
Release/
Debug/
*.exe
*.zip
*.pdb
*.ilk
*.obj
*.tlog
```
