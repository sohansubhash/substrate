# Substrate CSS Configurator

An interactive web-based configurator for the Substrate Firefox theme, built with Astro.

## Features

- **Interactive Module Selection** - Choose which CSS modules to include in your theme
- **Live Preview** - See generated userChrome.css code in real-time
- **Copy to Clipboard** - One-click copying of generated CSS
- **Download Support** - Download userChrome.css directly
- **Responsive Design** - Works on desktop and mobile
- **Dark Mode Support** - Adapts to system color scheme

## Pages

### Home (`/`)
- Theme overview
- Screenshot showcase
- Links to configurator and GitHub

### Configurator (`/configurator`)
- Module selection interface
- Generated CSS preview
- Copy and download functionality
- Installation instructions

## CSS Modules

The configurator supports all Substrate theme modules:

| Module | Description | Recommended |
|--------|-------------|-------------|
| transparency.css | Window transparency effects | ✓ |
| navigation.css | Navigation bar styling | ✓ |
| tabs.css | Tab bar appearance | ✓ |
| sidebar.css | Sidebar integration | - |
| urlbar.css | Translucent URL bar | - |
| ui-elements.css | UI component styles | - |
| layout.css | Layout fixes | ✓ |

## Development

### Prerequisites
- Node.js 18+
- npm or pnpm

### Setup

```bash
cd site
npm install
```

### Commands

| Command | Action |
|---------|--------|
| `npm install` | Install dependencies |
| `npm run dev` | Start dev server at `localhost:4321` |
| `npm run build` | Build for production to `./dist/` |
| `npm run preview` | Preview production build |
| `npm run astro ...` | Run Astro CLI commands |

### Project Structure

```
site/
├── src/
│   ├── components/
│   │   ├── GridLayout.astro    # Main layout wrapper
│   │   ├── GridRow.astro       # Grid row component
│   │   └── FooterRow.astro     # Footer component
│   ├── images/                 # Theme screenshots and assets
│   └── pages/
│       ├── index.astro         # Home page
│       └── configurator.astro  # CSS configurator
├── public/                     # Static assets
└── package.json
```

## How the Configurator Works

1. **Module Data** - Defines available CSS modules with metadata
2. **User Selection** - Checkboxes allow enabling/disabling modules
3. **Code Generation** - Generates `@import` statements for selected modules
4. **Output Display** - Shows formatted CSS in syntax-highlighted code block
5. **Export Options** - Copy to clipboard or download as file

### Code Generation Logic

```javascript
// Generates CSS based on selected modules
function generateCode() {
  const selectedModules = getSelectedModules();
  let code = '/* Substrate - Firefox Custom Theme */\n';

  selectedModules.forEach(module => {
    code += `@import url("modules/${module}");\n`;
  });

  return code;
}
```

## Customization

### Adding New Modules

To add a new CSS module to the configurator:

1. Add module info to the `modules-grid` in `configurator.astro`:

```html
<label class="module-card">
    <input type="checkbox" name="new-module" value="new-module.css" checked />
    <div class="module-info">
        <h3>🎯 New Module</h3>
        <p>Description of what this module does</p>
    </div>
</label>
```

2. Add the module to the JavaScript modules array:

```javascript
const modules = [
    // ... existing modules
    { name: 'new-module', file: 'new-module.css', description: 'New module' },
];
```

3. Create the actual CSS file in `chrome/modules/new-module.css`

### Styling

The configurator uses scoped CSS within the Astro component. Key style features:

- **Responsive grid** for module cards
- **Gradient buttons** with hover effects
- **Dark mode** using `@media (prefers-color-scheme: dark)`
- **Syntax highlighting** for code blocks

## Deployment

The site can be deployed to any static hosting service:

### Netlify
```bash
npm run build
# Deploy dist/ folder
```

### Vercel
```bash
npm run build
# Deploy dist/ folder
```

### GitHub Pages
```bash
npm run build
# Deploy dist/ folder to gh-pages branch
```

## Integration with Main Project

The configurator generates code that references CSS modules in the main project:

```
substrate/
├── chrome/
│   └── modules/          # Referenced by configurator
│       ├── transparency.css
│       ├── navigation.css
│       └── ...
└── site/                 # This configurator
    └── src/pages/configurator.astro
```

Users download or copy the generated `userChrome.css` and place it alongside the `modules/` folder from the main repository.

## Browser Support

- Modern browsers with ES6+ support
- Clipboard API for copy functionality
- CSS Grid and Flexbox for layout

## Future Enhancements

Potential improvements for the configurator:

- [ ] Live preview of theme appearance
- [ ] Advanced customization options (colors, sizes)
- [ ] Export complete theme package as ZIP
- [ ] Import existing userChrome.css to detect modules
- [ ] Theme presets (minimal, full-featured, etc.)
- [ ] Dark/light theme preview toggle

## Resources

- [Astro Documentation](https://docs.astro.build)
- [Main Project README](../README.md)
- [Firefox CSS Documentation](https://searchfox.org/)
