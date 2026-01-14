**Last Updated**: January 14, 2026
**Current Font**: Eurostile
**Difficulty**: Easy (5 minutes)

## Overview

THEO's typography system is centralized using CSS custom properties (variables). This means you can change the font across the entire application by updating **one single file**.

## Quick Change Guide

### Step 1: Prepare Your Font Files

1. **Obtain licensed font files** in these formats:
   - `.woff2` (required - best compression, modern browsers)
   - `.woff` (recommended - fallback for older browsers)
   - `.ttf` (optional - legacy support)

2. **Recommended font weights**:
   - Regular (400) - for body text
   - Medium (500) - optional, for subtle emphasis
   - Bold (700) - for headings and buttons

3. **Place font files** in: `frontend/public/fonts/[font-name]/`

   Example structure:
   ```
   frontend/public/fonts/
   └── your-font-name/
       ├── YourFont-Regular.woff2
       ├── YourFont-Regular.woff
       ├── YourFont-Bold.woff2
       └── YourFont-Bold.woff
   ```

### Step 2: Update Font Declarations (One File Only!)

**File to edit**: `frontend/src/styles/variables.css`

**Location**: Lines 11-29 (at the top of the file, before `:root`)

**What to change**:

1. **Update the `@font-face` declarations** with your new font files:

```css
@font-face {
  font-family: 'YourFontName';
  src: url('/fonts/your-font-name/YourFont-Regular.woff2') format('woff2'),
       url('/fonts/your-font-name/YourFont-Regular.woff') format('woff');
  font-weight: 400;
  font-style: normal;
  font-display: swap;
}

@font-face {
  font-family: 'YourFontName';
  src: url('/fonts/your-font-name/YourFont-Bold.woff2') format('woff2'),
       url('/fonts/your-font-name/YourFont-Bold.woff') format('woff');
  font-weight: 700;
  font-style: normal;
  font-display: swap;
}
```

2. **Update the CSS variable** (Line 128):

```css
/* Font Families */
--font-primary: 'YourFontName', system-ui, -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, Helvetica, Arial, sans-serif;
```

**That's it!** Every component will automatically use the new font.

### Step 3: Test

1. **Refresh your browser** (Cmd+Shift+R on Mac, Ctrl+Shift+R on Windows/Linux)
2. **Verify font rendering** across:
   - Body text
   - Headings (h1, h2, h3)
   - Buttons (all variants)
   - Pills (navigation buttons)
   - Dropdowns/select menus
   - Input fields
   - Settings panels

3. **Test all theme presets**:
   - Light mode
   - Dark mode
   - Cyberpunk theme
   - Nature theme
   - Corporate theme

4. **Check font weights**:
   - Regular text should use weight 400
   - Headings and buttons should use weight 600
   - Bold emphasis should use weight 700

## Complete Example: Switching to Inter Font

Let's say you want to switch from Eurostile to Inter font:

### 1. Obtain Inter Font Files

