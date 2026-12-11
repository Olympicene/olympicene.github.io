# olympicene.github.io

Personal website and blog of Kevin Cordero, hosted at [olympicene.dev](https://olympicene.dev). Built with [Astro](https://astro.build) and deployed to GitHub Pages.

Posts, projects, and assorted thoughts on software, homelabbing, and whatever else I'm thinking of. My resume also lives here as a [LaTeX source](public/resume/resume.tex) compiled to PDF.

## Requirements

- Node.js 20+
- [pdflatex](https://www.tug.org/texlive/) — optional, used to compile the resume PDF before `dev`/`build` (skipped with a warning if not installed). In CI the resume is compiled via [xu-cheng/latex-action](https://github.com/xu-cheng/latex-action) instead.

## Commands

| Command         | Action                                      |
| :-------------- | :------------------------------------------ |
| `npm install`   | Installs dependencies                       |
| `npm run dev`   | Starts local dev server at `localhost:4321` |
| `npm run build` | Build the production site to `./dist/`      |
