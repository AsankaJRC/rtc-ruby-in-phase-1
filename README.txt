Realtime Conveyancer – Ruby Enabled Phase 1 prototype (static website)

How to open
- Easiest: double-click index.html. It opens the Login screen in your browser and works offline.
- To share online: upload this whole folder to any static host (for example Netlify, GitHub Pages, Azure Static Web Apps or an S3 bucket). index.html (the Login screen) is the home page.

What's inside
- index.html ............ the Login screen (entry point)
- *.dc.html ............. the 17 prototype screens (links between them work)
- support.js ............ the runtime that makes the screens interactive
- assets/ ............... images (Ruby, logos)
- fonts/ ................ Source Sans 3, bundled so no internet is needed

Notes
- Keep all files together in this folder; the screens load support.js, assets/ and fonts/ by relative path.
- Data is sample data and resets when a page reloads.
