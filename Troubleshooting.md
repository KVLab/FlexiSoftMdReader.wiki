# Troubleshooting

## Markdown file does not open

Check:

- the file path is correct,
- the path is quoted,
- the file exists,
- the file is readable,
- the file is encoded as UTF-8.

Example:

```bat
FlexiSoftMdReader.exe "examples\markdown_basic.md"
```

## Images are missing

Image paths in Markdown are resolved relative to the opened Markdown file.

For example, inside:

```text
examples\markdown_images.md
```

this Markdown:

```markdown
![Sample image](assets/sample_image.png)
```

loads:

```text
examples\assets\sample_image.png
```

Check:

- the image file exists,
- the relative path is correct,
- the image format is supported.

Supported formats:

```text
PNG, JPG/JPEG, GIF, BMP
```

## Font does not load

Check the font path.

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

Always quote paths:

```bat
FlexiSoftMdReader.exe "My Documents\README.md"
```

## Wrong working directory

Relative paths are interpreted from the current working directory for command line arguments.

If unsure, run the command from the folder where `FlexiSoftMdReader.exe` is located, or use full paths.

## XP compatibility

Check executable headers:

```bat
dumpbin /headers FlexiSoftMdReader.exe | findstr /i "subsystem machine"
```

Expected for XP-compatible build:

```text
14C machine (x86)
5.01 subsystem version
2 subsystem (Windows GUI)
```

## Build output accidentally appears in Git

Check:

```bat
git status
```

Build output should be ignored by `.gitignore`.

Do not commit:

```text
.vs/
Release/
Debug/
*.exe
*.zip
*.pdb
*.ilk
*.obj
*.tlog
```
