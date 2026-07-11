FlexiSoftMdReader supports common Markdown syntax for documentation display.

## Supported Elements

### Headings

```markdown
# Level 1
## Level 2
### Level 3
```

Supported: Levels 1, 2, 3

### Lists

**Bullet lists:**

```markdown
- Item 1
- Item 2
- Item 3
```

**Numbered lists:**

```markdown
1. First
2. Second
3. Third
```

### Code

**Inline:**

```markdown
This is `code` in text.
```

**Blocks:**

````markdown
```cpp
#include <windows.h>
```
````

### Text Formatting

```markdown
**bold**
*italic*
***bold and italic***
```

### Tables

```markdown
| Column 1 | Column 2 |
|----------|----------|
| Cell A   | Cell B   |
```

Tables are displayed as readable preformatted text.

### Images

```markdown
![alt text](relative/path.png)
```

Paths are relative to the Markdown file directory.

**Supported formats**: PNG, JPG, GIF, BMP

### Links

```markdown
[text](url)
```

Links are displayed as text (not clickable).

## Not Supported

- HTML tags
- Subscript/Superscript (H~2~O)
- Strikethrough (~~text~~)
- Task lists (- [x] Task)
- Footnotes
- Emojis
- Complex table formatting

## Character Encoding

Accepts UTF-8 with or without BOM. Suitable for multilingual documentation (Czech, Ukrainian, German, French, etc.).

## Image Path Resolution

When opening `docs/README.md`:
- Reference `![](images/logo.png)`
- Resolves to `docs/images/logo.png`

Paths must use backslashes (`\`) on Windows.