# 🍇 Terroir — Interactive Winemaking Simulator

[**Open Terroir**](https://swetlana-ai.github.io/terroir-vineyard/)

![Terroir preview](https://raw.githubusercontent.com/Swetlana-AI/Swetlana-AI/main/previews/terroir.png)

**Explore the science of wine, from vineyard to glass.**

Terroir is a free, browser-based winemaking simulator and educational wine game. Experiment with grape varieties, climate, rainfall, harvest timing, fermentation and maturation, and discover how each decision influences wine color, acidity, sweetness, tannins, body and aromas.

Designed as an interactive vineyard laboratory, Terroir makes wine education, viticulture and enology accessible through hands-on experimentation. No wine knowledge required.

## Features

- **Seven grape varieties:** Riesling, Chardonnay, Sauvignon Blanc, Pinot Noir, Cabernet Sauvignon, Syrah and Grenache.
- **Interactive vineyard:** explore cool, temperate and warm climates, water stress and wet harvest conditions.
- **Wine production simulator:** experiment with harvest timing, grape skin contact, fermentation temperature and residual sweetness.
- **Cellar techniques:** compare stainless steel, used oak and new oak, malolactic conversion, and tank- or bottle-method sparkling wine.
- **Live tasting profile:** visualize color, acidity, sweetness, tannins, body, estimated alcohol content and aromatic notes.
- **Multiple wine styles:** create red, white, rosé, orange (amber), blanc de noirs, sparkling and sweet wines.
- **Personal wine cellar:** name, save, reload and compare your virtual vintages. Collections persist locally when browser storage is available.
- **Self-contained HTML:** no dependencies, API keys, backend or installation required.

## From vineyard to bottle

| Stage | Experiment with | Discover |
| --- | --- | --- |
| Vineyard | Grape variety, climate, water conditions | How growing conditions influence ripeness and flavor |
| Harvest | Early, balanced or late picking | The relationship between sugar and acidity |
| Extraction | Grape skin contact | How color and tannins develop |
| Fermentation | Temperature and residual sweetness | How yeast transforms grape sugar into alcohol and carbon dioxide |
| Maturation | Oak, steel, malolactic conversion, sparkling methods | How cellar techniques shape texture and aroma |
| Bottling | Name and save your vintage | Compare different winemaking decisions |

## Try these experiments

1. **One grape, three wines:** use Pinot Noir with different skin contact settings to create a pale wine, rosé and red wine.
2. **Cool versus warm climate:** compare the same grape under different growing conditions to explore changes in acidity and potential alcohol.
3. **Early versus late harvest:** discover how grape ripeness affects the balance of a wine.
4. **Oak versus stainless steel:** compare Chardonnay matured in different vessels.
5. **Dry versus sweet Riesling:** explore the relationship between residual sweetness, body and estimated alcohol content.

## Getting started

Download or clone this repository and open `index.html` in a modern web browser.

You can also serve the project locally using Python:

```bash
python3 -m http.server 8000
```

Then visit [http://localhost:8000/index.html](http://localhost:8000/index.html).

### Deploy with GitHub Pages

1. Upload `index.html` to the root of your GitHub repository.
2. Go to **Settings → Pages** and enable deployment from your main branch.
3. Open the published GitHub Pages URL.

## Technology

Terroir is built with vanilla HTML, CSS and JavaScript. Inline SVG provides the vineyard and wine glass illustrations, while browser `localStorage` stores saved vintages on the user's device. The simulator runs without external runtime dependencies and can be used offline.

## Educational model and limitations

Terroir uses simplified, rule-based relationships inspired by established wine science. Its sensory scores and estimated alcohol content are illustrative, not laboratory measurements or validated predictions. Real wines depend on many additional factors, including soil, grape health, water timing, yeast, fermentation kinetics and aging conditions.

The simulator is intended for wine education and virtual experimentation, not as a practical winemaking recipe or a guide to alcohol production.

Further reading: [WSET — Understanding acidity in wine](https://www.wsetglobal.com/news-insights/insight-opinion/understanding-acidity-in-wine/).

## Future directions

- Soil, altitude and regional terroir simulation
- Dynamic weather events and seasonal vineyard development
- Animated fermentation and aging processes
- Blind tasting and reverse-engineering wine profiles
- Wine challenges and custom bottle label design
- Historical and regional winemaking techniques

## Contributing

Ideas, corrections to the educational model, accessibility improvements and new grape varieties are welcome through GitHub issues and pull requests.

---

*From a season of rain to a glass of wine.*
