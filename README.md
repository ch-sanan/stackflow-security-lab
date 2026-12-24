# StackFlow DSA Lab

**Five data structures built from scratch in C++17, used to show how a stack buffer overflow corrupts memory and how one bounds check stops it.**

[![CI](https://github.com/ch-sanan/stackflow-security-lab/actions/workflows/ci.yml/badge.svg)](https://github.com/ch-sanan/stackflow-security-lab/actions/workflows/ci.yml)
![C++17](https://img.shields.io/badge/C%2B%2B-17-00599C?style=flat&logo=cplusplus)
![Platform](https://img.shields.io/badge/Platform-Linux%20x86__64-FCC624?style=flat&logo=linux&logoColor=black)
![License](https://img.shields.io/badge/License-MIT-green?style=flat)

A Data Structures and Algorithms semester project by a team of BS Cybersecurity students.
See [Contributors](#contributors) for the original repository.

![How a buffer overflow spreads in memory](docs/images/overflow-concept.svg)

## Contents

- [Concept](#concept)
- [How it fits together](#how-it-fits-together)
- [The five data structures](#the-five-data-structures)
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

The lab sends the same inputs to two small programs:

| Program | How it copies | Long input |
|---|---|---|
| `vuln_stack` | `strcpy` with no length check | Overwrites the values after the buffer |
| `fixed_stack` | `FixedArray::write_checked` | Refuses every write past byte 16 |

```mermaid
flowchart LR
    I["Test input"] --> V["vuln_stack<br/>strcpy, no check"]
    I --> F["fixed_stack<br/>checks index < 16"]
    V --> X["Extra bytes overwrite<br/>auth_flag and canary_guard"]
    F --> Y["Extra bytes refused<br/>memory stays intact"]
```

The data structures do the work around this: they hold the inputs, model the function calls
and record what happened to memory.

## How it fits together

```mermaid
flowchart LR
    Q["ExecQueue<br/>test inputs"] --> H["Harness<br/>fork + pipe + execv"]
    H --> V["vuln_stack"]
    H --> F["fixed_stack<br/>uses FixedArray"]
    V --> P["Read output<br/>and exit status"]
    F --> P
    P --> S["SnapshotList<br/>history"]
    S --> Z["Visualizer<br/>terminal output"]
    C["CallStack and CallTree<br/>model the call path"] --> Z
```

Each target runs in its own child process. If `vuln_stack` crashes, the lab records the
signal and keeps going.

More diagrams, including one for each structure, are in [docs/DIAGRAMS.md](docs/DIAGRAMS.md).

## The five data structures

None of them wraps `std::stack`, `std::queue` or `std::list`.

| Structure | Type | Role in the lab | Main operations | Time | Source |
|---|---|---|---|---|---|
| `FixedArray<T, N>` | Bounded array | Buffer that checks every write | `write_checked` | `O(1)` | [hpp](include/dsa/FixedArray.hpp) |
| `CallStack` | LIFO linked stack | Models active function calls | `push_frame`, `pop_frame` | `O(1)` | [hpp](include/dsa/CallStack.hpp) · [cpp](src/dsa/CallStack.cpp) |
| `ExecQueue<T>` | FIFO linked queue | Hands out test inputs in order | `enqueue`, `dequeue` | `O(1)` | [hpp](include/dsa/ExecQueue.hpp) · [cpp](src/dsa/ExecQueue.cpp) |
| `SnapshotList` | Doubly-linked list | Steps back and forth through results | `step_forward`, `step_backward` | `O(1)` | [hpp](include/dsa/SnapshotList.hpp) · [cpp](src/dsa/SnapshotList.cpp) |
| | | | `find_first_corruption` | `O(n)` | |
| `CallTree` | N-ary tree | Draws the function call graph | `find_function` | `O(V)` | [hpp](include/dsa/CallTree.hpp) · [cpp](src/dsa/CallTree.cpp) |

## Specifications

| Item | Details |
|---|---|
| Language | C++17 |
| Platform | Linux x86_64. On Windows, use WSL or a Linux virtual machine |
| Tools needed | `g++`, `make`, `binutils` |
| Libraries | C++ standard library only |
| Interface | Text menu in the terminal |
| Programs built | `dsa_lab`, `vuln_stack`, `fixed_stack`, `test_dsa` |
| `vuln_stack` flags | `-O0 -fno-stack-protector -no-pie` |
| `fixed_stack` flags | `-O2 -fstack-protector-strong -D_FORTIFY_SOURCE=2 -fPIE -pie` |
| Tests | 5 unit test suites, run on every push by GitHub Actions |

## Download and run

```bash
sudo apt update && sudo apt install -y git g++ make binutils
git clone https://github.com/ch-sanan/stackflow-security-lab.git
cd stackflow-security-lab
make all
make test
./bin/dsa_lab
```

To get the same memory addresses on every run, turn off address randomisation for this one program:

```bash
setarch $(uname -m) -R ./bin/dsa_lab
```

| Command | What it does |
|---|---|
| `make all` | Build everything into `bin/` |
| `make test` | Run the unit tests |
| `make check-mitigations` | Check that `fixed_stack` has a stack canary and PIE, and `vuln_stack` has no canary |
| `make clean` | Delete `bin/` |

## How to use the menu

| Key | What it shows |
|---|---|
| `1` | Full demo: the overflow, then the operation counts |
| `2` | Overflow demo only: `vuln_stack` next to `fixed_stack` |
| `3` | Snapshot history browser (run `1` or `2` first) |
| `4` | Walkthrough of all five structures. **Start here** |
| `5` | Operation counts and Big-O for each structure |
| `0` | Exit |

In the history browser: `n` next, `p` previous, `f` first corruption, `r` reset, `q` back.

## What the demo shows

| Input | `vuln_stack` | `fixed_stack` |
|---|---|---|
| 9 or 15 bytes | Fits, nothing overwritten | Fits |
| 20 bytes | `auth_flag` becomes `0x41414141`; `canary_guard` becomes `0xCAFEBA00` | Blocked, exit code 2 |
| 24 bytes | `auth_flag` and `canary_guard` both become `0x41414141` | Blocked, exit code 2 |
| 72 bytes | Reaches the return address and crashes with `SIGSEGV` | Blocked, exit code 2 |

`0x41` is the letter `A`, which is what the test inputs contain. At 20 bytes the guard changes too,
because `strcpy` adds a zero byte at the end of the text.

`canary_guard` is an ordinary variable used to make the damage visible. It is not the compiler's
own stack canary, which `-fstack-protector-strong` adds to `fixed_stack`.

## Project structure

```
stackflow-security-lab/
├── include/
│   ├── common.hpp            shared structs
│   ├── dsa/                  headers for the five data structures
│   └── core/                 Harness and Visualizer headers
├── src/
│   ├── dsa/                  data structure code
│   ├── core/
│   │   ├── Harness.cpp       runs each target in a child process
│   │   └── Visualizer.cpp    draws the terminal output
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
[PASS] test_call_tree
[PASS] All 5 custom C++17 DSA unit test suites passed.
```

GitHub Actions also runs the mitigation check and the full demo on every push.

## Documentation

| Document | Contents |
|---|---|
| [docs/DIAGRAMS.md](docs/DIAGRAMS.md) | Concept diagrams |
| [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md) | How the overflow and process isolation work |
| [docs/DSA_DESIGN.md](docs/DSA_DESIGN.md) | Design choices, pseudocode, complexity, test cases |
| [docs/VIVA_GUIDE.md](docs/VIVA_GUIDE.md) | Demo script, viva questions and answers |
| [RUNNING.md](RUNNING.md) | Quick reference |

## Contributors

This was a four-person group project for a Data Structures and Algorithms course.

- **Muhammad Abdullah Maaz** ([@krnlbash](https://github.com/krnlbash)): project lead and author of the
  [original repository](https://github.com/krnlbash/stackflow-security-lab), which this code comes from.
- **Sanan Chaudhary** ([@ch-sanan](https://github.com/ch-sanan)): team member; maintains this copy.

This copy is based on the 15 December 2026 version. The original repository has been developed further since then.

## Educational use

`vuln_stack` is unsafe on purpose, to teach memory safety. Do not copy its unchecked `strcpy` into real
software. Licensed under the [MIT License](LICENSE).
