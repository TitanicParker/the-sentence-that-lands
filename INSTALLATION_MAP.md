# Installation Map

Use this file when unpacking the starter ZIP into the repository.

## Place files here

```text
index.html                         -> /index.html
teleprompter.html                  -> /teleprompter.html
practice.html                      -> /practice.html
slides/deck.html                   -> /slides/deck.html
slides/deck.pptx                   -> /slides/deck.pptx
handbook/index.html                -> /handbook/index.html
handbook/handbook.pdf              -> /handbook/handbook.pdf
assets/css/site.css                -> /assets/css/site.css
assets/js/site.js                  -> /assets/js/site.js
assets/images/*                    -> /assets/images/
source/script.md                   -> /source/script.md
source/slides.md                   -> /source/slides.md
source/handbook.md                 -> /source/handbook.md
source/notes.md                    -> /source/notes.md
```

## Working rule

The source files are the master files.

- Edit `source/script.md` first, then regenerate or revise `teleprompter.html`.
- Edit `source/slides.md` first, then regenerate or revise `slides/deck.html` and export `slides/deck.pptx`.
- Edit `source/handbook.md` first, then regenerate or revise `handbook/index.html` and export `handbook/handbook.pdf`.

Do not make PowerPoint the master file. Treat it as an export.

## Rehearsal workflow

```text
write script -> rehearse -> mark weak moments -> revise slides -> revise handbook -> rehearse again
```
