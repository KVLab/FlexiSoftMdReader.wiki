# Troubleshooting

## The Markdown file does not open

Check:

- the file exists,
- the path is correct,
- the path is quoted,
- the file is readable,
- the file is saved as UTF-8.

Try one of the included examples:

```bat
FlexiSoftMdReader.exe "examples\markdown_basic.md"
```

## Images are missing

Image paths are resolved relative to the opened Markdown file.

For example, inside:

```text
examples\markdown_images.md
```

this image path:

```markdown
![Sample image](assets/sample_image.png)
```

loads:

```text
examples\assets\sample_image.png
```

Check:

- the image file exists,
- the path is correct,
- the image format is supported.

Supported image formats:

```text
PNG, JPG/JPEG, GIF, BMP
```

## Font does not load

Check the font name or font file path.

Bundled example font:

```text
examples\fonts\NotoSans-Regular.ttf
```

Run:

```bat
FlexiSoftMdReader.exe "examples\markdown_basic.md" "examples\fonts\NotoSans-Regular.ttf"
```

If the font cannot be loaded, the viewer falls back to a safe system font.

## Paths with spaces

Always quote paths with spaces:

```bat
FlexiSoftMdReader.exe "C:\Machine Documentation\README.md"
```

## Relative paths do not work

Run the command from the folder where the release package was extracted, or use full paths.

Example release package layout:

```text
FlexiSoftMdReader.exe
examples\markdown_basic.md
examples\assets\sample_image.png
examples\fonts\NotoSans-Regular.ttf
```

Working command:

```bat
FlexiSoftMdReader.exe "examples\markdown_images.md"
```

## The viewer opens, but formatting looks simple

This is normal.

FlexiSoftMdReader is intentionally a simple local documentation viewer. It is not a full GitHub Flavored Markdown renderer and does not use external CSS.
