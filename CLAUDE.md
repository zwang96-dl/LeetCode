# CLAUDE.md - Claude Skills Agent for LeetCode Repository

## Repository Overview

This is a curated LeetCode solutions repository with 741+ problems organized by algorithm category. All solutions are in C++ and include algorithm explanations in Chinese. The repo serves educational purposes with emphasis on algorithm understanding.

## Repository Structure

```
LeetCode/
├── [Algorithm_Category]/          # 25 algorithm categories
│   └── [Number.Problem-Name]/     # Problem directory
│       ├── [Number.Problem-Name.cpp]  # C++ solution(s)
│       └── Readme.md              # Algorithm explanation
├── Template/                      # Reusable code templates
├── Readme.md                      # Main index with all problems
└── CLAUDE.md                      # This file
```

### Algorithm Categories

Two_Pointers, Binary_Search, Hash, BFS, DFS, Tree, Dynamic_Programming, Greedy, Stack, Recursion, String, Math, Union_Find, Design, Bit_Manipulation, Linked_List, Trie, Priority_Queue, Heap, Deque, Segment_Tree, Divide_Conquer, Graph, Template, Others

### Available Code Templates (`Template/`)

| Template | File | Use Case |
|----------|------|----------|
| Binary Indexed Tree | `Binary_Index_Tree/BIT.cpp` | Range sum queries & point updates O(log n) |
| Bit Count | `Bit_manipulation/Count_bit_1_numbers.cpp` | `__builtin_popcount(state)` |
| Gosper's Hack | `Bit_manipulation/Gospers-Hack.cpp` | Enumerate m-bit states with k 1-bits |
| Subset Iteration | `Bit_manipulation/Iterate_Subsets.cpp` | Iterate all subsets of a bitmask |
| Bitset | `Bit_manipulation/bitset.cpp` | C++ bitset usage |
| Combination Number | `Combination-Number/comb.cpp` | Binomial coefficients C(n,m) |
| Fast I/O | `Fast_IO/Fast_IO.cpp` | Competitive programming I/O optimization |
| Cycle Detection | `Graph/Judge_Circle.cpp` | DFS/BFS cycle detection in directed graphs |
| Modular Inverse | `Inverse_Element/Inverse_Element.cpp` | Modular multiplicative inverse |
| Fast Power | `Math_Pow/myPow.cpp` | Exponentiation by squaring O(log N) |
| Ordered Set | `RB_Tree/ordered_set.cpp` | Order statistics tree (k-th element, rank queries) |

## Coding Conventions

### C++ Solution File Format

- Use the standard LeetCode `class Solution` structure
- No explicit `#include` headers needed (LeetCode environment provides them)
- 4-space indentation
- Opening braces on the same line as the control structure
- Compact code with minimal inline comments
- Use descriptive variable names: `left`/`right` for pointers, `dp` for DP arrays, `mid` for binary search midpoint
- Use `left + (right - left) / 2` for midpoint calculation (overflow-safe)
- Multiple solution versions use suffix: `_v1.cpp`, `_v2.cpp`

### Example Solution Structure

```cpp
class Solution {
public:
    int exampleFunction(vector<int>& nums) {
        // Solution implementation
        return result;
    }
};
```

### Problem README Format

Each problem's `Readme.md` follows this structure:

1. **Title**: `### [Number].[Problem-Name]` (e.g., `### 053.Maximum-Subarray`)
2. **Algorithm Explanation**: In Chinese, explaining the approach and intuition
3. **Key Insight**: Core algorithmic idea or state transition
4. **Code Snippet**: Highlighted critical logic section
5. **LeetCode Link**: `[Leetcode Link](https://leetcode.com/problems/problem-name/)`

## How to Add a New Problem

### Step 1: Determine the Category

Choose the most appropriate algorithm category directory. If a problem spans multiple categories, place it in the primary technique directory.

### Step 2: Create the Problem Directory

```
[Category]/[Number].[Problem-Name-With-Hyphens]/
```

Naming rules:
- Use the LeetCode problem number as prefix
- Hyphenate the problem name (e.g., `Two-Sum`, `Maximum-Subarray`)
- Match the exact LeetCode problem title

### Step 3: Write the Solution

Create `[Number].[Problem-Name].cpp` inside the problem directory. Follow the coding conventions above.

### Step 4: Write the README

Create `Readme.md` inside the problem directory. Write the algorithm explanation in Chinese following the format described above. Focus on:
- Why the algorithm works (intuition)
- State definitions for DP problems
- Key decisions or conditions
- Time/space complexity

### Step 5: Update the Main README

Add the problem link to the appropriate category section in the root `Readme.md`. Include the difficulty rating:
- `(E)` Easy, `(E+)` Easy+
- `(M)` Medium, `(M+)` Medium+, `(M-)` Medium-
- `(H)` Hard, `(H+)` Hard+, `(H-)` Hard-

Format: `[Number.Problem-Name](link) (difficulty)`

## Difficulty Rating System

The repo uses a custom difficulty scale beyond LeetCode's standard E/M/H:
- `-` suffix: easier than typical for that level
- `+` suffix: harder than typical for that level
- Example: `(H-)` means a hard problem that's on the easier side of hard

## Common Tasks

### Adding a solution to an existing problem
If a problem directory already exists and you want to add an alternative solution, create a new file with version suffix (e.g., `_v2.cpp`).

### Explaining an algorithm
Reference the problem's `Readme.md` and provide explanation in Chinese. Use code snippets to highlight key logic.

### Finding problems by topic
Problems are organized by algorithm category. Check the main `Readme.md` for a complete index with subcategories (e.g., Binary Search has a "Binary Search by Value" subsection).