Download from [Google Fonts](https://fonts.google.com/specimen/Inter) or [rsms.me/inter](https://rsms.me/inter/)

### 2. Place Files

```
frontend/public/fonts/inter/
├── Inter-Regular.woff2
├── Inter-Regular.woff
├── Inter-Bold.woff2
└── Inter-Bold.woff
```

### 3. Edit `variables.css`

**Replace lines 11-29** with:

```css
@font-face {
  font-family: 'Inter';
  src: url('/fonts/inter/Inter-Regular.woff2') format('woff2'),
       url('/fonts/inter/Inter-Regular.woff') format('woff');
  font-weight: 400;
  font-style: normal;
  font-display: swap;
}

@font-face {
  font-family: 'Inter';
  src: url('/fonts/inter/Inter-Bold.woff2') format('woff2'),
       url('/fonts/inter/Inter-Bold.woff') format('woff');
  font-weight: 700;
  font-style: normal;
  font-display: swap;
}
```

**Update line 128** to:

```css
--font-primary: 'Inter', system-ui, -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, Helvetica, Arial, sans-serif;
```

### 4. Hard Refresh Browser

Done! Inter font now displays everywhere.

## Alternative: Using Web Font Services

If you use a web font service (Google Fonts, Adobe Fonts, etc.), you can skip hosting font files:

### Google Fonts Example

1. **Add font link** to `frontend/index.html` in the `<head>`:

```html
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;600;700&display=swap" rel="stylesheet">
```

2. **Update CSS variable** in `variables.css` (line 128):

```css
--font-primary: 'Inter', sans-serif;
```

3. **Remove `@font-face` declarations** (lines 11-29) - not needed when using web fonts

### Adobe Fonts Example

1. **Add font link** to `frontend/index.html`:

```html
<link rel="stylesheet" href="https://use.typekit.net/[your-project-id].css">
```

2. **Update CSS variable** in `variables.css`:

```css
--font-primary: 'your-adobe-font-name', sans-serif;
```

## Font Architecture Explained

### Why This Works

THEO uses a **single source of truth** approach:

```
variables.css (defines --font-primary)
    ↓
global.css (body and .app use var(--font-primary))
    ↓
All components inherit font-family
```

### What Uses the Font

Every UI element automatically inherits from the CSS variable:

- **Global elements** (`global.css`):
  - `body`, `.app`, `button`, `input`, `select`, `textarea`

- **Button components** (`buttons.css`):
  - `.btn-primary`, `.btn-secondary`, `.btn-danger`, `.btn-warning`
  - `.btn-pill`, `.btn-small`, `.new-session`
  - `.action-btn`, `.delete-btn`

- **Form elements** (`forms.css`):
  - `select`, `.form-group input`, `.form-row select`

- **Chat components** (`chat.css`):
  - `.chat-header button`

### What Doesn't Use the Font

Code blocks intentionally use a monospace font:

```css
--font-mono: ui-monospace, 'Cascadia Code', 'Source Code Pro', Menlo, Monaco, 'Courier New', monospace;
```

Code elements (`<code>`, `<pre>`) use `var(--font-mono)` for better code readability.

## Troubleshooting

### Font Not Loading

**Check browser console** (F12 → Console tab) for errors like:
```
Failed to load resource: net::ERR_FILE_NOT_FOUND
/fonts/your-font-name/YourFont-Regular.woff2
```

**Solutions**:
- Verify file paths are correct
- Ensure font files are in `frontend/public/fonts/` directory
- Check file names match exactly (case-sensitive!)
- Confirm file formats are correct (not renamed)

### Font Loads But Looks Wrong

**Possible causes**:
1. **Wrong font-weight specified**: Check that weight 400 and 700 files match the actual font files
2. **Missing fallback**: Ensure system fonts are in the fallback stack
3. **Browser cache**: Hard refresh (Cmd+Shift+R) or clear cache

### Font Works in Dev But Not Production

**Check production build**:
```bash
cd frontend
npm run build
npm run preview
```

If fonts work in preview but not deployed:
- Ensure font files are included in production build
- Check server is serving files from `/fonts/` directory
- Verify CORS headers if using external font service

### Some Elements Don't Update

Very rare, but if specific elements still show old font:
1. Check for inline `style="font-family: ..."` in Svelte components
2. Search for hardcoded `font-family` in component-specific CSS
3. Clear browser cache completely

## Font Performance Tips

### Optimize Loading

1. **Preload critical fonts** in `index.html`:

```html
<link rel="preload" href="/fonts/your-font/YourFont-Regular.woff2" as="font" type="font/woff2" crossorigin>
```

2. **Use `font-display: swap`** (already configured):
   - Text displays immediately in fallback font
   - Swaps to custom font when loaded
   - Prevents invisible text during load

### Minimize File Size

- **Use WOFF2 format**: 30% smaller than WOFF
- **Subset fonts**: Only include characters you need (Latin, numbers, etc.)
- **Limit weights**: Only load weights you actually use (400, 700)
- **Avoid italics**: If not needed, don't include italic variants

### Target Font Sizes

Recommended total font file sizes:
- **Excellent**: < 100KB (WOFF2)
- **Good**: 100-200KB
- **Acceptable**: 200-300KB
- **Heavy**: > 300KB (consider subsetting)

## Rollback Instructions

If you need to revert to the previous font:

### Back to Eurostile

**In `variables.css`**, restore lines 11-29:

```css
@font-face {
  font-family: 'Eurostile';
  src: url('/fonts/eurostile/eurostile.woff2') format('woff2'),
       url('/fonts/eurostile/eurostile.woff') format('woff'),
       url('/fonts/eurostile/eurostile.ttf') format('truetype');
  font-weight: 400;
  font-style: normal;
  font-display: swap;
}

@font-face {
  font-family: 'Eurostile';
  src: url('/fonts/eurostile/eurostile-bold.woff2') format('woff2'),
       url('/fonts/eurostile/eurostile-bold.woff') format('woff'),
       url('/fonts/eurostile/eurostile-bold.ttf') format('truetype');
  font-weight: 700;
  font-style: normal;
  font-display: swap;
}
```

And line 128:

```css
--font-primary: 'Eurostile', system-ui, -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, Helvetica, Arial, sans-serif;
```

### Back to System Fonts

Simply update line 128:

```css
--font-primary: system-ui, -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, Helvetica, Arial, sans-serif;
```

And remove the `@font-face` declarations (lines 11-29).

## Font Licensing Reminder

**Important**: Always ensure you have proper licensing for web fonts:

- ✅ **Licensed fonts**: Purchase web license or use free/open-source fonts
- ✅ **Google Fonts**: Free for commercial use
- ✅ **Adobe Fonts**: Included with Creative Cloud subscription
- ❌ **Desktop fonts**: Most desktop licenses don't cover web use
- ❌ **Pirated fonts**: Never use unlicensed fonts

## File Reference

**Files you need to edit** (only 1 file!):
- ✏️ `frontend/src/styles/variables.css` - Font declarations and CSS variable

**Files that automatically use the font** (no edits needed):
- `frontend/src/styles/global.css`
- `frontend/src/styles/components/buttons.css`
- `frontend/src/styles/components/forms.css`
- `frontend/src/styles/components/chat.css`
- All other component CSS files
- All Svelte components

**Font file location**:
- 📁 `frontend/public/fonts/[font-name]/`

## Quick Reference Card

```
┌─────────────────────────────────────────────────────────┐
│ QUICK FONT CHANGE                                       │
├─────────────────────────────────────────────────────────┤
│ 1. Add font files: frontend/public/fonts/[name]/       │
│ 2. Edit: frontend/src/styles/variables.css             │
│    - Update @font-face (lines 11-29)                    │
│    - Update --font-primary (line 128)                   │
│ 3. Hard refresh browser (Cmd+Shift+R)                   │
└─────────────────────────────────────────────────────────┘
```

## Support

If you encounter issues:
1. Check browser console for font loading errors
2. Verify file paths and names are correct
3. Ensure proper font licensing
4. Test with system font fallback first
5. Review this guide's troubleshooting section

---

**Related Documentation**:
- `/dev-docs/eurostile-font-implementation.md` - Original Eurostile implementation plan
- `frontend/src/styles/variables.css` - Font configuration file
- `DESIGN_SYSTEM.md` - THEO design system overview
