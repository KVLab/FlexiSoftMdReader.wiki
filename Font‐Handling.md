FlexiSoftMdReader supports flexible font configuration.

## System Fonts

Specify any installed system font by name:

```batch
FlexiSoftMdReader.exe "file.md" "Tahoma"
FlexiSoftMdReader.exe "file.md" "Arial"
FlexiSoftMdReader.exe "file.md" "Courier New"
```

If the font exists on the system, it is used. Otherwise falls back to default.

## Font Files

Specify a path to a TrueType (.ttf) file:

```batch
FlexiSoftMdReader.exe "file.md" "fonts\CustomFont.ttf"
FlexiSoftMdReader.exe "file.md" "C:\Fonts\NotoSans-Regular.ttf"
```

If the file exists and can be loaded, it is used.

## Default Font

If no font argument is provided:

```batch
FlexiSoftMdReader.exe "file.md"
```

Uses Windows default GUI font (safest for compatibility).

## Fallback Behavior

When a font is specified, the viewer tries:

1. **Font file** – Is it a valid `.ttf`?
2. **Font face** – Is it a system font?
3. **Default** – Use Windows GUI font

This ensures the viewer always has a usable font.

## Unicode Support

For multilingual documentation, use Unicode fonts:

- **Tahoma** – Western and Cyrillic
- **Arial** – Wide Unicode support
- **Segoe UI** – Comprehensive Unicode
- **NotoSans** – Extensive multi-script support

## Relative vs. Absolute Paths

**Relative paths** (relative to current directory):
```batch
FlexiSoftMdReader.exe "file.md" "fonts\custom.ttf"
```

**Absolute paths**:
```batch
FlexiSoftMdReader.exe "file.md" "C:\Program Files\App\fonts\custom.ttf"
```

Both work. Relative paths are often more portable.

## Examples

```batch
# Default (always works)
FlexiSoftMdReader.exe "docs\README.md"

# System font (Czech documentation)
FlexiSoftMdReader.exe "docs\MANUAL_cz.md" "Tahoma"

# Custom font (Ukrainian documentation)
FlexiSoftMdReader.exe "docs\MANUAL_uk.md" "fonts\NotoSans-Regular.ttf"

# If font not found, falls back to default
FlexiSoftMdReader.exe "docs\README.md" "NonExistent.ttf"
```