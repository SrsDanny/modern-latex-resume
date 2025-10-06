# Resume Template

A LaTeX-based resume template featuring a clean, modern layout.

## Structure

The resume is organized into modular sections located in `src/sections/`:

- **header.tex** – Name, title, and contact information
- **experience.tex** – Professional experience entries
- **skills.tex** – Languages, frameworks, tools
- **education.tex** – Academic background
- **languages.tex** – Spoken or written languages

Reusable formatting commands are stored in:

- **commands/sectionheader.tex** – Section header formatting
- **commands/entry.tex** – Custom `\entry` command for rendering bullet-point achievements 

The main document:

- **src/resume.tex** – Imports all components to produce the final PDF

## Build Process

The template includes a GitHub Actions workflow for automated PDF generation.

### Workflow: `.github/workflows/build-pdf.yml`

The included GitHub Actions workflow automates building the resume PDF on every push.  
It checks out the repository, compiles the LaTeX source into a PDF, and stores the PDF as a build artifact.  
When the push is a tagged commit, the workflow instead publishes the PDF as part of a GitHub release.
