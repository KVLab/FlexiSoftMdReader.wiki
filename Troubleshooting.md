Common issues and solutions.

## Application Won't Start

### "File not found"

**Solution**: 
- Verify path: `dir "path\to\file.md"`
- Use absolute paths for testing
- Check for typos

### No window appears

**Solution**:
- Try different Markdown file
- Test with simple text file
- Check Windows Event Viewer for errors

## Images Not Displaying

### Image shows broken

**Solution**:
1. Verify image path in Markdown
2. Check file exists: `dir "path\to\image.png"`
3. Use backslashes (`\`) not forward slashes
4. Paths are relative to document directory

### Unsupported format

**Solution**:
- Use PNG (most reliable)
- Supported: PNG, JPG, GIF, BMP
- Convert images to PNG

## Font Problems

### Font not loading

**Solution**:
1. Verify font file exists: `dir "fonts\font.ttf"`
2. Try without font argument (uses default)
3. Try common system font: `"Tahoma"`

### Wrong font displayed

**Solution**:
- Check font name spelling
- Use standard fonts: Tahoma, Arial, Courier New
- Check: Control Panel → Fonts
- Viewer falls back to default if font not found

### International characters appear as boxes

**Solution**:
- Use Unicode fonts: Tahoma, Arial, Segoe UI
- NotoSans for multilingual support
- Verify Markdown file uses UTF-8

## Windows XP Compatibility

### "Cannot run on this computer" (XP)

**Solution**:
1. Verify built with `v141_xp` toolset
2. Check subsystem: `dumpbin /headers FlexiSoftMdReader.exe`
3. Must show: `5.01 subsystem version`
4. Rebuild with correct toolset if needed

### Missing dependencies

**Solution**:
- Ensure build used static runtime (/MT)
- No external DLLs should be required
- Check: `dumpbin /dependents FlexiSoftMdReader.exe`
- Should only show system DLLs

## Markdown Issues

### Markdown not parsed correctly

**Solution**:
- Check [Markdown Support](Markdown-Support) for supported syntax
- Unsupported features won't render
- Use simple Markdown structures

### Tables appear as plain text

This is expected. Tables display as readable preformatted text.

## File Encoding

### Characters appear garbled

**Solution**:
1. Save file as UTF-8
2. In text editor: Save As → Encoding UTF-8
3. Verify in Notepad: Encoding should say "UTF-8"

## Getting Help

1. Check [Usage](Usage) for command syntax
2. Check [Markdown Support](Markdown-Support)
3. Review examples in repository
4. Search GitHub issues
5. Check [Font Handling](Font-Handling) for font problems