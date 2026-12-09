# G-Bash
### By: Mostafa Medhat Ahmed

## 📌 Project Description

**G-Bash** is a multi-game project developed using Bash scripting. It provides a collection of interactive games designed to make learning and practicing Linux concepts more enjoyable.

The project consists of two independent Bash scripts:

- **`GG-BASH.sh`** – Contains three terminal-based games and a built-in tutorial explaining each game, its rules, and how to play.
- **`GD-Bash.sh`** – Contains the Guess Distro Game, a graphical quiz application built using Bash and Zenity.

---

## 📂 Project Structure

```text
G-Bash/
│
├── DistrosImages/    # Images used by Guess Distro Game
│
├── GD-Bash.sh        # Graphical Guess Distro Game
│
├── GG-BASH.sh        # Three terminal games + Built-in Tutorial
│
└── README.md         # Project documentation
```

---

## 🚀 How to Run

First, open your terminal and navigate to the project directory:

```bash
cd G-Bash
```

There are two ways to execute the scripts.

### Method 1: Using Bash

You can execute the scripts directly through Bash without changing their permissions.

**For the first three games:**

```bash
bash GG-BASH.sh
```

**For the Guess Distro Game:**

```bash
bash GD-Bash.sh
```

### Method 2: Using chmod

First, give both scripts execution permission:

```bash
chmod +x GG-BASH.sh GD-Bash.sh
```

Then execute the desired script directly.

**For the first three games:**

```bash
./GG-BASH.sh
```

**For the Guess Distro Game:**

```bash
./GD-Bash.sh
```

### Requirements

- Linux operating system.
- Bash shell.
- Zenity (required for `GD-Bash.sh`).
- The `DistrosImages` directory must remain alongside `GD-Bash.sh` so the game can access its images.

---

# 🎮 Part 1: GG-BASH.sh

This script contains three interactive terminal-based games accessible through a main menu.

It also includes a built-in **Tutorial** option that explains each game, its objective, rules, and how to play.

## Games Included

### 1. Guess The Word Game

Guess a hidden word selected from a predefined list.

**How to Play:**
- Choose a number to select a word.
- Enter your word guesses.
- You have 5 attempts to guess the correct word.
- Optionally, type `h` to use a hint.
- Two types of hints are available: a description hint and a letter hint. Each can be used once.

**Output:**
- Displays the number of letters in the correct positions.
- Shows a winning message if you guess correctly.
- Reveals the correct word if all attempts are exhausted.

### 2. Password Guess Game

A two-player, turn-based password guessing game.

**How to Play:**
- Two players enter their names.
- Each player chooses a secret 4-digit password (1000–9999).
- Players take turns guessing their opponent's password.
- After each guess, the game provides feedback about the number of digits in the correct positions.

**Output:**
- Displays the number of correctly positioned digits.
- Announces the winner when all 4 digits match.

### 3. Reverse Words Game

Guess the original word from its reversed version.

**Available Modes:**
- Linux Commands.
- Linux Distributions.

**How to Play:**
- Choose between Commands and Distros.
- Select a reversed word.
- Try to identify the original word.
- Enter your guesses, with a maximum of 5 attempts.

**Output:**
- Displays the remaining guesses.
- Shows the correct answer and its description when you win or lose.

## 📖 Built-in Tutorial

`GG-BASH.sh` includes a tutorial option accessible from the main menu.

The tutorial helps players understand:

- The objective of each game.
- The rules and available options.
- How to interact with each game.
- How to use hints and interpret feedback where applicable.

This makes it easier for new players to understand the games before starting.

---

# 🐧 Part 2: GD-Bash.sh

## Guess Distro Game

A simple Bash-based graphical quiz game that helps users learn and recognize different Linux distributions through images and descriptions.

This game is built using **Bash + Zenity**.

It randomly displays an image of a Linux distribution and asks the player to identify it from a list of multiple choices.

## Features

- Random Linux distribution image display.
- Multiple-choice guessing system.
- Score tracking throughout the game.
- Instant feedback for correct and incorrect answers.
- Educational descriptions of each distribution.
- Graphical user interface using Zenity.

## How to Play

1. Run `GD-Bash.sh`.
2. The game displays an image of a randomly selected Linux distribution.
3. Choose the correct distribution from the available options.
4. Receive instant feedback indicating whether your answer is correct.
5. Earn points for correct answers.
6. Learn more about each distribution through its description.

## Supported Linux Distributions

- Fedora
- Arch Linux
- Linux Mint
- Kali Linux
- openSUSE
- Debian
- EndeavourOS
- Ubuntu
- Pop!_OS
- Red Hat Enterprise Linux

---

## 🎯 Project Goals

- Practice Bash scripting and shell programming.
- Understand arrays, functions, loops, and conditionals.
- Improve input validation and problem-solving skills.
- Create interactive terminal-based applications.
- Explore graphical interfaces in Bash using Zenity.
- Learn about Linux commands and distributions through interactive games.

---

**Enjoy playing and learning with G-Bash! 🐧**

