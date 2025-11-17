# Archive Folder

This folder contains historical CSS files and previous theme iterations for reference purposes.

## Files

### old.css
**Purpose:** Original macOS translucent tabbar theme
**Lines:** 76
**Key Features:**
- macOS-specific vibrant titlebar effects
- Light/dark mode support using `-moz-appearance`
- Tab bar translucency with native macOS blur
- Selected tab border improvements

**Historical Context:** This was the initial approach using macOS-native vibrant effects before transitioning to the current cross-platform modular design.

**Use Case:** Reference for macOS-specific styling techniques and native appearance values.

---

### temp.css
**Purpose:** Comprehensive theme prototype and testing ground
**Lines:** 2654
**Key Features:**
- Complete Firefox UI overhaul
- Advanced translucency effects with `backdrop-filter`
- Complex layout positioning and transformations
- Sidebar integration and hover states
- Floating urlbar with expansion animations
- Custom titlebar buttons for macOS
- Platform-specific adjustments (macOS, Windows, Linux)

**Historical Context:** This file represents a more experimental and comprehensive UI redesign with advanced CSS techniques. Many concepts from this file were refined and split into the current modular structure.

**Use Case:**
- Reference for advanced CSS techniques
- Source for alternative UI approaches
- Testing ground for new features before modularization

---

## Archive Policy

Files in this folder are:
- **Not loaded** by the active theme (not imported in userChrome.css)
- **Not synced** to Firefox profiles by sync.sh
- **Kept for reference** to understand the theme's evolution
- **Safe to delete** if you're not interested in historical context

---

## Extracting Code from Archive

If you want to use concepts from archived files:

1. **Identify the feature** you want in the archive file
2. **Extract the CSS rules** related to that feature
3. **Add to appropriate module** in `chrome/modules/`
4. **Test thoroughly** as archived code may be outdated
5. **Update for current Firefox** versions if needed

Example:
```css
/* From archive/temp.css - frosted glass panel */
.panel-arrowcontent {
  background-color: light-dark(rgba(255, 255, 255, 0.55), rgba(25, 25, 25, 0.65)) !important;
  backdrop-filter: blur(30px) !important;
}

/* Add to chrome/modules/ui-elements.css after testing */
```

---

## Why Keep Archives?

1. **Learning Resource** - See how the theme evolved
2. **Feature Repository** - Previous implementations to draw from
3. **Rollback Reference** - Understand what changed and why
4. **Documentation** - Shows decision-making process

---

## Archive Maintenance

- **Add new archives** when making major structural changes
- **Document additions** in this README when adding files
- **Consider removal** of very outdated code (Firefox < version X)
- **Keep file sizes reasonable** - compress or remove if too large

---

## Version History

| File | Added | Firefox Version | Status |
|------|-------|-----------------|--------|
| old.css | Initial commit | ~100+ | Historical reference |
| temp.css | Baseline theme commit | ~100+ | Prototype reference |

---

## Related Documentation

- [Main README](../../README.md) - Current theme documentation
- [modules/](../modules/) - Active modular CSS files
- [userChrome.css](../userChrome.css) - Main stylesheet
