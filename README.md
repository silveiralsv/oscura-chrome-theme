# Oscura Theme for Chrome

A sophisticated dark theme for Google Chrome that matches the Oscura color palette from your Cursor editor.

## Features

- **Dark UI**: Deep midnight backgrounds (#0B0B0F) for reduced eye strain
- **Elegant Accents**: Teal (#4EBE96) and blue (#479FFA) highlights
- **Consistent Design**: Matches your Oscura Cursor theme for a unified development experience
- **Full Coverage**: Themes frame, toolbar, tabs, bookmarks bar, and new tab page

## Color Palette

| Element | Color | Hex |
|---------|-------|-----|
| Frame (Active) | Oscura Midnight | `#0B0B0F` |
| Frame (Inactive) | Oscura Dusk | `#131419` |
| Toolbar | Oscura Dusk | `#131419` |
| Tab Text (Active) | Foreground | `#E6E6E6` |
| Tab Text (Inactive) | Muted | `#868F97` |
| Links | Accent Teal | `#4EBE96` |
| Headers | Accent Blue | `#479FFA` |
| Buttons | Dark Gray | `#2C2C31` |

## Installation

### Step 1: Load Theme in Chrome

1. Open Chrome and navigate to `chrome://extensions/`
2. Enable **Developer mode** (toggle in top-right corner)
3. Click **Load unpacked**
4. Navigate to and select the `oscura-chrome-theme` folder
5. The theme will apply immediately!

### Step 2: Enable DevTools Dark Theme (Optional)

Chrome DevTools can't use custom colors, but you can enable the built-in dark theme:

1. Open DevTools (`F12` or `Cmd+Option+I` on Mac)
2. Click the Settings gear icon (⚙️) or press `F1`
3. Go to **Preferences** → **Appearance** → **Theme**
4. Select **Dark**

### Step 3: Theme Web Content (Optional)

Install **Dark Reader** extension to apply dark colors to websites:

1. Install from [Chrome Web Store](https://chrome.google.com/webstore/detail/dark-reader/eimadpbcbfnmbkopoojfekhnkhdbieeh)
2. Click extension icon → **Dev tools** (bottom-right)
3. Under **Colors**, configure custom palette:
   - **Background**: `#0B0B0F`
   - **Text**: `#E6E6E6`
   - **Links**: `#4EBE96`
   - **Selection**: `#479FFA`

## Verification

After installation, check these areas to verify the theme is working:

- ✅ Window frame (should be dark #0B0B0F)
- ✅ Toolbar background (should be #131419)
- ✅ Active tab text (should be light #E6E6E6)
- ✅ Inactive tab text (should be muted #868F97)
- ✅ New tab page background (should be #0B0B0F)
- ✅ Links on new tab page (should be teal #4EBE96)
- ✅ Bookmarks bar text (should be light #E6E6E6)

## Updating the Theme

To modify colors:

1. Edit `manifest.json` in the theme folder
2. Go to `chrome://extensions/`
3. Click the reload icon (🔄) for the Oscura theme
4. Changes apply immediately

## What's Themed

### ✅ Fully Themed
- Window frame and borders
- Toolbar background
- Tab text colors
- New tab page background and links
- Bookmarks bar text
- Button backgrounds

### ⚠️ Limited Theming
- DevTools (uses built-in dark theme only)
- Extension popups (controlled by extensions)
- Settings pages (uses Chrome's internal theme)

### ❌ Cannot Theme
- System context menus (OS-controlled)
- PDF viewer
- Omnibox dropdown suggestions (partially themed)

## Troubleshooting

**Theme not loading?**
- Ensure Developer mode is enabled in `chrome://extensions/`
- Check that you selected the correct folder (should contain `manifest.json`)
- Try reloading the extension

**Colors look different?**
- Chrome applies tints to some UI elements based on the theme
- Some areas have limited customization options

**Want to share this theme?**
- Upload to GitHub for others to clone
- Or publish to Chrome Web Store (requires $5 developer fee)

## Credits

Based on the [Oscura theme](https://marketplace.cursorapi.com/items/?itemName=Fey.oscura) by Fey.

## License

MIT
