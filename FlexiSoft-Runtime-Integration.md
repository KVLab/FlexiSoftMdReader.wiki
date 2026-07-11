FlexiSoftMdReader is designed for use with FlexiSoft Runtime.

## Runtime Context

FlexiSoft Runtime is a tool for managing machine fleets, especially legacy systems running Windows XP. When users need to view documentation, FlexiSoft Runtime launches FlexiSoftMdReader.

## How Runtime Calls the Viewer

Runtime passes document path and font:

```batch
FlexiSoftMdReader.exe "docs\README_cz.md" "Tahoma"
FlexiSoftMdReader.exe "docs\MANUAL_uk.md" "fonts\NotoSans-Regular.ttf"
```

## Parameters

1. **Document path** – Markdown file to display
2. **Font** – System font or TTF file path

## Window Behavior

- Opens as standalone window
- Runtime continues running (doesn't wait)
- User can keep documentation open while using runtime
- Multiple windows can be open at once
- Closing window doesn't affect runtime

## File Organization

Runtime documentation structure:

```
FlexiSoft_runtime/
├── docs/
│   ├── README.md
│   ├── README_cz.md
│   ├── MANUAL_uk.md
│   └── images/
├── FlexiSoftMdReader.exe
└── fonts/  (optional)
    └── *.ttf
```

## Image Paths

Images in Markdown are resolved relative to the document directory.

Example: `docs/README.md` with `![](images/logo.png)` looks for `docs/images/logo.png`.

## Font Selection

Runtime determines appropriate font based on:
- User language
- System fonts available
- Custom fonts packaged with runtime

## Error Handling

If document file cannot be found, FlexiSoftMdReader displays error. Runtime should:

1. Verify document path exists
2. Handle viewer exit codes
3. Provide user feedback

## XP Compatibility

FlexiSoftMdReader targets subsystem 5.01 (Windows XP). Works on:

- Windows XP SP3
- Windows Vista and later
- All modern Windows versions

On Windows XP where .md viewers don't exist, FlexiSoftMdReader provides reliable documentation display.