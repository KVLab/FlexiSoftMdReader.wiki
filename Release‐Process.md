How to create and publish releases of FlexiSoftMdReader.

## Pre-Release Checklist

- [ ] All code changes committed
- [ ] No uncommitted changes
- [ ] Code review completed
- [ ] Documentation updated

## Build Release

1. Open `FlexiSoftMdReader.sln`
2. Select **Release | Win32**
3. **Build** (Ctrl+B)
4. Verify build succeeds

## Verify XP Compatibility

```batch
dumpbin /headers FlexiSoftMdReader\Release\FlexiSoftMdReader.exe | findstr /i "subsystem machine"
```

**Must show**:
```
  14C machine (x86)
  5.01 subsystem version
```

If not, do not release.

## Test on Windows XP (Recommended)

1. Copy executable to Windows XP machine or VM
2. Test opening a Markdown file
3. Test font argument (system font)
4. Test font file (if available)
5. Verify everything works

## Copy Executable

```batch
copy FlexiSoftMdReader\Release\FlexiSoftMdReader.exe dist\
copy FlexiSoftMdReader\Release\FlexiSoftMdReader.exe release\v0.1.0\
```

## Create Distribution ZIP

Package `release/v0.1.0/FlexiSoftMdReader_v0.1.0_win32_xp.zip` with:

- `FlexiSoftMdReader.exe`
- `README.md`
- `examples/README.md`
- `examples/usage_*.md` (3 files)
- `examples/markdown_*.md` (3 files)
- `examples/assets/*.png`
- `release/v0.1.0/RELEASE_NOTES.md`

## Calculate Checksums

```batch
certutil -hashfile FlexiSoftMdReader.exe SHA256
certutil -hashfile FlexiSoftMdReader_v0.1.0_win32_xp.zip SHA256
```

Save to `release/v0.1.0/SHA256SUMS.txt`

## Git Commit

```batch
git add -A
git commit -m "Release v0.1.0: [description]"
git push origin master
```

## GitHub Release (Manual)

1. Go to https://github.com/KVLab/FlexiSoftMdReader/releases
2. Click **Create a new release**
3. **Tag**: `v0.1.0`
4. **Title**: `FlexiSoftMdReader v0.1.0`
5. **Description**: Copy from `RELEASE_NOTES.md`
6. **Upload files**:
   - `FlexiSoftMdReader.exe`
   - `FlexiSoftMdReader_v0.1.0_win32_xp.zip`
   - `SHA256SUMS.txt`
   - `RELEASE_NOTES.md`
7. Click **Publish release**

## Post-Release

- [ ] Verify GitHub Release published
- [ ] Download and test release package
- [ ] Verify checksums match
- [ ] Update documentation if needed
- [ ] Close any release-related issues

## Version Numbers

- `v0.1.0` – Initial release
- `v0.2.0` – New features
- `v0.1.1` – Bug fixes
- `v1.0.0` – Stable release

Use semantic versioning.