# Crossword Puzzle Generator

A crossword puzzle generator written in C. The program places words on a grid using random positioning with intersection validation — words can share letters where they cross, similar to a real crossword.

---

## Tech Stack

| Component | Technology |
|---|---|
| Language | C |
| Libraries | stdio, stdlib, string, time |

---

## How It Works

1. Initializes a 12×12 grid with empty cells
2. For each word, attempts random placement (horizontal or vertical)
3. Validates that the word fits within bounds and doesn't conflict with existing letters
4. If a valid position is found, places the word on the grid
5. Prints the final crossword to the console

---

## Features

- 12×12 grid
- Horizontal and vertical word placement
- Intersection validation — words can share letters at crossing points
- Random positioning with up to 1000 attempts per word
- Console output of the final puzzle

---

## How to Run

### Compile
```bash
gcc crossword.c -o crossword
```

### Run
```bash
./crossword
```
