# Software Testing Course Presentation

Starter project for creating and maintaining a Software Testing course PowerPoint deck.

## Project structure

- `slides/software-testing-course.md` - source slides in Markdown
- `dist/` - generated output files (`.pptx`, `.pdf`, `.html`)
- `package.json` - build scripts and tool dependencies

## Prerequisites

- Node.js 18+ (recommended)
- npm

## Quick start

```bash
npm install
npm run build:pptx
```

The generated PowerPoint will be available at:

`dist/software-testing-course.pptx`

## Additional exports

```bash
npm run build:pdf
npm run build:html
```

## Customize

Edit `slides/software-testing-course.md` to update topics, examples, diagrams, and assignments.
