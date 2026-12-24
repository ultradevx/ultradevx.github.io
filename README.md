# ultradevx.github.io

The home page of Mohammed Khalid, at https://ultradevx.github.io/. It links to two projects:

- [Portfolio](https://ultradevx.github.io/portfolio/), from [ultradevx/portfolio](https://github.com/ultradevx/portfolio)
- [Oopsdex](https://ultradevx.github.io/oopsdex/), from [ultradevx/oopsdex](https://github.com/ultradevx/oopsdex)

It is plain HTML and CSS, without a framework or a build step.

## Files

| File | What it is |
| --- | --- |
| `index.html` | The home page |
| `404.html` | The page for a wrong address |
| `style.css` | The style of both pages. The colors come from the portfolio |
| `icon.svg`, `share.png` | The browser tab icon, and the picture shown when someone shares the link |
| `fonts/` | The Archivo font and its license |
| `.github/workflows/check.yml` | Checks the HTML and the links on every pull request |
| `.nojekyll` | Tells GitHub Pages to publish the files as they are |

## Run it

```sh
python3 -m http.server
```

Then open `localhost:8000` in a browser.

## Publish

GitHub Pages publishes the `master` branch after every merge.
