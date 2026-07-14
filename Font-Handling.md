# Font Handling

FlexiSoftMdReader accepts an optional second command line argument for font selection.

The font argument can be:

- a Windows system font name,
- a path to a TrueType font file.

## Default font

If no font is specified, the viewer uses a safe system font.

```bat
FlexiSoftMdReader.exe "examples\markdown_basic.md"
```

## System font

```bat
FlexiSoftMdReader.exe "examples\markdown_basic.md" "Tahoma"
FlexiSoftMdReader.exe "examples\markdown_basic.md" "Arial"
```

## Font file

The release package includes a sample font under:

```text
examples\fonts\NotoSans-Regular.ttf
```

Run:

```bat
FlexiSoftMdReader.exe "examples\markdown_basic.md" "examples\fonts\NotoSans-Regular.ttf"
```

## Fallback behavior

If the requested font file cannot be loaded, or if the requested system font is not available, the viewer falls back to a safe system font.

This is intentional. Documentation should still open even when the preferred font is missing.

## Practical notes

- Quote font paths that contain spaces.
- Keep bundled fonts close to the documentation package.
- For portable release packages, use a relative font path such as `examples\fonts\NotoSans-Regular.ttf`.
