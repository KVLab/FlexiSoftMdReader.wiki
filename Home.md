# FlexiSoftMdReader Wiki

FlexiSoftMdReader is a small standalone Win32 Markdown viewer for local documentation.

It is intended for situations where a simple local `.md` viewer is more practical than relying on file associations, a browser, an editor, or modern Windows components. Typical use cases are service documentation, machine documentation, offline documentation packages, and older industrial PCs.

## Quick start

Open one of the included examples:

```bat
FlexiSoftMdReader.exe "examples\markdown_basic.md"
FlexiSoftMdReader.exe "examples\markdown_tables.md"
FlexiSoftMdReader.exe "examples\markdown_images.md"
```

Open an example with a bundled font file:

```bat
FlexiSoftMdReader.exe "examples\markdown_basic.md" "examples\fonts\NotoSans-Regular.ttf"
```

## Wiki pages

- [Usage](Usage) - command line usage and examples
- [Markdown Support](Markdown-Support) - supported Markdown subset
- [Font Handling](Font-Handling) - system fonts and font file usage
- [Build Windows XP](Build-Windows-XP) - build notes for XP-compatible Win32 output
- [Release Process](Release-Process) - clean release package workflow
- [Troubleshooting](Troubleshooting) - common issues
- [FlexiSoft Runtime Integration](FlexiSoft-Runtime-Integration) - optional integration notes

## Key features

- Win32 standalone executable
- XP-compatible build target
- read-only Markdown display
- UTF-8 support
- relative image paths
- optional font argument
- no .NET, WebView2, Qt or MFC
