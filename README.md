# Substrate - Firefox Custom Theme

A modern, translucent Firefox theme with a modular CSS architecture featuring frosted glass effects and customizable UI elements.

## Features

- 🎨 **Translucent UI** - Frosted glass effects with backdrop blur
- 🌓 **Light/Dark Theme Support** - Automatic theme adaptation
- 📦 **Modular CSS** - Organized, maintainable stylesheets
- 🔄 **Auto-sync Script** - Automated deployment to Firefox profile
- ⚡ **Performance Optimized** - Minimal overhead

## Quick Start

### Prerequisites

- Firefox Browser
- macOS/Linux (for sync script)

### Installation

1. **Clone the repository**
   ```bash
   git clone https://github.com/sohansubhash/substrate.git
   cd substrate
   ```

2. **Configure Firefox**

   Open `about:config` in Firefox and set these preferences to `true`:
   ```
   toolkit.legacyUserProfileCustomizations.stylesheets
   svg.context-properties.content.enabled
   layout.css.color-mix.enabled
   browser.theme.native-theme
   sidebar.revamp.round-content-area
   browser.tabs.allow_transparent_browser
   ```

3. **Set up sync script**

   Run the sync script once to create the config file:
   ```bash
   ./sync.sh
   ```

   Edit the generated `.env` file and set your Firefox profile path:
   ```bash
   # For macOS
   FIREFOX_PROFILE_PATH="/Users/username/Library/Application Support/Firefox/Profiles/xxxxxxxx.default-release"

   # For Linux
   FIREFOX_PROFILE_PATH="/home/username/.mozilla/firefox/xxxxxxxx.default-release"
   ```

4. **Deploy the theme**
   ```bash
   ./sync.sh
   ```

   The script will automatically restart Firefox to apply changes.

## Finding Your Firefox Profile Path

### macOS
```bash
ls ~/Library/Application\ Support/Firefox/Profiles/
```

### Linux
```bash
ls ~/.mozilla/firefox/
```

Look for a directory ending in `.default-release` or `.default`.

## Project Structure

```
substrate/
├── chrome/                 # Theme files
│   ├── modules/           # Modular CSS components
│   │   ├── navigation.css # Navigation bar styles
│   │   ├── tabs.css       # Tab bar styles
│   │   ├── sidebar.css    # Sidebar styles
│   │   ├── urlbar.css     # URL bar styles (translucent effect)
│   │   ├── ui-elements.css # UI component styles
│   │   ├── transparency.css # Window transparency
│   │   └── layout.css     # General layout
│   ├── userChrome.css     # Main stylesheet (imports modules)
│   └── archive/           # Archived/backup styles
├── site/                  # CSS configurator web app (Astro)
├── sync.sh                # Auto-sync script
└── notes.txt              # Reference links and resources
```

## Customization

The theme is modular - you can enable/disable specific features by commenting out imports in `chrome/userChrome.css`:

```css
@import url("modules/transparency.css");  /* Window transparency */
@import url("modules/navigation.css");    /* Navigation bar */
@import url("modules/tabs.css");         /* Tab styles */
@import url("modules/sidebar.css");      /* Sidebar */
@import url("modules/urlbar.css");       /* URL bar translucency */
@import url("modules/ui-elements.css");  /* UI components */
@import url("modules/layout.css");       /* Layout fixes */
```

## Sync Script Options

Edit `.env` to configure sync behavior:

```bash
# Auto restart Firefox after sync
AUTO_RESTART_FIREFOX=true  # or false
```

## Troubleshooting

### Theme not applying
1. Verify `toolkit.legacyUserProfileCustomizations.stylesheets` is `true` in `about:config`
2. Check that files are in the correct profile directory
3. Restart Firefox completely

### Transparent effects not showing
1. Enable all required `about:config` preferences listed above
2. Ensure your compositor supports backdrop-filter (Linux users)
3. Try disabling hardware acceleration in Firefox settings

### Sync script fails
1. Verify Firefox profile path is correct in `.env`
2. Ensure the profile directory exists
3. Check file permissions

## Resources

- [Firefox CSS Hacks](https://github.com/MrOtherGuy/firefox-csshacks)
- [r/FirefoxCSS](https://www.reddit.com/r/FirefoxCSS/)
- [Firefox Source Docs](https://searchfox.org/)

## License

MIT

## Contributing

Contributions welcome! Please open an issue or PR.