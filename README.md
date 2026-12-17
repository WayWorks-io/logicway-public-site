# logicway-public-site

The pre-release landing page for LogicWay, served by GitHub Pages at <https://www.logicway.io/>. Plain HTML, one stylesheet and one
small script, with no build step.

| Path | What it is |
|---|---|
| `index.html` | LogicWay |
| `assets/site.css` | Colours, type and layout, light and dark |
| `assets/theme.js` | The light and dark switch; without it the page follows the system setting |
| `assets/fonts/` | Inter, self-hosted under the SIL Open Font License (`OFL.txt`) |
| `assets/icons/`, `favicon.ico` | The LogicWay icon |
| `CNAME` | The domain GitHub Pages serves the site at |
| `.nojekyll` | Tells GitHub Pages to serve the files as they are |

Preview locally: `python3 -m http.server 8000`, then open <http://localhost:8000/>.
