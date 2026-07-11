# Building for Windows XP

FlexiSoftMdReader is built to be compatible with Windows XP (subsystem 5.01).

## Requirements

- **Visual Studio** 2015 or later
- **XP Toolset (v141_xp)** – Must be installed
- **Windows SDK** – Usually included with Visual Studio

## Installing XP Toolset

If not already installed:

1. Open **Visual Studio Installer**
2. Click **Modify**
3. Go to **Individual components**
4. Search for "XP"
5. Install:
   - MSVC v141 - VS 2015 C++ build tools (v14.1)
   - Windows XP Support for C++
6. Click **Modify** to install

## Build Steps

1. Open `FlexiSoftMdReader.sln` in Visual Studio
2. Select **Release | Win32** configuration
3. Press **Ctrl+B** or **Build > Build Solution**
4. Wait for completion

Output: `FlexiSoftMdReader\Release\FlexiSoftMdReader.exe`

## Build Settings

| Setting | Value | Purpose |
|---------|-------|---------|
| Platform Toolset | v141_xp | Windows XP support |
| Character Set | Unicode | Proper text encoding |
| Runtime | MultiThreaded (/MT) | Static linking, no DLL deps |
| Subsystem | Windows (GUI) | Graphical application |
| Minimum Version | 5.01 | XP subsystem version |
| Preprocessor | WINVER=0x0501; _WIN32_WINNT=0x0501 | XP API subset |

## Verifying XP Compatibility

After building, verify with:

```batch
dumpbin /headers FlexiSoftMdReader.exe | findstr /i "subsystem machine"
```

**Expected output**:

```
  14C machine (x86)
  5.01 subsystem version
  2 subsystem (Windows GUI)
```

If subsystem is not `5.01`, the build is not XP-compatible.

## Testing on Windows XP

1. Copy executable to Windows XP machine or VM
2. Create a test Markdown file
3. Run: `FlexiSoftMdReader.exe "test.md"`
4. Verify window opens and displays content

## Troubleshooting

### Error: "XP Toolset not found"

Install v141_xp via Visual Studio Installer (see Requirements).

### Error: "Windows SDK not found"

Reinstall Visual Studio and select Windows SDK during installation.

### Build succeeds but dumpbin shows wrong subsystem

Ensure you selected **Release | Win32**, not Debug or x64.

Rebuild: **Build > Clean Solution**, then **Ctrl+B**.
