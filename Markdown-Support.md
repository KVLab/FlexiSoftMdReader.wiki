# Markdown Support

FlexiSoftMdReader supports a practical Markdown subset for local service documentation.

It is not a full GitHub Flavored Markdown renderer. The goal is simple and reliable local display on older Windows systems.

## Supported syntax

## Headings

```markdown
# Heading 1
## Heading 2
### Heading 3
```

## Lists

```markdown
- item
- item
- item
```

```markdown
1. first
2. second
3. third
```

## Emphasis

```markdown
**bold text**
*italic text*
```

## Inline code

```markdown
Use `FlexiSoftMdReader.exe` to open a document.
```

## Fenced code blocks

````markdown
```bat
FlexiSoftMdReader.exe "examples\markdown_basic.md"
```
````

## Tables

Simple Markdown tables are rendered as readable text.

```markdown
| Name | Description |
| --- | --- |
| README.md | main documentation |
| examples | sample files |
```

## Links

Links are displayed as text.

```markdown
[GitHub](https://github.com/KVLab/FlexiSoftMdReader)
```

## Images

Relative image paths are supported.

```markdown
![Sample image](assets/sample_image.png)
![Warning icon](assets/warning_icon.png)
```

If the opened file is:

```text
examples\markdown_images.md
```

then images are loaded from:

```text
examples\assets\sample_image.png
examples\assets\warning_icon.png
```

Supported image formats:

```text
PNG, JPG/JPEG, GIF, BMP
```

## Intentional limitations

- no JavaScript
- no external CSS
- no editing
- no advanced GitHub-specific extensions
- simple table rendering only
