# Data Structures
# DS Library

A C++ template-based data structures library implementing common linear and non-linear structures, with a menu-driven demo in `main()`.

## Data Structures Implemented

- **Singly Linear Linked List**
- **Singly Circular Linked List**
- **Doubly Linear Linked List**
- **Doubly Circular Linked List**
- **Stack** (linked-list based)
- **Queue** (linked-list based)
- **Binary Search Tree (BST)**

All structures are implemented as C++ class templates (`template <class T>`), so they work with any data type (demonstrated in `main()` with both `int` and `char`).

## Operations Per Structure

Each linked-list-based structure (Singly/Doubly Linear and Circular) supports:

- `InsertFirst`, `InsertLast`, `InsertAtPos`
- `DeleteFirst`, `DeleteLast`, `DeleteAtPos`
- `Display`, `Count`
- `SearchFirstOccurance`, `SearchLastOccurance`, `Frequency`
- `CountEven`, `CountOdd`, `Addition`, `Maximum`, `Minimum`, `MiddleElement`
- `Reverse`
- Number-theory helpers: `DisplayPerfect`, `DisplayPrime`, `DisplaySumDigit`, `DisplayReverseElement`, `DisplayPallindome`, `DisplaySmallDigit`, `DisplayLargeDigit`

**Stack** supports: `Push`, `Pop`, `IsStackEmpty`, `Display`, `Count`, plus the same search/frequency/number-theory helpers as above.

**Queue** supports: `EnQueue`, `DeQueue`, `IsQueueEmpty`, `Display`, `Count`, plus the same search/frequency/number-theory helpers as above.

**BST** supports: `Insert`, `Search`, `Inorder`, `Preorder`, `Postorder`, `CountLeafNode`, `CountParentNode`, `CountCompleteParentNode`.

## Demo Program

`main()` provides an interactive console menu to create and manipulate `int` instances of each structure (Singly/Doubly Linear/Circular Linked List, Stack, Queue, BST), with nested sub-menus for each structure's operations.

## Requirements

A C++11 (or later) compiler — no external dependencies.

## Build & Run

```bash
g++ -std=c++11 -o dslib DSLibrary_Vishakha_Hiwrale.cpp
./dslib
```

(Swap in whichever of the three source files you're using — they're functionally identical.)


## Known Limitations

- `BST`'s `Maximum`/`Minimum`-style helpers from the linked structures aren't applicable here (tree traversal methods only)
- `DeQueue()` on an empty queue returns `(T)-1`, which can collide with a valid value of `-1` for integer queues
- No destructors — allocated nodes aren't freed, so long-running use will leak memory

## Credits

Author : Vishakha Vinod Hiwrale
