# LLM Note Pages

Static study site for mathematical notes, code, inline SVG diagrams, and Colab notebooks. Built with [Quarto](https://quarto.org) and published on GitHub Pages.

This folder currently sits inside the career-ops checkout. Publish it from its **own public repository** (`shreydevep/LLMNotePages` is the path the Colab badge expects). A nested folder cannot be a GitHub Pages site, and Colab can only open notebooks from a public repo.

## Stack

- Quarto Markdown (`.qmd`) for notes
- MathJax for LaTeX
- Custom inline SVG diagrams (and optional Mermaid) for architecture and process figures
- Standard-library Python in `.ipynb`, opened in Colab via a badge
- GitHub Actions workflow in `.github/workflows/publish.yml`

## Local preview

Install Quarto, then from this directory:

```bash
quarto preview
```

`quarto` is not required to edit the notes. It is required to render the site.

## Publish

1. Create a public repo `LLMNotePages` and push this directory as its root (not as a subfolder of career-ops).
2. In the repo settings, set Pages source to **GitHub Actions**.
3. Push to `main`. The workflow renders the site to `https://shreydevep.github.io/LLMNotePages/`.

If the GitHub owner or repo name differs, update `site-url` and `repo-url` in `_quarto.yml` and the Colab URL in `notes/lecture-02-large-language-models.qmd`.

## Notes

| Page | Source |
| --- | --- |
| [Lecture 2 — Large Language Models](notes/lecture-02-large-language-models.qmd) | [Stanford CME295, Autumn 2026, Lecture 2](https://www.youtube.com/watch?v=GaIeu3npx04) |
| [Decoder-Only Language Models](notes/decoder-only.qmd) | GPT-1/2/3, LLaMA, BERT, T5, and related primary papers |
| [Cross-Entropy Loss](notes/cross-entropy.qmd) | Shannon (1948), Kullback & Leibler (1951), Goodfellow et al. (2016), Bishop (2006), Szegedy et al. (2016) |

These notes are an independent summary. They are not a transcript, not the course slides, and not affiliated with Stanford.
