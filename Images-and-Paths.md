# Images and Paths

FlexiSoftMdReader supports images with relative paths.

Image paths inside Markdown are resolved relative to the opened Markdown file.

## Example

Opened file:

```text
examples\markdown_images.md
```

Markdown content:

```markdown
![Sample image](assets/sample_image.png)
![Warning icon](assets/warning_icon.png)
```

Resolved image files:

```text
examples\assets\sample_image.png
examples\assets\warning_icon.png
```

## Recommended folder structure

For documentation packages, keep images next to the Markdown files in a local `assets` folder:

```text
docs/
  README.md
  MANUAL.md
  assets/
    image1.png
    image2.png
```

For the included examples:

```text
examples/
  markdown_images.md
  assets/
    sample_image.png
    warning_icon.png
```

## Supported image formats

```text
PNG
JPG / JPEG
GIF
BMP
```

## Path recommendations

Use simple relative paths in Markdown:

```markdown
![Image](assets/image.png)
```

Avoid absolute paths when preparing portable documentation packages.

Good:

```markdown
![Sample](assets/sample_image.png)
```

Bad for portable packages:

```markdown
![Sample](C:\Users\Someone\Pictures\sample_image.png)
```

## Missing image behavior

If an image cannot be loaded, the document should still open. Check:

- file exists,
- path is relative to the Markdown file,
- filename is correct,
- extension is supported.
