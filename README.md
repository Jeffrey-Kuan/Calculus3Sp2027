# Calculus 3 (Spring 2027)

The MOOCULUS Calculus 3 textbook, built with the new Ximera `tex4npm` build and published to GitHub Pages.

- **Course file:** `calculus3.tex` lists every lesson in order.
- **Source:** the lesson files come from [XimeraProject/calculus](https://github.com/XimeraProject/calculus) at commit `c7eb8f4`. Only the files `calculus3.tex` uses are included.
- **What changed:** each figure now has alternative text, written with `\xmalt{...}` after the figure. The alt texts are a draft and still need review.
- **Build setup:** the workflow, scripts and package files come from the `xloud` branch of [XimeraProject/ximeraFirstSteps](https://github.com/XimeraProject/ximeraFirstSteps).

## Building

Every push to the `xloud` branch runs `.github/workflows/deploy.yml`, which builds the site and publishes it to GitHub Pages. To build locally inside the Dev Container, run `./xmScripts/xmlatex2 --install-deps`; the site is written to `dist/`.

## License

The textbook content is licensed under the Creative Commons Attribution-NonCommercial-ShareAlike 4.0 International License; see `LICENSE.md`.
