# logicway-public-site

The pre-release landing pages for LogicWay and WayWorks, served by GitHub Pages. Plain HTML and one stylesheet, with no
build step and no scripts.

| Path | What it is |
|---|---|
| `index.html` | LogicWay |
| `wayworks.html` | About WayWorks, the company |
| `assets/site.css` | Colours, type and layout for both pages, light and dark |
| `assets/fonts/` | Inter, self-hosted under the SIL Open Font License (`OFL.txt`) |
| `assets/icons/`, `favicon.ico` | The LogicWay icon |
| `.nojekyll` | Tells GitHub Pages to serve the files as they are |

Preview locally: `python3 -m http.server 8000`, then open <http://localhost:8000/>.
