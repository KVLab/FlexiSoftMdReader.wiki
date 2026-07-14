# Examples

The release package contains a small `examples` folder that demonstrates the supported Markdown subset and typical usage.

Expected structure:

```text
examples/
  assets/
    sample_image.png
    warning_icon.png
  fonts/
    NotoSans-Regular.ttf
  markdown_basic.md
  markdown_images.md
  markdown_tables.md
```

## Basic Markdown

File:

```text
examples\markdown_basic.md
```

Run:

```bat
FlexiSoftMdReader.exe "examples\markdown_basic.md"
```

This example demonstrates:

- headings,
- paragraphs,
- bullet lists,
- numbered lists,
- bold text,
- italic text,
- inline code,
- fenced code blocks.

## Tables

File:

```text
examples\markdown_tables.md
```

Run:

```bat
FlexiSoftMdReader.exe "examples\markdown_tables.md"
```

This example demonstrates simple Markdown tables.

Tables are rendered as readable text. The viewer is not intended to provide advanced table layout or spreadsheet-like rendering.

## Images

File:

```text
examples\markdown_images.md
```

Run:

```bat
FlexiSoftMdReader.exe "examples\markdown_images.md"
```

This example demonstrates relative image paths.

It uses:

```text
examples\assets\sample_image.png
examples\assets\warning_icon.png
```

Inside the Markdown file, the images are referenced relative to the Markdown file location:

```markdown
![Sample image](assets/sample_image.png)
![Warning icon](assets/warning_icon.png)
```

## Font example

The bundled font file is:

```text
examples\fonts\NotoSans-Regular.ttf
```

Run any example with this font:

```bat
FlexiSoftMdReader.exe "examples\markdown_basic.md" "examples\fonts\NotoSans-Regular.ttf"
```

This demonstrates how to use a font file instead of a system font name.
