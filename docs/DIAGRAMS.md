# Concept Diagrams

Each diagram follows the code in this repository. GitHub draws them automatically.

- [The overflow in memory](#the-overflow-in-memory)
- [One test from start to finish](#one-test-from-start-to-finish)
- [FixedArray: bounds check](#fixedarray-bounds-check)
- [CallStack: LIFO](#callstack-lifo)
- [ExecQueue: FIFO](#execqueue-fifo)
- [SnapshotList: doubly-linked list](#snapshotlist-doubly-linked-list)
- [CallTree: N-ary tree](#calltree-n-ary-tree)
- [Class overview](#class-overview)

## The overflow in memory

![Memory after each input](images/overflow-concept.svg)

`strcpy` also writes a zero byte after the text. With a 20-byte input, that zero
lands on the first byte of `canary_guard`, so its value changes from
`0xCAFEBABE` to `0xCAFEBA00`.

## One test from start to finish

The lab runs each target in a child process, so a crash there does not stop the lab.

```mermaid
sequenceDiagram
    participant Q as ExecQueue
    participant L as dsa_lab
    participant H as Harness
    participant C as Child process
    participant S as SnapshotList
    L->>Q: dequeue()
    Q-->>L: next test input
    L->>H: execute_stack_test()
    H->>C: pipe + fork + execv
    C-->>H: KEY=VALUE lines
    C-->>H: exit code or signal (waitpid)
    H-->>L: FrameSnapshot
    L->>S: append(snapshot)
    L->>L: draw the memory table
```

This runs twice for every input: first with `vuln_stack`, then with `fixed_stack`.

## FixedArray: bounds check

```mermaid
flowchart LR
    A["write_checked(i, value)"] --> B{"i >= N ?"}
    B -->|"yes"| C["return false<br/>memory unchanged"]
    B -->|"no"| D["data_[i] = value<br/>return true"]
```

One comparison per write, so it is `O(1)`.

## CallStack: LIFO

The last frame pushed is the first one popped. Both only touch `top_`, so they are `O(1)`.

```mermaid
flowchart LR
    T(["top_"]) --> C["helper_fn<br/>pushed 3rd, popped 1st"]
    C -->|"next"| B["process_packet<br/>pushed 2nd, popped 2nd"]
    B -->|"next"| A["main<br/>pushed 1st, popped 3rd"]
    A -->|"next"| N(["nullptr"])
```

## ExecQueue: FIFO

Items leave in the order they arrived. `rear_` lets `enqueue` add at the end without
walking the list, so both operations are `O(1)`.

```mermaid
flowchart LR
    F(["front_<br/>dequeue here"]) --> A["9 B"]
    A -->|"next"| B["15 B"]
    B -->|"next"| C["20 B"]
    C -->|"next"| D["24 B"]
    D -->|"next"| E["72 B"]
    R(["rear_<br/>enqueue here"]) --> E
```

## SnapshotList: doubly-linked list

`prev` links make stepping back `O(1)`. Finding the first corrupted snapshot
starts at `head_` and is `O(n)`.

```mermaid
flowchart LR
    H(["head_"]) --> A["Snapshot 1<br/>INTACT"]
    A -->|"next"| B["Snapshot 2<br/>AUTH_BYPASSED"]
    B -->|"prev"| A
    B -->|"next"| C["Snapshot 3<br/>OVERFLOW_CORRUPTED"]
    C -->|"prev"| B
    T(["tail_"]) --> C
    K(["cursor_"]) -.-> B
```

## CallTree: N-ary tree

A function can call any number of others, so each node keeps a list of children.
This is the call graph the overflow demo builds:

```mermaid
flowchart TD
    M["main"] --> R["run_frame<br/>char buffer[16]"]
    R --> S["strcpy<br/>unchecked copy"]
    R --> P["print_telemetry"]
```

A search visits a node before its children (pre-order DFS): `main`, `run_frame`,
`strcpy`, `print_telemetry`. In the worst case it visits all `V` nodes, so it is `O(V)`.
Deleting works the other way round: children first, then the parent (post-order).

## Class overview

```mermaid
classDiagram
    class FixedArray~T, N~ {
        -T data_[N]
        +write_checked(index, value) bool
        +write_unchecked(index, value)
        +at_checked(index) T
    }
    class CallStack {
        -CallStackNode* top_
        +push_frame(frame)
        +pop_frame(out) bool
        +peek() StackFrame
    }
    class ExecQueue~T~ {
        -QueueNode* front_
        -QueueNode* rear_
        +enqueue(item)
        +dequeue(out) bool
    }
    class SnapshotList {
        -SnapshotNode* head_
        -SnapshotNode* tail_
        -SnapshotNode* cursor_
        +append(snapshot)
        +step_forward() bool
        +step_backward() bool
        +find_first_corruption() FrameSnapshot
    }
    class CallTree {
        -CallNode* root_
        +set_root(name)
        +add_call(parent, name)
        +find_function(name) CallNode
    }
    class LabState {
        validator_buf
        call_stack
        snapshots
        payload_queue
        call_tree
    }
    LabState *-- FixedArray
    LabState *-- CallStack
    LabState *-- ExecQueue
    LabState *-- SnapshotList
    LabState *-- CallTree
```

`LabState` in `src/main.cpp` holds one of each, so every menu option shares the same data.
