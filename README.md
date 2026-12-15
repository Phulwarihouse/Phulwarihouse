# The Phulwari House: curiosity shop

The website of The Phulwari House, an independent creative studio in Bhopal.

The home page is an antique curiosity cabinet. Each object in it opens a page:

| No. | Object | Page |
| --- | --- | --- |
| 01 | Ink bottle | Communication design |
| 02 | Gift box | Events and bespoke experiences |
| 03 | Drawer | Selected work |
| 04 | Bell jar | The studio |
| 05 | Seed packet | Process |
| 06 | Letter bundle | Contact |
| 07 | Postcards | Journal |
| 08 | Candle | Night mode |

## Files

- `index.html`: the whole site, including its styles and scripts.
- `img/`: images used by the site.
- `media/`: the opening door video.
- `fonts/`: web fonts.
- `src/`: the original, uncut versions of the images.

## Running it

The site is a single static page with no build step. Serve the folder with any static server, for example:

```bash
python3 -m http.server
```

Then open http://localhost:8000. If you open `index.html` straight from disk, the browser blocks the fonts from loading.

## Ownership

The design, illustrations and code in this repository are proprietary to The Phulwari House and are not licensed for reuse. See [LICENSE](LICENSE).
