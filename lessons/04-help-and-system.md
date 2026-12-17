# Lesson 4: Help and System Information

## Goal
Find answers yourself and look at what your machine is doing.

## Commands
| Command | What it does |
|---|---|
| `man ls` | Open the manual for a command (press `q` to quit) |
| `ls --help` | Show a short usage summary |
| `clear` | Clear the screen |
| `history` | List commands you have typed |
| `whoami` | Show your username |
| `date` | Show the date and time |
| `df -h` | Show free disk space |
| `free -h` | Show memory usage |
| `top` | Show running processes (press `q` to quit) |

## Keyboard habits
| Keys | What they do |
|---|---|
| `Tab` | Auto-complete names |
| `Up arrow` | Bring back the previous command |
| `Ctrl+C` | Stop a running command |
| `Ctrl+R` | Search your command history |

## Try it
1. Run `man ls` and find the option that sorts files by size. Try it.
2. Find out how much disk space is free using `df -h`.
3. Run `free -h`. How much memory is available?
4. Run `date` and `whoami`.
5. Press the Up arrow to bring back an earlier command.
6. Run `sleep 100`, then stop it with `Ctrl+C`.
7. Run `history` and find the first command you typed today.

## Check yourself
1. How do you leave the `man` page?
2. What does `-h` mean in `df -h`?
3. What does `Ctrl+C` do?
4. Which command tells you who you are logged in as?

<details>
<summary>Answers</summary>

1. Press `q`.
2. Human-readable sizes, such as MB and GB.
3. It stops the command that is currently running.
4. `whoami`

</details>
