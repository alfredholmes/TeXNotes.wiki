Markdown can be used to write TeXNotes notes. 

### Creating new markdown notes
The function `manage.py newnote_md note_name` can be used to create a new markdown note. Running this would create a note with filename `new_note.md` in the folder `notes/md`

### Rendering Markdown Notes as LaTeX
To render a markdown note, it first needs to be converted to a LaTeX document and then rendered. At the moment this is implemented by preprocessing the links in the markdown file and then using pandoc to convert the document to LaTeX. We use a custom LaTeX template and lua filter to get the conversion working. The conversion can be done by running

`python manage.py sync_md`

This function looks through any markdown files in `notes/md` and converts any documents that were edited after the corresponding .tex file in `notes/slipbox` was edited. At the moment the conversion supports only the following syntax

#### Markdown Syntax

Theorem environments are denoted using level 3 headings. For example
```markdown
### Theorem
This is a theorem

This is some text.
```
will be converted to 
```latex
\begin{thm} \label{theorem:1}
This is a theorem
\end{thm}

This is some text
```
And the theorem environments can be named and labeled. For example
```markdown
### Definition (Named Definition) {#label}
Example definition
```
will be converted to

```latex
\begin{definition}[Named Definition] \label{definition:label}
Example definition
\end{definition}
```
Proof environments can be indicated using italics. For example,
```markdown
_Proof_
Paragraph 1 of proof.

Second paragraph of proof.
_Q.E.D_
```
will give
```latex
\begin{proof}
Paragraph 1 of proof.

Second paragraph of proof.
\end{proof}
```

The obsidian wiki link syntax is assumed. At the moment there aren't any configuration options built into TeXNotes and so to change this behavior would require rewriting parts of the filter and the helper scripts.

Once `sync_md` has been run, the LaTeX documents can be compiled [[as usual|Compiling-Notes]]
### Importing Markdown Notes
You can also copy and paste markdown notes into texnotes. `sync_md` will handle importing the notes into the TeXNotes slipbox.
