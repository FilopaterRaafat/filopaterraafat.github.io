# Portfolio — Filopater Raafat

A single-page portfolio built with plain HTML and CSS. No frameworks, no build step.

## Files

```
index.html      the page
styles.css      all styles
images/         project screenshots (JPEG, optimised)
```

## Publish it on GitHub Pages

1. Create a new **public** repository on GitHub.
   - Name it `filopaterraafat.github.io` if you want the short address `https://filopaterraafat.github.io`.
   - Any other name works too: the page will be at `https://filopaterraafat.github.io/<repo-name>/`.
2. Upload `index.html`, `styles.css` and the `images` folder to the **root** of the repository
   (drag and drop onto the repo page works, or use git).
3. In the repository: **Settings → Pages**.
4. Under *Build and deployment*, set **Source** to `Deploy from a branch`, **Branch** to `main`
   and folder to `/ (root)`. Save.
5. Wait a minute or two, then open the address GitHub shows at the top of that page.

`index.html` must stay at the root next to `styles.css` and `images/`, otherwise the styles and
screenshots will not load.

## Editing

- Text lives in `index.html`; colours and spacing are the variables at the top of `styles.css`.
- To swap a screenshot, replace the file in `images/` and keep the same file name (or update the
  `src` in `index.html`). Keep images around 1440px wide and under ~300 KB.
- Links to the three projects and to LinkedIn/GitHub are in the project cards and the contact section.

## Notes

- The page uses only system fonts, so it loads with no external requests.
- All links open in a new tab (`target="_blank"` with `rel="noopener noreferrer"`).
- The site works offline when opened directly from the file system, except for the external links.
