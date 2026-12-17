# Lesson 3: Viewing and Searching Files

## Goal
Read file contents and find information inside files.

## Commands
| Command | What it does |
|---|---|
| `cat file` | Print the whole file |
| `less file` | Scroll through a file (press `q` to quit) |
| `head -n 3 file` | Show the first 3 lines |
| `tail -n 3 file` | Show the last 3 lines |
| `grep "word" file` | Show lines containing "word" |
| `grep -c "word" file` | Count lines containing "word" |
| `wc -l file` | Count lines in a file |
| `echo "text" > file` | Write text to a file (overwrites it) |
| `echo "text" >> file` | Add text to the end of a file |

## Example
Run these from the `playground` folder:
```bash
cat server.log
head -n 3 server.log
tail -n 3 server.log
grep "ERROR" server.log
grep -c "ERROR" server.log
grep "ERROR" server.log > errors.txt
wc -l errors.txt
```

## Try it
1. Print only the first 4 lines of `server.log`.
2. Find every line containing the word `disk`.
3. Save all `ERROR` lines into a file called `errors.txt`.
4. Count how many lines `errors.txt` has.
5. Add a new line of your own to `errors.txt` without erasing the others.
6. Open `server.log` with `less`, scroll down, then quit with `q`.

## Check yourself
1. What is the difference between `>` and `>>`?
2. How many lines in `server.log` contain `ERROR`?
3. How do you quit `less`?
4. Which command shows the end of a file?

<details>
<summary>Answers</summary>

1. `>` overwrites the file. `>>` adds to the end.
2. 3
3. Press `q`.
4. `tail`

</details>
