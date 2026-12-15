# EEE2046F C practice (tutorials 6 and 7)

A starting point for the PC C programs in tutorials 6 and 7. Each tutorial's
programs go in their own folder.

## Set up

1. Install a C compiler. Windows: [MSYS2](https://www.msys2.org), then run
   `pacman -S mingw-w64-ucrt-x86_64-gcc` in the MSYS2 UCRT64 terminal and add
   `C:\msys64\ucrt64\bin` to your PATH. Mac: run `xcode-select --install`.
   Check with `gcc --version`.
2. On GitHub, click **Use this template**, then **Create a new repository**.
   Name it `eee2046f-c-practice`, make it **Private** and create it.
3. In VS Code, run **Git: Clone** from the Command Palette, choose
   **Clone from GitHub** and pick your new repository.

## Build and run a program

Open a `.c` file and press **Ctrl+Shift+B** (Cmd+Shift+B on a Mac). This
compiles the open file with `gcc -std=c99 -Wall -Wextra -g`; warnings and
errors appear in the Problems view. Fix every warning: the tutorial memos
compile without any. Then run the program from the terminal, for example
`./tut06/q1` (on Windows, `.\tut06\q1.exe`).

Commit each program once it works, with a message that says what it does.

## AI assistants

Tutorials 6 and 7 cover chapter 9 of the course notes, so an AI assistant may
explain but may not write your code. Code suggestions as you type are switched
off in this project. In Copilot chat, choose the **Tutor** agent: it explains
and asks questions but does not write code.
