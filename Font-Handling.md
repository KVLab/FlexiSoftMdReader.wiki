# Font Handling

FlexiSoftMdReader accepts an optional second command line argument for font selection.

The font argument can be either:

- a Windows system font name,
- a path to a TrueType font file.

## Default behavior

If no font is specified, the viewer uses a safe system font.

```bat
FlexiSoftMdReader.exe "examples\markdown_basic.md"
```

## System font

Use a font installed in Windows:

```bat
FlexiSoftMdReader.exe "examples\markdown_basic.md" "Tahoma"
FlexiSoftMdReader.exe "examples\markdown_basic.md" "Arial"
```

## Bundled font file

The release examples include:

```text
examples\fonts\NotoSans-Regular.ttf
```

Use it like this:

```bat
FlexiSoftMdReader.exe "examples\markdown_basic.md" "examples\fonts\NotoSans-Regular.ttf"
```

## Paths with spaces

Quote the font path:

```bat
FlexiSoftMdReader.exe "examples\markdown_basic.md" "fonts\My Font.ttf"
```

## Fallback

If the requested font cannot be loaded, the viewer falls back to a safe system font.

This keeps documentation readable even when an optional bundled font is missing or a system font is not installed.
