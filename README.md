# Damianos Michaelides: personal website (Quarto)

## Run it locally
1. Open the folder in RStudio (File → Open Project, or just open `index.qmd`).
2. In the Terminal tab run `quarto preview`, which opens the site in your browser and refreshes as you edit.

## Things to fill in (search the project for `TODO`)
- `_quarto.yml`: your GitHub username, LinkedIn URL and `site-url`.
- `index.qmd`: your photo. Save it as `images/profile.jpg` and follow the comment above the photo line.
- `files/Damianos_Michaelides_CV_short.pdf` and `files/Damianos_Michaelides_CV_full.pdf`: replace them with updated CVs under the same names.
- `contact.qmd`: your other emails and your LinkedIn link.
- `data/talks.yml`: your talks, posters and conferences attended (kind: Talk / Poster / Attended).
- `software.qmd`: the ccLR Shiny app link.
- Projects: drafts are kept in `_drafts/` (ignored by Quarto) for when you add a projects section.

## Everyday updates
- **New paper:** copy a block in `data/publications.yml`. Your name is bolded automatically.
- **New talk/poster:** copy a block in `data/talks.yml`. You can put slide or poster PDFs in `files/`.
- **Colours/fonts:** `styles/light.scss` (`$teal`, `$sand`) and `styles/site.css`.

## Publish free on GitHub Pages
1. Create a GitHub repo, e.g. `YOUR-USERNAME.github.io`, which gives you the root URL `https://YOUR-USERNAME.github.io`.
2. Push this folder to it (RStudio Git tab, or GitHub Desktop).
3. In the RStudio Terminal run: `quarto publish gh-pages`
4. On GitHub, go to Settings → Pages and make sure the source is the `gh-pages` branch.

To update the live site later, edit the files and run `quarto publish gh-pages` again.
Custom domain (optional): buy one (e.g. damianosmichaelides.com), add it under Settings → Pages, and update `site-url`.
