# CLAUDE.md — AI Assistant Guide for `karenbad/homework`

## Repository Overview

This is a C++ homework repository containing programming assignments. Files are named by assignment number (e.g., `homework_1_4` = homework set 1, task 4). Source files have no extension and contain standard C++ code targeting the MSVC/MinGW Russian locale environment.

## Repository Structure

```
homework/
├── CLAUDE.md         # This file
└── homework_1_4      # C++ source: quadratic equation solver (Chapter 1, Task 4)
```

### File Naming Convention

- Files follow the pattern `homework_<chapter>_<task>` (no `.cpp` extension)
- Each file is a standalone C++ program with its own `main()` function
- New assignments should follow the same naming scheme

## Current Assignments

### `homework_1_4` — Quadratic Equation Solver

Solves the general equation `ax² + bx + c = 0` given user-supplied coefficients.

**Cases handled:**

| Condition | Output |
|-----------|--------|
| `a ≠ 0, b = 0, c = 0` | `x = 0` |
| `a = 0, b ≠ 0, c ≠ 0` | `x = -c/b` (linear equation) |
| `a = 0, b ≠ 0, c = 0` | No solutions |
| `a = 0, b = 0` | No solutions |
| `a ≠ 0, D > 0` | Two real roots via quadratic formula |
| `a ≠ 0, D = 0` | One real root: `x = -b/(2a)` |
| `D < 0` | No real roots |

**Language:** User prompts and output messages are in Russian. The program sets the locale with `setlocale(0, "russian")` for Cyrillic support.

**Libraries used:** `<iostream>`, `<cmath>`

## Development Conventions

### Code Style

- Use `#include <iostream>` and `#include <cmath>` for standard I/O and math
- `using namespace std;` is used at the top of each file
- Variables are declared at the top of `main()` using `float` for numeric values
- User prompts are in Russian (Cyrillic), output uses `cout` and `endl`
- Locale is set via `setlocale(0, "russian")` at the start of `main()`

### Compilation

These files are plain C++ and can be compiled with g++ or any standard compiler:

```bash
# Compile a homework file (add .cpp extension or specify output)
g++ homework_1_4 -o homework_1_4_out -lm

# Run
./homework_1_4_out
```

> **Note:** Russian locale (`setlocale(0, "russian")`) is a Windows-specific call. On Linux/macOS it may have no effect; use `setlocale(LC_ALL, "ru_RU.UTF-8")` for cross-platform compatibility if needed.

### Adding New Assignments

1. Create a new file named `homework_<chapter>_<task>` (no extension)
2. Include the standard header block:
   ```cpp
   #include <iostream>
   #include <cmath>

   using namespace std;

   int main()
   {
       setlocale(0, "russian");
       // your code here
   }
   ```
3. Write prompts and output in Russian to match existing style
4. Commit with a message like `Create homework_<chapter>_<task>`

## Git Workflow

- **Default branch:** `master`
- **Commit style:** Short imperative messages, e.g., `Create homework_1_4`, `Fix homework_2_3`
- There are no automated tests, linters, or CI pipelines configured in this repository

## Key Notes for AI Assistants

- Each homework file is a self-contained C++ program; do not split into multiple files unless the assignment requires it
- Preserve Russian-language output strings exactly — do not translate them to English
- `float` is used throughout (not `double`); match this unless precision is explicitly required
- The `and` keyword is used instead of `&&` — this is valid C++ and should be preserved for stylistic consistency
- Do not add a `.cpp` extension to existing files; follow the established naming convention
