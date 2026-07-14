# Markdown Support

FlexiSoftMdReader supports a practical Markdown subset for local documentation.

It is not a full GitHub Flavored Markdown renderer. The goal is simple and reliable local display.

## Headings

```markdown
# Heading 1
## Heading 2
### Heading 3
```

## Paragraphs

Regular text is displayed as paragraphs.

```markdown
This is a simple paragraph.
```

## Bullet lists

```markdown
- first item
- second item
- third item
```

## Numbered lists

```markdown
1. first item
2. second item
3. third item
```

## Bold and italic text

```markdown
**bold text**
*italic text*
```

## Inline code

```markdown
Use `FlexiSoftMdReader.exe` to open a Markdown file.
```

## Fenced code blocks

````markdown
```bat
FlexiSoftMdReader.exe "examples\markdown_basic.md"
```
````

## Tables

Simple tables are supported as readable text.

```markdown
| File | Purpose |
| --- | --- |
| markdown_basic.md | basic syntax |
| markdown_tables.md | table syntax |
| markdown_images.md | image syntax |
```

## Links

Links are displayed as text.

```markdown
[Project repository](https://github.com/KVLab/FlexiSoftMdReader)
```

## Images

Relative image paths are supported.

```markdown
![Sample image](assets/sample_image.png)
```

Supported image formats:

```text
PNG, JPG/JPEG, GIF, BMP
```

## Intentional limitations

These limitations are intentional:

- no editing,
- no JavaScript,
- no external CSS,
- no advanced GitHub-specific extensions,
- no complex table layout,
- links are displayed as text.
