# FlexiSoft Runtime Integration

This page describes optional integration with another application.

FlexiSoftMdReader can be launched by any program that needs to open local Markdown documentation in a controlled read-only viewer.

## Basic call

```bat
FlexiSoftMdReader.exe "<markdown-file>" [font]
```

## Example

```bat
FlexiSoftMdReader.exe "examples\markdown_basic.md"
FlexiSoftMdReader.exe "examples\markdown_basic.md" "Tahoma"
FlexiSoftMdReader.exe "examples\markdown_basic.md" "examples\fonts\NotoSans-Regular.ttf"
```

## Integration notes

An external application can pass:

- the Markdown file path,
- an optional effective UI font,
- either a font face name or a font file path.

The viewer does not modify the opened file and does not change Windows file associations.

## Font fallback

If the requested font cannot be loaded, FlexiSoftMdReader uses a safe system font.

This allows the documentation to open even if an optional bundled font is missing.

## Relative paths

Images inside the Markdown file are resolved relative to the Markdown file location.

For example:

```markdown
![Sample image](assets/sample_image.png)
```

opened from:

```text
examples\markdown_images.md
```

loads:

```text
examples\assets\sample_image.png
```
