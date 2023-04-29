## How To Render Notes

To render a note, simply compile the `.tex`. The relative paths in the imports of the `.tex` files are set up so that running

`pdflatex ../notes/slipbox/note_name.tex`

from the directory `/pdf`, for example, will render the note. If a note references another note then to get working hyperlinks, you will need to first render the note that is referenced. This may mean that you have to render some notes more than once to get all the links to work. This is similar to needing to run `pdflatex` twice to get the correct references in a normal `.tex` document.

The `manage.py` command contains the commands `renderallpdf` and `renderallhtml` which will render all the note files. If you have a lot of notes then this could take some time. These scripts render each note and then render them all again to get working hyperlinks.

The plan for the future is to use the database to track which notes need to be rendered to get correct hyperlinks, to make the process of rendering notes more efficient.