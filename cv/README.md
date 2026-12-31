# CV (LaTeX source)

`CV.tex` is the source of the CV served at `public/CV.pdf` (linked from the About page via `profile.cvUrl`).

Build and publish:

```bash
cd cv
latexmk -pdf CV.tex
cp CV.pdf ../public/CV.pdf
```

Needs TeX Live with `fontawesome5`, `enumitem`, `titlesec` and `lmodern`.
Keep the CV to two pages, and keep it in step with `public/data.json` (journey, publications, competitions).
