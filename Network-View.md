
![Screenshot from 2023-06-24 13-56-37](https://github.com/alfredholmes/LaTeX-Zettel/assets/10376110/30dfbb22-3a5b-4982-8fcd-c5edad9070af)

There is currently a basic network view implementation. The script uses python's `tk` library. To see a network of your notes, first run
```
python manage.py synchronize
```

This parses all the note files in the `/notes/slipbox` folder and records all the links between them, and saves this to the `/slipbox.db` file.

To view the network, run
```
python network.py
```

If you change your notes then to update the network rerun `synchronize` and `python network.py`.
