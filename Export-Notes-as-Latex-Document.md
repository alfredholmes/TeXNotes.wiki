One of the benefits of the Zettelkasten method is that by following links in your notes you can very quickly produce drafts of papers. The default note template `/template/note.tex` contains tags that allows the LaTeX package `catchfilebetweentags` to pull out the main body of the LaTeX code in each atomic note using the [`\ExecuteMetaData`](https://ctan.math.illinois.edu/macros/latex/contrib/catchfilebetweentags/catchfilebetweentags.pdf) command. The `\transclude` command in LaTeX Zettel implements this.

## Projects

The command `python manage.py newproject` creates a new project in the folder `projects/`. These are intended to be full LaTeX documents that combine a collection of notes, along with additional detail. The template is setup such that all hyperlinks defined in notes will work in the project tex file, provided the note is included. If you have a note in `example_note.tex` then this can be included in the project document by writing

```
 \transclude{example_note}
```

To include only part of a note, then in the note file add some tags

```
text not to be included

%<*example_tag>

Section of the note to include

%</example_tag>

text not to be included

```

Then in the project tex file, calling

```
    \transclude[example_tag]{example_note}
```

will only copy the section of the note between the tags.

## Export projects into standalone tex files

You may want to produce a tex file where instead of `\transclude` calls the contents of the notes is directly copied. This can be done automatically using the command
```
python manage.py export_project my_project
```