# Firefox Configuration Guide

This guide provides detailed instructions for configuring Firefox to work with the Substrate theme.

## Required about:config Settings

All these preferences must be set to `true` for the theme to function properly.

### How to Access about:config

1. Type `about:config` in Firefox's address bar
2. Press Enter
3. Click "Accept the Risk and Continue" if warned
4. Search for each preference below and set it to `true`

---

## Configuration Preferences

### 1. Enable Custom User Stylesheets

```
toolkit.legacyUserProfileCustomizations.stylesheets = true
```

**Purpose:** Allows Firefox to load custom CSS from the chrome folder in your profile directory.

**Required:** Yes - Without this, none of the custom CSS will apply.

---

### 2. Enable SVG Context Properties

```
svg.context-properties.content.enabled = true
```

**Purpose:** Allows SVG icons to inherit colors from CSS, enabling proper icon theming.

**Required:** Yes - Icons may appear incorrectly colored without this.

---

### 3. Enable CSS color-mix Function

```
layout.css.color-mix.enabled = true
```

**Purpose:** Enables the CSS `color-mix()` function used for dynamic color calculations.

**Required:** Yes - Many color effects rely on this feature.

---

### 4. Enable Native Theme Support

```
browser.theme.native-theme = true
```

**Purpose:** Allows the browser to use native OS theming signals.

**Required:** Recommended - Improves theme integration with your OS.

---

### 5. Enable Sidebar Content Area Rounding

```
sidebar.revamp.round-content-area = true
```

**Purpose:** Enables rounded corners in the sidebar content area.

**Required:** Recommended - Matches the modern UI aesthetic.

---

### 6. Enable Transparent Browser Tabs

```
browser.tabs.allow_transparent_browser = true
```

**Purpose:** Allows the browser content area to have transparency effects.

**Required:** Yes - Essential for the translucent frosted glass effects.

---

## Quick Setup Script

You can copy-paste these preferences directly into about:config search:

```
toolkit.legacyUserProfileCustomizations.stylesheets
svg.context-properties.content.enabled
layout.css.color-mix.enabled
browser.theme.native-theme
sidebar.revamp.round-content-area
browser.tabs.allow_transparent_browser
```

Set each one to `true` by double-clicking or using the toggle button.

---

## Verification

After setting all preferences:

1. Restart Firefox completely
2. Check that the theme is applied
3. Verify translucent effects are visible in the URL bar and navigation area

---

## Troubleshooting

### Preferences reset after Firefox update

Some preferences may revert during major Firefox updates. Re-check these settings after updating.

### Can't find a preference

Some preferences may not exist by default. If a preference doesn't appear:

1. Right-click in the about:config page
2. Select "New" → "Boolean"
3. Enter the preference name exactly as shown
4. Set the value to `true`

### Theme still not working

1. Verify ALL six preferences are set to `true`
2. Confirm userChrome.css is in the correct profile directory
3. Restart Firefox (not just reload tabs)
4. Check Firefox Console (Ctrl+Shift+J) for CSS errors

---

## Optional Preferences

These are not required but may enhance your experience:

### Enable Browser Toolbox for Development

```
devtools.chrome.enabled = true
devtools.debugger.remote-enabled = true
```

Useful for debugging custom CSS and inspecting browser UI elements.

### Hardware Acceleration

Ensure hardware acceleration is enabled for better performance with blur effects:

Settings → General → Performance → Use hardware acceleration when available

---

## Security Note

The `toolkit.legacyUserProfileCustomizations.stylesheets` preference allows custom CSS to be loaded. Only use CSS from trusted sources, as malicious CSS could potentially:

- Modify browser UI in misleading ways
- Create phishing opportunities
- Expose sensitive information

Always review CSS files before applying them to your Firefox profile.

---

## Additional Resources

- [Mozilla about:config Preference Reference](https://kb.mozillazine.org/About:config_entries)
- [Firefox CSS Documentation](https://searchfox.org/)
- [r/FirefoxCSS Community](https://www.reddit.com/r/FirefoxCSS/)
