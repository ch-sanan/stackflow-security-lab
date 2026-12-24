# StackFlow DSA Lab

**Four data structures built from scratch in C++17, used to show how a stack buffer overflow corrupts memory and how one bounds check stops it.**

[![CI](https://github.com/ch-sanan/stackflow-security-lab/actions/workflows/ci.yml/badge.svg)](https://github.com/ch-sanan/stackflow-security-lab/actions/workflows/ci.yml)
![C++17](https://img.shields.io/badge/C%2B%2B-17-00599C?style=flat&logo=cplusplus)
![License](https://img.shields.io/badge/License-MIT-green?style=flat)

**Authors:** Muhammad Abdullah Maaz ([@krnlbash](https://github.com/krnlbash)) and Sanan Chaudhary ([@ch-sanan](https://github.com/ch-sanan))

A Data Structures and Algorithms semester project by a team of BS Cybersecurity students.
See [Contributors](#contributors) for the original repository.

![How a buffer overflow spreads in memory](docs/images/overflow-concept.svg)

## Contents

- [Concept](#concept)
- [How it fits together](#how-it-fits-together)
- [The four data structures](#the-four-data-structures)
- [Specifications](#specifications)
- [Download and run](#download-and-run)
- [How to use the menu](#how-to-use-the-menu)
- [What the demo shows](#what-the-demo-shows)
- [Project structure](#project-structure)
- [Testing](#testing)
- [Documentation](#documentation)
- [Contributors](#contributors)

## Concept

A program reserves 16 bytes for some text. Two other values sit right after that space:
`auth_flag` and `canary_guard`. If the program copies in a longer text without checking its
length, the extra bytes overwrite those values.

The lab runs the same inputs through two small routines:

| Routine | How it copies | Long input |
|---|---|---|
| `vuln_stack` | Plain loop with no length check | Overwrites the values after the buffer |
| `fixed_stack` | `FixedArray::write_checked` | Refuses every write past byte 16 |

```mermaid
flowchart LR
    I["Test input"] --> V["vuln_stack<br/>no check"]
    I --> F["fixed_stack<br/>checks index < 16"]
    V --> X["Extra bytes overwrite<br/>auth_flag and canary_guard"]
    F --> Y["Extra bytes refused<br/>memory stays intact"]
```

The data structures do the work around this: they hold the inputs, model the function calls
and record what happened to memory.

## How it fits together

```mermaid
flowchart LR
    Q["ExecQueue<br/>test inputs"] --> V["run_vuln_frame<br/>unchecked copy"]
    Q --> F["run_fixed_frame<br/>uses FixedArray"]
    V --> S["SnapshotList<br/>history"]
    F --> S
    S --> Z["Visualizer<br/>terminal output"]
    C["CallStack<br/>models the call path"] --> Z
```

Everything runs in one program. The overflow is real, but the inputs are small and the unsafe
struct has 32 spare bytes at the end, so the demo cannot run past it and crash.

More diagrams, including one for each structure, are in [docs/DIAGRAMS.md](docs/DIAGRAMS.md).

## The four data structures

None of them wraps `std::stack`, `std::queue` or `std::list`.

| Structure | Type | Role in the lab | Main operations | Time | Source |
|---|---|---|---|---|---|
| `FixedArray<T, N>` | Bounded array | Buffer that checks every write | `write_checked` | `O(1)` | [hpp](include/dsa/FixedArray.hpp) |
| `CallStack` | LIFO linked stack | Models active function calls | `push_frame`, `pop_frame` | `O(1)` | [hpp](include/dsa/CallStack.hpp) · [cpp](src/dsa/CallStack.cpp) |
| `ExecQueue<T>` | FIFO linked queue | Hands out test inputs in order | `enqueue`, `dequeue` | `O(1)` | [hpp](include/dsa/ExecQueue.hpp) · [cpp](src/dsa/ExecQueue.cpp) |
| `SnapshotList` | Doubly-linked list | Steps back and forth through results | `step_forward`, `step_backward` | `O(1)` | [hpp](include/dsa/SnapshotList.hpp) · [cpp](src/dsa/SnapshotList.cpp) |
| | | | `find_first_corruption` | `O(n)` | |

## Specifications

| Item | Details |
|---|---|
| Language | C++17 |
| Platform | Linux, or Windows with MinGW `g++` |
| Tools needed | `g++` and `make` (`make` is optional on Windows) |
| Libraries | C++ standard library only |
| Interface | Text menu in the terminal |
| Programs built | `dsa_lab` (the lab) and `test_dsa` (the tests) |
| Compiler flags | `-std=c++17 -O2 -Wall -Wextra -Wpedantic` |
| Tests | 4 unit test suites, run on every push by GitHub Actions |

## Download and run

**Linux**

```bash
sudo apt update && sudo apt install -y git g++ make
git clone https://github.com/ch-sanan/stackflow-security-lab.git
cd stackflow-security-lab
make all
make test
make run
```

| Command | What it does |
|---|---|
| `make all` | Build the lab and the tests into `bin/` |
| `make test` | Run the unit tests |
| `make run` | Start the lab |
| `make clean` | Delete `bin/` |

**Windows (MinGW)**

Run these from the project folder:

```bash
g++ -std=c++17 -O2 -Iinclude src/main.cpp src/dsa/*.cpp src/core/Visualizer.cpp targets/*.cpp -o dsa_lab
g++ -std=c++17 -O2 -Iinclude tests/test_dsa.cpp src/dsa/*.cpp -o test_dsa
```

Then start `dsa_lab.exe`, or `test_dsa.exe` for the tests.

## How to use the menu

| Key | What it shows |
|---|---|
| `1` | Full demo: the overflow, then the operation counts |
| `2` | Overflow demo only: the unchecked copy next to the checked copy |
| `3` | Snapshot history browser (run `1` or `2` first) |
| `4` | Walkthrough of all four structures. **Start here** |
| `5` | Operation counts and Big-O for each structure |
| `0` | Exit |

In the history browser: `n` next, `p` previous, `f` first corruption, `r` reset, `q` back.

## What the demo shows

| Input | `vuln_stack` (unchecked) | `fixed_stack` (checked) |
|---|---|---|
| 9 or 15 bytes | Fits, nothing overwritten | Fits |
| 20 bytes | `auth_flag` becomes `0x41414141` | Blocked by the bounds check |
| 24 bytes | `auth_flag` and `canary_guard` both become `0x41414141` | Blocked by the bounds check |

`0x41` is the letter `A`, which is what the long test inputs contain. In a real program, a much longer
input would keep overwriting memory and could crash it.

`canary_guard` is an ordinary variable used to make the damage visible. It is not the compiler's own
stack canary.

## Project structure

```
stackflow-security-lab/
├── include/
│   ├── common.hpp            shared structs
│   ├── dsa/                  headers for the four data structures
│   └── core/
│       ├── OverflowDemo.hpp  the two copy routines
│       └── Visualizer.hpp    terminal output
├── src/
│   ├── dsa/                  data structure code
│   ├── core/Visualizer.cpp   draws the terminal output
│   └── main.cpp              menu
├── targets/
│   ├── vuln_stack.cpp        copies without a check
│   └── fixed_stack.cpp       copies through FixedArray
├── tests/
│   └── test_dsa.cpp          unit tests
├── docs/                     diagrams, design notes, viva guide
├── .github/workflows/ci.yml  automatic build and test
├── Makefile
└── RUNNING.md                one-page quick reference
```

## Testing

`make test` should print:

```
[PASS] test_fixed_array
[PASS] test_call_stack
[PASS] test_snapshot_list
[PASS] test_exec_queue
[PASS] All 4 custom C++17 DSA unit test suites passed.
```

GitHub Actions also runs the full demo on every push.

## Documentation

| Document | Contents |
|---|---|
| [docs/DIAGRAMS.md](docs/DIAGRAMS.md) | Concept diagrams |
| [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md) | How the overflow works and why the demo is safe to run |
| [docs/DSA_DESIGN.md](docs/DSA_DESIGN.md) | Design choices, pseudocode, complexity, test cases |
| [docs/VIVA_GUIDE.md](docs/VIVA_GUIDE.md) | Demo script, viva questions and answers |
| [RUNNING.md](RUNNING.md) | Quick reference |

## Contributors

This was a four-person group project for a Data Structures and Algorithms course.

- **Muhammad Abdullah Maaz** ([@krnlbash](https://github.com/krnlbash)): project lead and author of the
  [original repository](https://github.com/krnlbash/stackflow-security-lab), which this code comes from.
- **Sanan Chaudhary** ([@ch-sanan](https://github.com/ch-sanan)): team member; maintains this copy.

This copy is based on the 16 December 2026 version. The original repository has been developed further since then.

## Educational use

`vuln_stack` is unsafe on purpose, to teach memory safety. Do not copy its unchecked loop into real
software. Licensed under the [MIT License](LICENSE).
