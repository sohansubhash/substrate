# Sync Script Usage Guide

The sync script (`sync.sh`) automates the deployment of CSS theme files to your Firefox profile directory.

## Overview

The script:
- Copies theme files from the repository to your Firefox profile
- Automatically creates the chrome directory if needed
- Optionally restarts Firefox to apply changes
- Validates paths and provides helpful error messages

---

## Initial Setup

### Step 1: Run the Script

The first time you run the script, it will create a configuration file:

```bash
./sync.sh
```

This creates `.env` in the project root.

### Step 2: Configure Your Profile Path

Edit the `.env` file and set your Firefox profile path:

```bash
# macOS Example
FIREFOX_PROFILE_PATH="/Users/username/Library/Application Support/Firefox/Profiles/abc123xyz.default-release"

# Linux Example
FIREFOX_PROFILE_PATH="/home/username/.mozilla/firefox/abc123xyz.default-release"
```

### Step 3: Set Auto-Restart Preference (Optional)

```bash
# Automatically restart Firefox after syncing
AUTO_RESTART_FIREFOX=true

# Prompt before restarting
AUTO_RESTART_FIREFOX=false
```

---

## Finding Your Firefox Profile Path

### macOS

```bash
ls ~/Library/Application\ Support/Firefox/Profiles/
```

Look for a directory ending in `.default-release` or `.default`.

Full path example:
```
/Users/yourname/Library/Application Support/Firefox/Profiles/abc123xyz.default-release
```

### Linux

```bash
ls ~/.mozilla/firefox/
```

Look for a directory ending in `.default-release` or `.default`.

Full path example:
```
/home/yourname/.mozilla/firefox/abc123xyz.default-release
```

### Windows (Git Bash/WSL)

```bash
ls /c/Users/yourname/AppData/Roaming/Mozilla/Firefox/Profiles/
```

---

## Using the Sync Script

### Basic Usage

After configuration, simply run:

```bash
./sync.sh
```

The script will:
1. Validate your profile path exists
2. Copy `userChrome.css` to your profile
3. Copy the `modules/` directory
4. Copy `userContent.css` if it exists
5. Optionally restart Firefox

### What Gets Synced

The following files/directories are synced:

```
chrome/userChrome.css       → {profile}/chrome/userChrome.css
chrome/modules/             → {profile}/chrome/modules/
chrome/userContent.css      → {profile}/chrome/userContent.css (if exists)
```

---

## Configuration Options

### .env File Reference

```bash
# Required: Path to your Firefox profile directory
FIREFOX_PROFILE_PATH="/path/to/firefox/profile"

# Optional: Auto-restart Firefox after sync
# Values: true or false
# Default: true
AUTO_RESTART_FIREFOX=true
```

---

## Auto-Restart Behavior

### When AUTO_RESTART_FIREFOX=true

The script will:
1. Quit Firefox gracefully (saving tabs/session)
2. Wait for Firefox to fully close
3. Restart Firefox automatically
4. All windows and tabs are restored

### When AUTO_RESTART_FIREFOX=false

The script will:
1. Ask if you want to restart
2. Wait for your input (y/N)
3. Restart only if you confirm

---

## Troubleshooting

### Error: "FIREFOX_PROFILE_PATH not set in .env file"

**Solution:** Edit `.env` and add your Firefox profile path:
```bash
FIREFOX_PROFILE_PATH="/your/firefox/profile/path"
```

### Error: "Firefox profile directory not found"

**Causes:**
- Profile path is incorrect
- Profile path contains typos
- Using wrong path for your OS

**Solution:** Verify the path exists:
```bash
# macOS/Linux
ls -la "/your/firefox/profile/path"
```

### Error: "chrome directory not found in repository"

**Cause:** Running script from wrong directory

**Solution:** Run from the repository root:
```bash
cd /path/to/substrate
./sync.sh
```

### Error: "userChrome.css not found"

