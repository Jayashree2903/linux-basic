# Lesson 5: Capstone Project

## Goal
Use everything you have learned to organise files, search a log and write a backup script.

## Part 1: Create the mess
```bash
cd ~
mkdir -p project/downloads
cd project/downloads
touch report.pdf notes.txt photo1.jpg photo2.jpg budget.csv song.mp3
ls
```

## Part 2: Organise the files
```bash
cd ~/project
mkdir documents images data music
mv downloads/*.pdf downloads/*.txt documents/
mv downloads/*.jpg images/
mv downloads/*.csv data/
mv downloads/*.mp3 music/
ls -R
```
`*` is a wildcard: `*.jpg` means every file ending in `.jpg`.

## Part 3: Search a log
```bash
cp /workspaces/linux-basics/playground/server.log ~/project/
cd ~/project
grep "ERROR" server.log > errors.txt
wc -l errors.txt
```
`errors.txt` should contain 3 lines.

## Part 4: Write a backup script
Open an editor:
```bash
nano backup.sh
```
Type this in:
```bash
#!/bin/bash
DATE=$(date +%Y-%m-%d)
mkdir -p ~/backups
tar -czf ~/backups/project-$DATE.tar.gz -C ~ project
echo "Backup complete: ~/backups/project-$DATE.tar.gz"
```
Save with `Ctrl+O`, press `Enter`, then exit with `Ctrl+X`.

Make it executable and run it:
```bash
chmod +x backup.sh
./backup.sh
ls -lh ~/backups
```

## Part 5: Check the backup
```bash
tar -tzf ~/backups/project-*.tar.gz
```
You should see your folders and files listed.

## Part 6: Clean up
```bash
cd ~
rm -r project backups
```

## Marking checklist
- [ ] `documents`, `images`, `data` and `music` folders exist and hold the right files
- [ ] `errors.txt` has 3 lines
- [ ] `backup.sh` runs without errors
- [ ] A `.tar.gz` file appears in `~/backups`
- [ ] You cleaned up afterwards

## Challenge
1. Make the script print how many files it backed up.
2. Delete backups older than 7 days with `find ~/backups -mtime +7 -delete`.
3. Count the `.jpg` files in the project with `find ~/project -name "*.jpg" | wc -l`.

## Check yourself
1. What does `chmod +x` do?
2. What does `*.jpg` match?
3. What does `tar -czf` create?

<details>
<summary>Answers</summary>

1. It makes a file executable so you can run it.
2. Every file whose name ends in `.jpg`.
3. A compressed archive (`.tar.gz`).

</details>
