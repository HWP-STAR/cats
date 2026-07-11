# CATS - CS 61A Typing Speed Test

CATS (Computer Automated Typing Speed) is a typing speed test application developed as part of the UC Berkeley CS 61A course. It measures your words per minute (WPM), accuracy, and includes an autocorrect feature powered by edit distance algorithms.

## Features

- **Typing Test**: Measure your WPM and accuracy by typing sample paragraphs
- **Autocorrect**: Automatically correct typos using diff-based algorithms (furry fixes, minimum mewtations)
- **Topic Filtering**: Practice typing paragraphs about specific topics
- **GUI Mode**: Browser-based graphical interface for a better typing experience
- **Multiplayer**: Race against other players in real-time
- **Keyboard Distance**: Uses QWERTY keyboard layout for similarity-based candidate filtering

## Project Structure

```
cats/
├── cats.py              # Core typing test logic, autocorrect algorithms, diff functions
├── cats_gui.py          # Web server for the browser-based GUI
├── utils.py             # Utility functions for string manipulation and keyboard layout
├── ucb.py               # UCB helper functions (main, trace, interact)
├── score.py             # Autocorrect performance evaluation script
├── data/
│   ├── sample_paragraphs.txt   # Paragraphs used for typing tests
│   ├── words.txt               # Full word list for autocorrect
│   ├── common_words.txt        # Common words subset
│   ├── final_diff_words.txt    # Words used for final_diff scoring
│   └── testcases.out           # Pickled test data for autocorrect evaluation
├── gui_files/           # Frontend HTML/JS/CSS for the web GUI
├── multiplayer/         # Multiplayer server and leaderboard logic
├── favicons/            # Favicon images for the web interface
├── images/              # Image assets
├── tests/               # Unit tests for each problem (01-10 + EC)
└── ok                   # Autograder (OK) testing framework
```

## Getting Started

### Command Line Mode

Run a typing test directly from the terminal:

```bash
python cats.py -t
```

Filter by topic:

```bash
python cats.py -t cats dogs python
```

### GUI Mode

Launch the web-based GUI:

```bash
python cats_gui.py
```

Then open your browser and navigate to `http://localhost:31415`.

## Implementation Overview

### Phase 1 - Core Functions

| Problem | Function | Description |
|---------|----------|-------------|
| 1 | `pick()` | Select the Kth paragraph matching a filter |
| 2 | `about()` | Create a topic-based paragraph filter |
| 3 | `accuracy()` | Calculate word-by-word typing accuracy |
| 4 | `wpm()` | Calculate words per minute |

### Phase 2 - Autocorrect

| Problem | Function | Description |
|---------|----------|-------------|
| 5 | `autocorrect()` | Find the closest matching word from a word list |
| 6 | `furry_fixes()` | Substitution-only edit distance |
| 7 | `minimum_mewtations()` | Full edit distance (add, remove, substitute) |

### Phase 3 - Multiplayer

| Problem | Function | Description |
|---------|----------|-------------|
| 8 | `report_progress()` | Upload typing progress to multiplayer server |
| 9 | `time_per_word()` | Compute per-word typing durations |
| 10 | `fastest_words()` | Determine which player typed each word fastest |

### Phase 4 - Extra Credit

| Problem | Function | Description |
|---------|----------|-------------|
| EC | `memo_diff()` | Memoized version of diff functions for performance |

## Running Tests

Use the OK autograder to run tests:

```bash
python ok           # Run all tests interactively
python ok -u        # Submit to the server
python ok -t        # Run local tests only
```

Run individual test files:

```bash
python -m tests.01
python -m tests.02
```

## Autocorrect Performance

Evaluate your autocorrect implementation:

```bash
python score.py
```

This runs `final_diff` against a set of known typos and reports correction speed, accuracy, and missed corrections.

## Concepts Demonstrated

- Higher-order functions and closures
- Recursive and tree-recursive algorithms
- Edit distance (Levenshtein distance) computation
- Memoization for algorithmic optimization
- Web server programming (routes, requests)
- Real-time multiplayer synchronization