**Cause:** Repository structure is corrupted or incomplete

**Solution:** Ensure repository is properly cloned:
```bash
git status
git pull origin main
```

### Firefox doesn't restart (macOS)

**Cause:** AppleScript permissions or Firefox not installed in default location

**Solution:**
1. Grant Terminal/iTerm full disk access in System Preferences
2. Restart Firefox manually
3. Or disable auto-restart: `AUTO_RESTART_FIREFOX=false`

### Permission denied error

**Cause:** Script doesn't have execute permissions

**Solution:**
```bash
chmod +x sync.sh
```

---

## Advanced Usage

### Sync Without Restart

Temporarily disable restart for one run:

```bash
AUTO_RESTART_FIREFOX=false ./sync.sh
```

### Watch Mode (Development)

For active development, use a file watcher to auto-sync on changes:

```bash
# Install fswatch (macOS)
brew install fswatch

# Watch for changes and auto-sync
fswatch -o chrome/ | xargs -n1 -I{} ./sync.sh
```

```bash
# Install inotify-tools (Linux)
sudo apt-get install inotify-tools

# Watch for changes and auto-sync
while inotifywait -r chrome/; do ./sync.sh; done
```

### Dry Run (Check What Will Sync)

The script doesn't have a built-in dry-run mode, but you can preview:

```bash
# Show what files would be copied
ls -la chrome/userChrome.css
ls -la chrome/modules/
ls -la chrome/userContent.css 2>/dev/null
```

---

## Platform-Specific Notes

### macOS

- Uses AppleScript for Firefox restart
- Requires Terminal to have necessary permissions
- Supports paths with spaces (use quotes in .env)

### Linux

- Restart functionality may vary by desktop environment
- Ensure Firefox is named "Firefox" in process list
- Some distributions may need manual restart

### Windows (Git Bash/WSL)

- Sync script works in Git Bash or WSL
- Auto-restart may not work; manual restart recommended
- Use forward slashes in paths: `/c/Users/...`

---

## Security Considerations

### .env File

The `.env` file contains your profile path. It's excluded from Git via `.gitignore`.

**Never commit `.env` to version control** - it may expose your username/filesystem structure.

### Profile Directory Access

The script needs write access to your Firefox profile. This is safe when:
- You trust the CSS files being synced
- You've reviewed the sync script source code
- Files come from a trusted source

---

## Workflow Examples

### Quick Fix Workflow

1. Edit CSS files
2. Run sync script
3. Firefox auto-restarts
4. Changes are live

```bash
vim chrome/modules/urlbar.css
./sync.sh
# Firefox restarts automatically
```

### Testing Workflow

1. Make changes
2. Sync without restart
3. Manually toggle `userChrome.css` to reload

```bash
vim chrome/modules/tabs.css
AUTO_RESTART_FIREFOX=false ./sync.sh
# Manually reload in Firefox: about:config → toggle toolkit.legacyUserProfileCustomizations.stylesheets
```

### Multi-Profile Workflow

Create multiple `.env` files for different profiles:

```bash
# .env.personal
FIREFOX_PROFILE_PATH="/path/to/personal/profile"

# .env.work
FIREFOX_PROFILE_PATH="/path/to/work/profile"

# Sync to specific profile
cp .env.personal .env && ./sync.sh
cp .env.work .env && ./sync.sh
```

---

## Tips & Best Practices

1. **Test changes before syncing** - Syntax errors can break Firefox UI
2. **Keep Firefox closed when testing** - Easier to debug issues
3. **Use version control** - Commit working states before experiments
4. **Backup your profile** - Before major changes, backup your Firefox profile
5. **Check Firefox console** - Use Ctrl+Shift+J to see CSS errors

---

## Related Documentation

- [README.md](README.md) - Main project documentation
- [FIREFOX_CONFIG.md](FIREFOX_CONFIG.md) - Firefox configuration guide
- [notes.txt](notes.txt) - Reference links and resources
