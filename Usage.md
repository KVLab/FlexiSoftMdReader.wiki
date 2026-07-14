# Usage

FlexiSoftMdReader is started from the command line with a Markdown file path and an optional font argument.

## Command format

```bat
FlexiSoftMdReader.exe "<markdown-file>" [font]
```

| Argument | Required | Description |
| --- | --- | --- |
| `<markdown-file>` | yes | Markdown file to open. |
| `[font]` | no | System font name or path to a TrueType font file. |

## Basic examples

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

## Use a system font

```bat
FlexiSoftMdReader.exe "examples\markdown_basic.md" "Tahoma"
FlexiSoftMdReader.exe "examples\markdown_basic.md" "Arial"
```

## Use the bundled font file

The example package contains:

```text
examples\fonts\NotoSans-Regular.ttf
```

Run:

```bat
FlexiSoftMdReader.exe "examples\markdown_basic.md" "examples\fonts\NotoSans-Regular.ttf"
```

## Paths with spaces

Always quote paths that may contain spaces:

```bat
FlexiSoftMdReader.exe "C:\Machine Documentation\README.md"
FlexiSoftMdReader.exe "examples\markdown_basic.md" "examples\fonts\NotoSans-Regular.ttf"
```

## What the viewer does not do

FlexiSoftMdReader is not an editor. It only displays the document.

It does not:

- save changes,
- modify the opened file,
- change `.md` file associations,
- execute scripts,
- use external CSS.
