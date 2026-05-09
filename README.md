# Madlib

A tiny Python command-line game that turns a few words from you into a playful programming-themed madlib.

## What It Does

The script asks for:

- an adjective
- two verbs
- a famous person

Then it drops your answers into a short story and prints the result.

## Example

```text
Adjective: magical
Verb1: code
Verb2: dance
Famous Person: Ada Lovelace
```

Output:

```text
Computer programming is so magical! It makes me so excited all the time
because I love to code. Stay hydrated and dance like you are Ada Lovelace!
```

## Requirements

- Python 3

No external packages are needed.

## How To Run

From this folder, run:

```bash
python madlib.py
```

If your system uses `python3`, run:

```bash
python3 madlib.py
```

## Project Structure

```text
madlib/
├── madlib.py
└── README.md
```

## Why This Project Is Useful

This is a simple starter project for practicing:

- reading user input with `input()`
- storing values in variables
- formatting strings with f-strings
- printing multi-line output

## Next Ideas

Some fun ways to grow the project:

- Add more story templates.
- Randomly choose a template each time.
- Validate that the user does not leave answers blank.
- Let the player replay without restarting the script.
