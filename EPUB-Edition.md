# Epub

## Requirements
For development & deployment:
* pandoc 2.7.3


## Set up
Run `npm install` to install dependencies.

## Generating Latex Files
Run `npm start epub`.
Latex files will be in the latex folder.

## Generating EPUB using `pandoc`
Run `pandoc sicpjs.tex --listings -o sicp.epub --toc --epub-chapter-level=3 --number-sections --css ../css/sicp.css --epub-cover-image=../rails/public/chapters/coverpage.png` in the latex folder to generate epub
The generated EPUB file will be in `latex/sicp.epub`.
Alternatively, run `make epub` in the root folder to automate the process