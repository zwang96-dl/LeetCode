# CLAUDE.md — AI Assistant Guide for LeetCode Solutions Repository

## Repository Overview

This is a personal LeetCode solutions repository maintained by [wisdompeak](https://github.com/wisdompeak/LeetCode). It contains solutions to 760+ LeetCode problems, organized by algorithm/data structure category, with explanations primarily written in Chinese.

- **Primary language**: C++ (~95% of solutions)
- **Secondary language**: Python (~5% of solutions)
- **No build system or test runner** — solutions are submitted directly to LeetCode's online judge
- **No CI/CD pipelines** — this is a reference/study repository, not a production codebase

---

## Directory Structure

```
LeetCode/
├── Readme.md                         # Master index linking all problems with difficulty ratings
├── CLAUDE.md                         # This file
├── BFS/                              # Breadth-First Search problems
├── Binary_Search/                    # Binary search problems
├── Bit_Manipulation/                 # Bit manipulation problems
├── DFS/                              # Depth-First Search problems
├── Deque/                            # Deque problems
├── Design/                           # Data structure design problems
├── Divide_Conquer/                   # Divide and conquer problems
├── Dynamic_Programming/              # Dynamic programming problems (largest: 128 problems)
├── Graph/                            # Graph problems
├── Greedy/                           # Greedy algorithm problems (79 problems)
├── Hash/                             # Hash map/set problems
├── Heap/                             # Heap problems
├── Linked_List/                      # Linked list problems
├── Math/                             # Math problems
├── Others/                           # Miscellaneous problems
├── Priority_Queue/                   # Priority queue / heap problems
├── Recursion/                        # Recursion problems
├── Segment_Tree/                     # Segment tree problems
├── Stack/                            # Stack problems
├── String/                           # String manipulation problems
├── Template/                         # Template/reusable patterns
├── Tree/                             # Tree problems
├── Trie/                             # Trie data structure problems
├── Two_Pointers/                     # Two-pointer technique problems
└── Union_Find/                       # Union-Find / Disjoint Set problems
```

Each category directory contains per-problem subdirectories:

```
Binary_Search/
└── 033.Search-in-Rotated-Sorted-Array/
    ├── 33.Search in Rotated Sorted Array.cpp          # Primary solution
    ├── 33.Search in Rotated Sorted Array_s2.cpp       # Alternate solution
    ├── 033.Search-in-Rotated-Sorted-Array_v3.cpp      # Another variant
    └── Readme.md                                       # Explanation in Chinese
```

---

## Naming Conventions

### Problem Directories
- Format: `[ZeroPaddedNumber].[Problem-Title-With-Hyphens]`
- Examples: `033.Search-in-Rotated-Sorted-Array`, `1712.Ways-to-Split-Array-Into-Three-Subarrays`
- Problem numbers are zero-padded to 3 digits for numbers under 100

### Solution Files
- Primary solution: `[Number].[Full Problem Title].cpp` or `.py`
  - May use hyphens or spaces in the title portion
- Multiple solutions: suffix with `_v2`, `_v3`, `_s2`, etc.
- Examples:
  - `33.Search in Rotated Sorted Array.cpp`
  - `033.Search-in-Rotated-Sorted-Array_v3.cpp`
  - `779.K-th-Symbol-in-Grammar.py`

### Documentation Files
- Always named `Readme.md` (capital R, lowercase md) — one per problem directory
- Written in Chinese
- Explains the algorithm approach, key insights, and solution variants

---

## Code Style and Conventions

### C++ Solutions

Solutions follow LeetCode's standard `class Solution` format:

```cpp
class Solution {
public:
    int search(vector<int>& nums, int target)
    {
        // Algorithm implementation
        int left = 0;
        int right = nums.size()-1;

        while (left < right)
        {
            int mid = left + (right-left)/2;
            // ...
        }
        return -1;
    }
};
```

**Key style observations:**
- Opening braces on new lines for function/class bodies
- STL-heavy: `vector`, `unordered_map`, `unordered_set`, `priority_queue`, `stack`, `deque`
- Minimal whitespace around operators (compact style)
- No `#include` directives (LeetCode provides them automatically)
- No `using namespace std;` — raw `std::` prefix or auto-included by LeetCode
- No `main()` function — solutions are class-only
- Prefer `left + (right-left)/2` over `(left+right)/2` for overflow safety

### Python Solutions

Solutions use LeetCode's standard format with docstring-based type hints (Python 2 style):

```python
class Solution:
    def kthGrammar(self, N, K):
        """
        :type N: int
        :type K: int
        :rtype: int
        """
        if N == 1: return 0
        # ...
```

**Key style observations:**
- No modern type annotations (`def foo(x: int) -> int:`)
- Compact `if condition: return value` on one line is acceptable
- Sparse spacing (may not fully comply with PEP8)

---

## Readme.md Documentation Format

Each problem's `Readme.md` typically includes:

1. **Problem title** as heading (`### NNN.Problem-Name`)
2. **Solution sections** labeled `#### 解法1:`, `#### 解法2:` (Method 1, Method 2, etc.)
3. **Algorithm explanation** in Chinese — key ideas, state definitions for DP, complexity notes
4. **Mathematical formulas** using LaTeX-style inline notation
5. **Related problem references** — cross-links to similar LeetCode problems
6. **LeetCode link** at the bottom: `[Leetcode Link](https://leetcode.com/problems/...)`

Example structure:
```markdown
### 410.Split-Array-Largest-Sum

#### 解法1: DP
[Chinese explanation of the DP approach...]

转移方程是： dp[i][k]=min{j} ( max(dp[j][k-1],sum[i]-sum[j]) )

#### 解法2: Binary Search
[Chinese explanation of the binary search approach...]

[Leetcode Link](https://leetcode.com/problems/split-array-largest-sum)
```

---

## Master Index (Readme.md)

The root `Readme.md` is the master index of all problems. It:
- Groups problems by category with section headers
- Links each problem to its GitHub directory
- Annotates difficulty ratings:
  - `(E)` — Easy
  - `(E+)` — Easy-plus
  - `(M)` — Medium
  - `(M+)` — Medium-plus
  - `(H-)` — Hard-minus
  - `(H)` — Hard
  - `(H+)` — Hard-plus
  - `TBD` — Solution not yet added
- May group problems into sub-patterns using bullet points (e.g., `* Distinct Characters`)

---

## Adding a New Problem

When adding a new problem solution, follow this checklist:

1. **Identify the correct category directory** for the problem (may belong to multiple; pick the most relevant)
2. **Create the problem subdirectory**: `[Category]/[ZeroPaddedNumber].[Title-With-Hyphens]/`
3. **Add the solution file**: `[Number].[Title].cpp` or `.py`
4. **Add a `Readme.md`** explaining the approach in Chinese with the standard format
5. **Update root `Readme.md`** to include the new problem entry with its difficulty rating and link

---

## Development Workflow

### Git Branches
- `master` — main branch with all solutions
- Feature/work branches follow the pattern: `claude/[description]-[id]`

### Git Practices
- Commits are typically small and focused: one problem or one update at a time
- Common commit message patterns:
  - `Create [filename].cpp`
  - `Update Readme.md`
  - `Create Readme.md`

### No Build/Test Commands
There are no local build or test commands. Solutions are:
1. Written locally
2. Copied into LeetCode's online editor
3. Verified against LeetCode's test suite online

---

## Key Patterns and Algorithms

The repository serves as a reference for common algorithmic patterns. Frequently used templates include:

- **Binary Search**: Upper/lower bound templates in `Binary_Search/`
- **Union-Find**: Weighted union-find with path compression in `Union_Find/`
- **Segment Tree**: Range query templates in `Segment_Tree/`
- **Sliding Window / Two Pointers**: Pattern templates in `Two_Pointers/`
- **Trie**: Character trie templates in `Trie/`
- **Reusable templates**: See `Template/` directory for common algorithm skeletons

---

## Notes for AI Assistants

- **Language**: When generating new solutions, default to **C++** unless explicitly asked for Python
- **Format**: Always use the `class Solution { public: ... };` LeetCode format — no `main()`, no includes
- **Documentation**: Write `Readme.md` explanations in **Chinese**, following the established format
- **No over-engineering**: Solutions should be competitive-programming style — concise, algorithm-focused, no defensive programming
- **Multiple solutions**: It is common and encouraged to provide `_v2`, `_v3` variants with different approaches (e.g., DP vs. Binary Search)
- **Cross-referencing**: When a problem is related to others in the repo, mention those in the `Readme.md`
- **Difficulty ratings**: Use the repository's custom scale (E/E+/M/M+/H-/H/H+) when updating the master index
