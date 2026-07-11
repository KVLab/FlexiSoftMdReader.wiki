**Title**: Usage

```markdown
# Usage

FlexiSoftMdReader is a command-line tool for viewing Markdown files.

## Basic Command

```batch
FlexiSoftMdReader.exe "<path>" [font]
```

## Parameters

- `<path>` – Path to Markdown file (required)
- `[font]` – Optional font (system font name or `.ttf` file path)

## Examples

### Default Font

```batch
FlexiSoftMdReader.exe "docs\README.md"
```

### System Font

```batch
FlexiSoftMdReader.exe "docs\README.md" "Tahoma"
FlexiSoftMdReader.exe "docs\README.md" "Arial"
```

### Font File

```batch
FlexiSoftMdReader.exe "docs\README.md" "fonts\NotoSans.ttf"
```

## Paths

### Relative Paths

```batch
FlexiSoftMdReader.exe "..\docs\README.md"
FlexiSoftMdReader.exe ".\examples\markdown_basic.md"
```

### Absolute Paths

```batch
FlexiSoftMdReader.exe "C:\Users\Alice\docs\README.md"
```

### Paths with Spaces

Always quote paths with spaces:

```batch
FlexiSoftMdReader.exe "My Documents\README.md"
```

## From Batch Files

```batch
@echo off
FlexiSoftMdReader.exe "%CD%\docs\README.md" "Tahoma"
```

## Font Behavior

When a font is specified:

1. Try to load as TTF file
2. Try to find as system font
3. Fall back to Windows default

If a font cannot be loaded, the viewer automatically uses a safe system font.

## Image Resolution

Image paths in Markdown are resolved relative to the file's directory.

Example: If opening `docs/README.md` with `![](images/logo.png)`, the image is loaded from `docs/images/logo.png`.
```