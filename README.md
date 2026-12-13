# Wavebi

![Wavebi demo](https://raw.githubusercontent.com/thedasdude/wavebi/main/wavebi-demo.gif)

## Getting started
 
Wavebi runs in the browser. There is nothing to install: it is a single page.
 
### Open it
 
* Live app: https://thedasdude.github.io/wavebi/
* Or download this repository and open `index.html` in Chrome, Edge, Firefox, or Safari. Wavebi needs an internet connection for its fonts and for PDF import, which loads its PDF reader on demand. Everything else works offline.
 
The first time you open it, Wavebi loads a sample project: a three-floor office with a passive DAS carrying LTE 1900 and LTE 700. Look around it before starting your own. You can reopen it later from **File → Open the sample project**.
 
### Your first design
 
1. **Start a project.** **File → New project**, then give it a name and choose feet or meters. You can switch units later in the top right corner.
2. **Bring in the floor plan.** **File → Import floor plan (PDF or image)…**. For a PDF, pick the page and its drawing scale. For an image, click **Set scale from two points** in Properties and click two points a known distance apart.
3. **Add walls.** Draw them with the wall tool (**W**) or by room (**R**), or let Wavebi read them: **Automate → Detect walls from the floor plan…**. Detected walls arrive selected so you can check them against the plan.
4. **Add floors.** Use **+** above the floor list on the left of the plan to add a floor above the top one. Each floor gets its own plan, walls, and equipment.
5. **Choose the systems.** On the **Systems** tab, add each band you are designing for and set its coverage target.
6. **Place equipment.** Pick a part in the library on the left and click the plan to place it. Start with a signal source (or a donor antenna and a booster for an off-air system), then add antennas, splitters, and couplers. **Automate → Place antennas for a coverage target…** can place the antennas for you.
7. **Cable it.** Use the cable tool (**C**) and click from port to port. To run a riser, click the first device, change the floor with **Page Up** or **Page Down**, then click the second device. **Automate → Cable this floor's antennas…** builds a splitter tree for you.
8. **Check the design.** The **Issues** tab lists open ports, unfed antennas, overdriven parts, and booster problems. The **Schematic** tab shows the network as a diagram.
9. **Read the coverage.** The **Map** tab switches between signal strength, SINR, data rate, best server, overlap, compliance, and macro dominance. Maps update as you move antennas.
10. **Save and share.** **File → Save project** writes a `.wavebi.json` file. **File → Export report (HTML)**, **Export equipment list (CSV)** and **Export this sheet as PNG** produce the documents. The **Reports** tab shows the same tables on screen.
Your browser also keeps a draft of the open project, so closing the tab does not lose work. The draft is no substitute for saving: it lives in that one browser only.
 
### Keyboard shortcuts
 
| Key | Action |
|---|---|
| V | Select |
| H, or hold Space | Pan |
| W | Draw walls |
| R | Draw a room |
| Z | Draw a coverage or excluded area |
| C | Cable |
| M | Measure |
| L | Show or hide labels |
| F or 0 | Fit the floor |
| + / − | Zoom |
| Page Up / Page Down | Floor above / below |
| Enter | Finish the wall, room or area being drawn |
| Esc | Cancel the current action |
| Delete | Delete the selection |
| Ctrl+D | Duplicate the selection |
| Ctrl+Z / Ctrl+Shift+Z or Ctrl+Y | Undo / redo |
| Ctrl+S | Save the project |
 
### Before you rely on a design
 
The parts library, wall losses, and prices are typical values for generic parts, not datasheet figures. Edit them under **Edit library** at the bottom of the parts panel before using a design for a bid or a build.
 
### Building from source
 
You need Node.js 18 or later. The page is assembled from `src/`, with no framework and no bundler.
 
```sh
node build.js    # writes dist/index.html
```
 
Edit the files in `src/core` (engine, no DOM) and `src/ui` (interface), then rebuild and reload the page.
 
Tests:
 
```sh
node test/core.test.js     # engine checks against hand calculations
node test/core2.test.js    # active DAS, boosters, validation, large-floor timing
```
 
The browser tests in `test/` (`smoke.js`, `interact.js`, `flows.js`, `walls.js` and others) drive the built page in Chrome. They need Playwright installed and Chrome available:
 
```sh
npm install playwright
node test/smoke.js
```
 
## Tech stack
 
- **Front end:** plain JavaScript, HTML, and CSS, with no framework. The plan, schematic, and 3D views are drawn with the browser's 2D canvas; there is no WebGL.
- **Build:** A short Node script (`build.js`) joins the source files into one self-contained `dist/index.html` of about 350 KB. There is no bundler and no transpiler.
- **Code layout:** `src/core` is the engine: parts catalog, project model, link budget, propagation, wall detection, automation, and report tables. It has no browser dependencies, so it can run in Node or sit behind a different front end. `src/ui` is the interface.
- **External libraries:** pdf.js 3.11, loaded from a CDN only when a PDF plan is imported. Fonts are Sofia Sans Semi Condensed and Sofia Sans Condensed from Google Fonts.
- **Data:** Projects are saved as `.wavebi.json` files, and the browser keeps a draft of the open project in IndexedDB. There is no server, database, or user account.
- **Hosting:** any static host. The page needs nothing but a browser.
- **Tests:** engine results are checked in Node against hand calculations; the interface is driven in headless Chrome with Playwright.
## Status
 
Working v1 prototype.
 
**Works and tested**
 
- Multi-floor plans from PDF or image, with walls drawn by hand or detected from the plan
- Passive DAS, active DAS, off-air systems (separate donor antenna and booster), small cells and Wi-Fi
- Downlink link budgets and network validation
- COST 231 coverage maps: signal strength, SINR, data rate, best server, overlap, compliance and macro dominance
- Automatic antenna placement and cabling
- Reports, equipment lists and sheet exports
**Not yet proven on real work**
 
- Not used on a live project or compared with measured data
- Wall detection tested only on a synthetic plan
- Parts, wall losses and prices are typical values, not datasheet figures
**Not built yet**
 
- Uplink budgets and maps
- Donor-to-server antenna isolation check (booster oscillation margin)
- Walk-test import and model calibration
- Vendor parts catalogs
- MIMO, capacity and traffic
- Ray-tracing propagation
- CAD (DWG/DXF) plan import
Wavebi is suitable for demos, training, and early-stage layouts. It is not yet suitable for bid or construction designs.
 

## Author

Built by Victor, [The DAS Dude](https://thedasdude.com). I'm a product manager with about 25 years in DAS and cellular networks.

## License

All rights reserved
