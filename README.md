# CLI Persistent Student Database

I built this while working on [MIRA](https://github.com/jeremy341/MIRA-AI). I could read the Python, but I still kept looking up basic syntax. A small command-line app was a way to practice dictionaries, input and JSON file I/O without a framework.

## Try it

From the repository root, with Python 3 and no extra packages:

```sh
python src/student_db.py
```

Choose `1` to add a sample student, `2` to view all entries and `3` to save and quit. Run the command again from the same directory to reload the entries from `Student.json`.

Age and grade are integers. Names are the keys, so adding the same name replaces that record. The script saves only when you quit through the menu. It's a local learning project: use made-up records, since the JSON file is plain text and there's no access control.

[MIT license](LICENSE).
