# CSCI 211 Assignments

A collection of C++ assignments completed for CSCI 211. Each program demonstrates an algorithm or problem-solving technique using arrays, backtracking, recursion, vectors, or numerical integration.

## Assignments

| Program | Topic |
| --- | --- |
| `PerfectSquare.cpp` | Searches for a perfect square with the required odd-digit properties |
| `8QueensDumb.cpp` | Finds 8 queens solutions with a brute-force arrangement of nested loops |
| `8Queens1DArray.cpp` | Solves the 8 queens problem using a 1D array and `goto`-based backtracking |
| `8Queens1DArray_NoGoto.cpp` | Solves the 8 queens problem with a 1D array and a `while` loop |
| `8NumbersInACross.cpp` | Places the numbers 1–8 around a cross-shaped board without adjacent consecutive numbers |
| `8NumbersInACross 2.cpp` | Alternate copy of the eight numbers in a cross implementation |
| `8NumbersInACrossRecursive.cpp` | Recursive version of the eight numbers in a cross problem |
| `StableMarriage.cpp` | Finds stable matches using preference arrays and backtracking |
| `StableMarriageRecursive.cpp` | Recursive implementation of the stable marriage problem |
| `TowersOfHanoi.cpp` | Interactive, non-recursive solution to Towers of Hanoi |
| `Integration.cpp` | Approximates definite integrals using the rectangle (Riemann sum) method |

## Requirements

- A C++ compiler with C++11 support, such as `g++`

## Compile and Run

Compile a program from the repository root:

```bash
g++ -std=c++11 -Wall -Wextra -pedantic 8Queens1DArray_NoGoto.cpp -o 8Queens
./8Queens
```

The same pattern can be used for any source file. For example:

```bash
g++ -std=c++11 -Wall -Wextra -pedantic TowersOfHanoi.cpp -o TowersOfHanoi
./TowersOfHanoi
```

`TowersOfHanoi.cpp` prompts for the number of rings. The output of the puzzle and queen programs lists valid solutions found by the program.
