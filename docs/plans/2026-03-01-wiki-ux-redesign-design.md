# Wiki UX Redesign Design

**Date:** 2026-03-01
**Status:** Approved

## Goal

Transform the GitHub wiki from 3 files (empty Home, 2 monolithic pages) into a well-structured, screenshot-rich, navigable documentation site serving both hobbyists and power users.

## Approach

Enhanced GitHub Wiki (Approach 1): sidebar navigation, 5-7 category pages, screenshots via raw GitHub URLs, proper Home landing page.

## Audience

Both 3D printing hobbyists (easy onboarding) and power users (deep technical docs). Clear progression from simple to advanced.

## Page Structure

```
_Sidebar.md              Persistent navigation
_Footer.md               Consistent footer with key links
Home.md                  Landing: hero image, overview, section links
Getting-Started.md       Quick onboarding: load file, firmware, first look
Viewing-&-Navigation.md  3D view, camera, layers, simulation, measure
Modification-Tools.md    Pause, filament, Z-offset, eject, custom, recovery
Analysis.md              Thermal/structural/motion, overlays, warp view
Advanced-Features.md     Hole detection, edit mode, material profiles
Reference.md             Shortcuts, slicers, firmware, G-code commands
Analysis-Theory.md       Deep technical doc (existing, cleaned up)
```

## Navigation

### Sidebar (_Sidebar.md)

- Title link to Home
- Grouped sections: Getting Started, User Guide (3 pages), Reference (2 pages)
- Bottom links to live app and GitHub repo

### Footer (_Footer.md)

- Horizontal links: Home, Getting Started, User Guide, Reference, Try it Live

### Page-level navigation

- Next/Previous links at bottom of each content page
- Follows reading order: Getting Started → Viewing → Modifications → Analysis → Advanced → Reference

## Screenshot Strategy

Screenshots referenced via raw GitHub URLs from main repo:
`https://raw.githubusercontent.com/little-did-i-know/Gcode/master/screenshots/XX-name.png`

### Mapping

| Page | Screenshots |
|------|------------|
| Home | 03-visual-view (hero), 22-analysis-overlay, 23-warp-view, 10-hole-detection |
| Getting Started | 01-empty-state, 02-code-view, 03-visual-view |
| Viewing & Navigation | 03-visual-view, 17-motion-legend, 16-playback |
| Modification Tools | 04-modification-added, 05-visual-with-mod, 06-filament-tab, 07-zoffset-tab, 18-recovery-tab, 19-eject-tab |
| Analysis | 22-analysis-overlay, 23-warp-view |
| Advanced Features | 10-hole-detection, 21-edit-mode |
| Reference | 09-shortcuts, 12-reference-tab, 13-reference-search |

## Content Per Page

### Home.md
- Title + one-line description
- Hero screenshot (3D visual view)
- Prominent "Try it live" link
- Feature highlights (3-4 key features with screenshots, 1-2 lines each)
- Quick links to each wiki page with brief descriptions
- Supported slicers/browsers

### Getting-Started.md (~3-4 screenfuls)
- Open/load a file (empty state → loaded)
- Firmware selection
- Code vs Visual view toggle
- 3-panel layout overview

### Viewing-&-Navigation.md (~5-6 screenfuls)
- 3D viewer controls (mouse + touch)
- Layer slider and cross-section
- Motion legend and colors
- Measure tool
- Print simulation
- Theme toggle

### Modification-Tools.md (~6-8 screenfuls)
- Modification workflow overview (add → preview → export)
- Each tool in subsection with screenshot: Pause, Filament Change, Z-Offset, Eject, Custom G-code, Recovery
- Export instructions

### Analysis.md (~5-6 screenfuls)
- Running analysis (depth levels)
- Reading findings
- Overlay modes (12 heatmaps)
- Warp view
- Link to Analysis Theory

### Advanced-Features.md (~4-5 screenfuls)
- Hole detection workflow
- Edit mode
- Material profiles

### Reference.md (compact reference format)
- Keyboard shortcuts table
- Supported slicers table
- Firmware profiles table
- G-code command reference summary
- Browser requirements

### Analysis-Theory.md (existing, cleaned up)
- Add intro paragraph
- Improve section headers
- Keep all math/formulas intact
