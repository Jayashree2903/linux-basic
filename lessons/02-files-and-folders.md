# Lesson 2: Files and Folders

## Goal
Create, copy, move, rename and delete files and folders safely.

## Commands
| Command | What it does |
|---|---|
| `mkdir name` | Create a folder |
| `touch name.txt` | Create an empty file |
| `cp a.txt b.txt` | Copy a file |
| `mv a.txt docs/` | Move a file into a folder |
| `mv old.txt new.txt` | Rename a file |
| `rm file.txt` | Delete a file |
| `rm -i file.txt` | Delete a file, asking first |
| `rm -r folder` | Delete a folder and everything in it |

## Warning
Linux has no recycle bin. Deleted files cannot be recovered, so always check the name before you press Enter.

## Example
```bash
cd ~
mkdir practice
cd practice
touch a.txt b.txt
cp a.txt c.txt
mv b.txt notes.txt
mkdir backup
mv c.txt backup/
ls -R
```

## Try it
1. In your home folder, create a folder called `practice`.
2. Inside it, create three folders: `docs`, `images`, `data`.
3. Create one file in each folder using `touch`.
4. Copy one of the files and give the copy a new name.
5. Use `ls -R` to check your structure.
6. Delete the whole `practice` folder.

## Check yourself
1. How do you rename a file?
2. What is the difference between `rm` and `rm -r`?
3. What does `ls -R` show?
4. Why use `rm -i`?

<details>
<summary>Answers</summary>

1. With `mv`, for example `mv old.txt new.txt`.
2. `rm` deletes files. `rm -r` also deletes folders and their contents.
3. All files and folders, including those inside subfolders.
4. It asks for confirmation before deleting, which prevents mistakes.

</details>
