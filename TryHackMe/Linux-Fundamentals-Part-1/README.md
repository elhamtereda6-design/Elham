# TryHackMe: Linux Fundamentals (Part 1)

## Introduction

I completed the **Linux Fundamentals (Pt1)** room on TryHackMe. The room introduced the Linux command line and gave me practice with basic commands, navigating folders, reading files, searching text, and using command operators.

## 1. Starting the Linux lab

TryHackMe provided an Ubuntu machine in the browser. I started the machine and used its terminal while following the room instructions.

![Ubuntu lab machine and terminal](02-linux-lab-terminal.webp)

## 2. Basic commands

The room checked two basic commands:

- `whoami` displays the username of the current user.
- `echo` prints text to the terminal.

Both answers were accepted by the room.

![Correct answers for whoami and echo](03-basic-commands-whoami-echo.webp)

## 3. Working with directories and files

I used `ls` to list the contents of the current directory. The room showed four folders. The folder containing a file was `folder1`, and reading the file with `cat` displayed the lab text `password123`.

Commands practiced in this task:

```bash
ls
cd folder1
cat <filename>
```

![Correct directory and file answers](04-directory-and-file-questions.webp)

## 4. Searching text with grep

The `grep` command searches text for a matching word or pattern. In the exercise, the room instructed me to search `access.log` for `THM`. The matching training flag shown in the answer was `THM{ACCESS}`.

```bash
grep "THM" access.log
```

![Correct grep result](05-grep-search-result.webp)

## 5. Command operators and output redirection

I learned the difference between two command operators:

- `&&` runs the next command only if the previous command succeeds.
- `>>` appends output to the end of a file without replacing the existing contents.

![Correct answers for command operators and append redirection](06-command-operators.webp)

## 6. Completion

The TryHackMe room page shows **Room completed: 100%**.

![TryHackMe Linux Fundamentals Part 1 completion](07-room-completion.webp)

## What I learned

This practical exercise helped me understand how to use the terminal to identify the current user, display text, list and enter directories, read file contents, search a log file, and use command operators. I also learned that small details such as spaces, filenames, and the current directory matter when entering commands.

## Conclusion

Completing Linux Fundamentals Part 1 gave me a useful starting point for working in Linux. I now have a better understanding of basic terminal commands and how they are used in simple tasks. These are important foundations for continuing my Linux and cybersecurity learning.

---

**Evidence note:** The screenshots above are the screenshots from my TryHackMe session. They show the lab environment, accepted room answers, and the room completion status.
