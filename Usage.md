# Usage

FlexiSoftMdReader is launched from the command line with a Markdown file path and an optional font argument.

## Basic command

```bat
FlexiSoftMdReader.exe "<markdown-file>" [font]
```

## Parameters

| Parameter | Required | Description |
| --- | --- | --- |
| `<markdown-file>` | yes | Path to the Markdown file to open. |
| `[font]` | no | System font name or path to a TrueType font file. |

## Included examples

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

## System font

```bat
FlexiSoftMdReader.exe "examples\markdown_basic.md" "Tahoma"
FlexiSoftMdReader.exe "examples\markdown_basic.md" "Arial"
```

## Font file

The release package includes a sample font in `examples\fonts`.

```bat
FlexiSoftMdReader.exe "examples\markdown_basic.md" "examples\fonts\NotoSans-Regular.ttf"
```

## Paths with spaces

Always quote paths that may contain spaces:

```bat
FlexiSoftMdReader.exe "My Documents\README.md"
FlexiSoftMdReader.exe "examples\markdown_basic.md" "examples\fonts\NotoSans-Regular.ttf"
```

## Image paths

Image paths inside Markdown are resolved relative to the opened Markdown file.

Example inside `examples\markdown_images.md`:

```markdown
![Sample image](assets/sample_image.png)
```

The image is loaded from:

```text
examples\assets\sample_image.png
```
