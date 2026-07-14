# FlexiSoftMdReader

FlexiSoftMdReader is a small standalone Win32 Markdown viewer for local documentation.

It is meant for simple offline documentation packages, service documentation, machine documentation, and older Windows systems where relying on file associations, browsers, editors, or modern Windows components is not practical.

## What it does

- opens local Markdown files,
- displays documents read-only,
- supports UTF-8 text,
- supports relative image paths,
- supports an optional font argument,
- supports system font names and TrueType font files,
- does not modify opened files,
- does not change Windows file associations,
- does not require .NET, WebView2, Qt or MFC.

## Start with the examples

The release package contains example files in the `examples` folder.

Open the basic Markdown example:

```bat
FlexiSoftMdReader.exe "examples\markdown_basic.md"
```

Open the table example:

```bat
FlexiSoftMdReader.exe "examples\markdown_tables.md"
```

Open the image example:

```bat
FlexiSoftMdReader.exe "examples\markdown_images.md"
```

Open an example with a bundled font file:

```bat
FlexiSoftMdReader.exe "examples\markdown_basic.md" "examples\fonts\NotoSans-Regular.ttf"
```

## Wiki pages

- [Usage](Usage) - command line usage and basic operation
- [Examples](Examples) - description of the included example files
- [Markdown Support](Markdown-Support) - supported Markdown subset
- [Images and Paths](Images-and-Paths) - relative paths and image loading
- [Font Handling](Font-Handling) - system fonts and bundled font files
- [Troubleshooting](Troubleshooting) - common problems and fixes
