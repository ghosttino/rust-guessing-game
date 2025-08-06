# Guessing Game

A classic number guessing game implemented in Rust as part of the [Rust Programming Language Book](https://doc.rust-lang.org/book/ch02-00-guessing-game-tutorial.html) tutorial.

## How It Works

The program generates a random number between 1 and 100, then challenges you to guess it. After each guess, you'll receive feedback telling you whether your guess is too high, too low, or correct. The game continues until you guess the correct number.

## Features

- Random number generation between 1-100
- Input validation (non-numeric input is ignored)
- Clear feedback for each guess
- Congratulatory message when you win

## Prerequisites

- [Rust](https://rustup.rs/) (any recent version)

## Running the Game

1. Clone this repository

```bash
git clone https://github.com/ghosttino/guessing_game.git
```

2. Navigate to the project directory

```bash
cd guessing_game
```

3. Run the game:

```bash
cargo run
```

## Example Gameplay

```
Guess the number!
Please input your guess.
50
You guessed: 50
Too small!
Please input your guess.
75
You guessed: 75
Too big!
Please input your guess.
62
You guessed: 62
You win!
```

## Dependencies

- `rand` - For random number generation

## Learning Objectives

This project demonstrates several fundamental Rust concepts:
- Variables and mutability
- Using external crates
- Handling user input
- Error handling with `Result` types
- Control flow with loops and match expressions
- Comparing values with the `Ordering` enum
