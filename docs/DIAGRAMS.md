# Concept Diagrams

Each diagram follows the code in this repository. GitHub draws them automatically.

- [The overflow in memory](#the-overflow-in-memory)
- [One test from start to finish](#one-test-from-start-to-finish)
- [FixedArray: bounds check](#fixedarray-bounds-check)
- [CallStack: LIFO](#callstack-lifo)
- [ExecQueue: FIFO](#execqueue-fifo)
- [SnapshotList: doubly-linked list](#snapshotlist-doubly-linked-list)
- [Class overview](#class-overview)

## The overflow in memory

![Memory after each input](images/overflow-concept.svg)

The copy starts at `buffer[0]` and moves up. After 16 bytes it leaves the buffer: bytes 17 to 20 land
on `auth_flag`, and bytes 21 to 24 land on `canary_guard`.

## One test from start to finish

```mermaid
sequenceDiagram
    participant Q as ExecQueue
    participant L as dsa_lab
    participant V as run_vuln_frame
    participant F as run_fixed_frame
    participant S as SnapshotList
    L->>Q: dequeue()
    Q-->>L: next test input
    L->>V: same input
    V-->>L: FrameSnapshot (may be corrupted)
    L->>S: append(snapshot)
    L->>F: same input
    F-->>L: FrameSnapshot (intact)
    L->>S: append(snapshot)
```

Both routines run inside the lab itself. After each one, the lab draws its memory table.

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
    R(["rear_<br/>enqueue here"]) --> D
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
    class LabState {
        validator_buf
        call_stack
        snapshots
        payload_queue
    }
    LabState *-- FixedArray
    LabState *-- CallStack
    LabState *-- ExecQueue
    LabState *-- SnapshotList
```

`LabState` in `src/main.cpp` holds one of each, so every menu option shares the same data.
