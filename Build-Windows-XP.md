# Build Windows XP

This project is a small Win32 application. For XP-compatible output, build it as a 32-bit Windows GUI executable with an XP-compatible toolset.

## Recommended configuration

```text
Configuration: Release
Platform: Win32
Subsystem: Windows GUI
Minimum subsystem version: 5.01
Runtime library: static runtime (/MT)
```

## Visual Studio

Open:

```text
FlexiSoftMdReader.sln
```

Select:

```text
Release | Win32
```

Build the solution.

## XP compatibility check

After building, check the executable headers:

```bat
dumpbin /headers FlexiSoftMdReader.exe | findstr /i "subsystem machine"
```

Expected lines for XP-compatible output:

```text
14C machine (x86)
5.01 subsystem version
2 subsystem (Windows GUI)
```

If the subsystem version is not `5.01`, the executable is not XP-compatible.

## Dependencies

The application is intended to avoid external frameworks:

- no .NET
- no WebView2
- no Qt
- no MFC

With static runtime, the release executable should not require a Visual C++ Redistributable on the target machine.

## Build output

Do not commit build output to the source repository.

Ignored/generated examples:

```text
.vs/
Debug/
Release/
x64/
Win32/
*.obj
*.pdb
*.ilk
*.tlog
*.exe
*.zip
```
