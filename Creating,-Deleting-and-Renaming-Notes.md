## Creating new notes

To create a new note, run the command

```
python manage.py newnote note_name
```

`note_name` should contain no spaces. We recommend using all lower case and using underscored. For example, to create a note titled 'Key Ideas in Linear Algebra' you can run

```
python manage.py newnote key_ideas_in_linear_algebra
```

This will create the file `/notes/slipbox/key_ideas_in_linear_algebra`, and the tag for [referencing this note](https://github.com/alfredholmes/LaTeX-Zettel/wiki/Referencing-Other-Notes) will be `KeyIdeasInLinearAlgebra`. If you want to specify the reference then you can pass the reference as a second argument. For example

```
python manage.py newnote key_ideas_in_linear_algebra KeyIdeasInLA
```
would set the reference to `KeyIdeasInLA` instead. 

## Deleting Notes

To delete a note, run (for example)

```
python manage.py remove_note key_ideas_linear_algebra
```


## Renaming Notes

If you have already made the note and want to change the file name or the reference then you can run

```
python manage.py rename_file key_ideas_in_linear_algebra some_ideas_in_linear_algebra
```
to rename the file to some_ideas_in_linear_algebra and

```
python manage.py rename_reference KeyIdeasInLinearAlgebra KeyIdeasInLA
```
to rename the reference.

There is also the command

```
python manage.py rename_recent k
```
which gives you a prompt to rename the file and reference of the kth most recently edited note file. By default, k = 1 so doesn't need to be passed. To see a list of the recently edited files you can run

```
python manage.py list_recent_files n
```
to list the n most recently edited files. `n` is optional and by default `n = 10`.