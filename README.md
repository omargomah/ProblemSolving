<div align="center">

# 🧠 ProblemSolving

**My Data Structures & Algorithms practice, solved in C#**

Working through the classic interview problem list topic by topic, from Arrays & Hashing up to LRU Cache and Merge K Sorted Lists.

![Language](https://img.shields.io/badge/language-C%23-239120?logo=csharp&logoColor=white)
![.NET](https://img.shields.io/badge/.NET-8.0-512BD4?logo=dotnet&logoColor=white)
![Problems](https://img.shields.io/badge/problems%20solved-36-brightgreen)
![Topics](https://img.shields.io/badge/topics-5%20done-blue)
![Status](https://img.shields.io/badge/status-in%20progress-orange)

</div>

---

## 📑 Table of Contents

- [About](#-about)
- [Progress](#-progress)
- [Project Structure](#-project-structure)
- [Getting Started](#-getting-started)
- [How to Run a Specific Solution](#-how-to-run-a-specific-solution)
- [Solved Problems](#-solved-problems)
  - [1. Arrays & Hashing](#1-arrays--hashing)
  - [2. Two Pointers](#2-two-pointers)
  - [3. Stack](#3-stack)
  - [4. Binary Search](#4-binary-search)
  - [5. Linked List](#5-linked-list)
  - [Bonus: Data Structure Implementations](#-bonus-data-structure-implementations)
- [Techniques Used](#-techniques-used)
- [Timeline](#-timeline)
- [Roadmap](#-roadmap)
- [Known Issues / TODO](#-known-issues--todo)
- [Author](#-author)

---

## 📖 About

This repository holds my solutions to common **algorithm and data structure problems**, grouped by topic. I'm using it to:

- Build strong problem-solving skills for **technical interviews**
- Practice writing clean, efficient **C#** code
- Learn the core patterns (hashing, two pointers, monotonic stack, binary search on the answer, fast & slow pointers, and more)
- Track my progress over time

Each solution is a `public static` method grouped inside a topic class (for example `SolutionStack`, `SolutionBinarySearch`) and wrapped in a `#region` so it's easy to find in Visual Studio. When I wrote more than one approach, I kept the earlier ones (commented out or as a separate method) so you can compare them.

---

## 📊 Progress

| # | Topic | Solved | Status |
|:-:|-------|:------:|:------:|
| 1 | Arrays & Hashing | 9 | ✅ Done |
| 2 | Two Pointers | 5 | ✅ Done |
| 3 | Stack | 6 | ✅ Done |
| 4 | Binary Search | 6 | ✅ Done |
| 5 | Linked List | 10 | ✅ Done |
| ➕ | Data Structure Design (Dynamic Array) | 1 | ✅ Done |
| | **Total** | **37** | |

---

## 🗂 Project Structure

```
ProblemSolving/
├── README.md
└── ProblemSolving/
    ├── ProblemSolving.sln              # Visual Studio solution
    └── ProblemSolving/
        ├── ProblemSolving.csproj       # .NET 8 console app
        └── Program.cs                  # All solutions live here
```

Inside `Program.cs`, the code is organized like this:

```
namespace ProblemSolving
├── class Program
│   ├── Main()                          # Playground / test runner
│   ├── SolutionArrayAndHashing         # Topic 1
│   ├── SolutionTwoPointer              # Topic 2
│   ├── SolutionStack                   # Topic 3
│   ├── SolutionBinarySearch            # Topic 4  (+ TimeMap class)
│   └── SolutionLinkedList              # Topic 5  (+ ListNode, Node, DoubleNode, LRUCache)
├── class DynamicArray                  # Bonus design problem
└── class MinStack                      # Stack design problem
```

---

## 🚀 Getting Started

### Prerequisites

- [.NET 8 SDK](https://dotnet.microsoft.com/download/dotnet/8.0)
- Any editor: **Visual Studio 2022**, **VS Code** (with the C# extension), or **JetBrains Rider**

### Clone & Run

```bash
git clone https://github.com/omargomah/ProblemSolving.git
cd ProblemSolving/ProblemSolving/ProblemSolving
dotnet run
```

Or open `ProblemSolving/ProblemSolving.sln` in Visual Studio and press **F5**.

### Current Demo Output

`Main()` currently runs **Merge K Sorted Linked Lists** on `[1,4,5]`, `[1,3,4]`, `[2,6]`:

```
1 1 2 3 4 4 5 6
```

---

## ▶ How to Run a Specific Solution

Open `Program.cs`, replace the body of `Main()` with the call you want to test, then `dotnet run`:

```csharp
static void Main(string[] args)
{
    // Arrays & Hashing
    int[] result = SolutionArrayAndHashing.TwoSum(new[] { 2, 7, 11, 15 }, 9);
    Console.WriteLine(string.Join(", ", result));               // 0, 1

    // Stack
    Console.WriteLine(SolutionStack.IsValid("([]{})"));         // True

    // Binary Search
    Console.WriteLine(SolutionBinarySearch.MinEatingSpeed(new[] { 3, 6, 7, 11 }, 8)); // 4

    // Design
    var cache = new SolutionLinkedList.LRUCache(2);
    cache.Put(1, 10);
    cache.Put(2, 20);
    Console.WriteLine(cache.Get(1));                            // 10
}
```

---

## ✅ Solved Problems

> **Notation:** `n` = input size, `k` = number of lists / top-k value, `m` = second input size.

### 1. Arrays & Hashing

Class: `SolutionArrayAndHashing`

| # | Problem | Method | Approach | Time | Space |
|:-:|---------|--------|----------|:----:|:-----:|
| 1 | Contains Duplicate | `hasDuplicate` | HashSet lookup | O(n) | O(n) |
| 2 | Valid Anagram | `IsAnagram` | 26-letter frequency array | O(n) | O(1) |
| 3 | Two Sum | `TwoSum` | HashMap of `value → index` (one pass). An earlier sort + two-pointer version is kept as a comment | O(n) | O(n) |
| 4 | Group Anagrams | `GroupAnagrams` | Sorted string as dictionary key | O(n · k log k) | O(n · k) |
| 5 | Top K Frequent Elements | `TopKFrequent` | Frequency map, then sort by count | O(n log n) | O(n) |
| 6 | Encode and Decode Strings | `Encode` / `Decode` | Join and split on a delimiter | O(n) | O(n) |
| 7 | Product of Array Except Self | `ProductExceptSelf` | Prefix and suffix product arrays | O(n) | O(n) |
| 8 | Valid Sudoku | `IsValidSudoku` | HashSets for rows, columns and 3×3 boxes | O(1)* | O(1)* |
| 9 | Longest Consecutive Sequence | `LongestConsecutive` | HashSet, count only from sequence starts | O(n) | O(n) |

<sub>*The board is always 9×9, so the work is constant.</sub>

### 2. Two Pointers

Class: `SolutionTwoPointer`

| # | Problem | Method | Approach | Time | Space |
|:-:|---------|--------|----------|:----:|:-----:|
| 1 | Valid Palindrome | `IsPalindrome` | Left/right pointers, skip non-alphanumeric characters | O(n) | O(n) |
| 2 | Two Sum II (Sorted Input) | `TwoSum` | Converging pointers on a sorted array | O(n) | O(1) |
| 3 | 3Sum | `ThreeSum` | Fix one number, hash lookup for the pair, de-duplicate triplets | O(n²) | O(n) |
| 4 | Container With Most Water | `MaxArea` | Move the shorter wall inward, skipping walls that can't help | O(n) | O(1) |
| 5 | Trapping Rain Water | `Trap` | Two pointers tracking `maxLeft` / `maxRight` | O(n) | O(1) |

> 💡 `TrapCase` is an earlier attempt that I kept for reference. I misread the problem at first; the code works for a different case.

### 3. Stack

Class: `SolutionStack` (+ standalone `MinStack` class)

| # | Problem | Method | Approach | Time | Space |
|:-:|---------|--------|----------|:----:|:-----:|
| 1 | Valid Parentheses | `IsValid` | Stack + closing-to-opening bracket map | O(n) | O(n) |
| 2 | Min Stack | `MinStack` class | Linked nodes that each store the running minimum | O(1) per op | O(n) |
| 3 | Evaluate Reverse Polish Notation | `EvalRPN` | Operand stack | O(n) | O(n) |
| 4 | Daily Temperatures | `DailyTemperatures` | Monotonic decreasing stack, scanned right to left | O(n) | O(n) |
| 5 | Car Fleet | `CarFleet` | Sort by position, stack of arrival times | O(n log n) | O(n) |
| 6 | Largest Rectangle in Histogram | `LargestRectangleArea` | Monotonic stack of `(height, startIndex)` | O(n) | O(n) |

### 4. Binary Search

Class: `SolutionBinarySearch`

| # | Problem | Method | Approach | Time | Space |
|:-:|---------|--------|----------|:----:|:-----:|
| 1 | Binary Search | `Search` | Classic iterative binary search | O(log n) | O(1) |
| 2 | Search a 2D Matrix | `SearchMatrix` | Binary search the row, then the column | O(log m + log n) | O(1) |
| 3 | Koko Eating Bananas | `MinEatingSpeed` | Binary search on the answer (eating speed) | O(n log max) | O(1) |
| 4 | Find Minimum in Rotated Sorted Array | `FindMin` | Binary search toward the unsorted half | O(log n) | O(1) |
| 5 | Time Based Key-Value Store | `TimeMap` class | Per-key list of `(timestamp, value)` + binary search | `Set` O(1), `Get` O(log n) | O(n) |
| 6 | Median of Two Sorted Arrays | `FindMedianSortedArrays` | Binary search on the partition point | O(log(m + n)) | O(1) |

### 5. Linked List

Class: `SolutionLinkedList` (includes `ListNode`, `Node`, `DoubleNode`)

| # | Problem | Method | Approach | Time | Space |
|:-:|---------|--------|----------|:----:|:-----:|
| 1 | Reverse Linked List | `ReverseList` | Iterative pointer reversal | O(n) | O(1) |
| 2 | Merge Two Sorted Lists | `MergeTwoLists` | Walk both lists and build a new merged list | O(n + m) | O(n + m) |
| 3 | Linked List Cycle | `HasCycle` / `HasCycleWithoutHashSet` | HashSet of visited nodes / Floyd's fast & slow pointers | O(n) | O(n) / **O(1)** |
| 4 | Reorder List | `ReorderList` | Store nodes in a list, relink from both ends | O(n) | O(n) |
| 5 | Remove Nth Node From End | `RemoveNthFromEnd` | Two pointers with an `n`-node gap, one pass | O(n) | O(1) |
| 6 | Copy List with Random Pointer | `copyRandomList` / `copyRandomListV2` | Index lookup / HashMap from old node to new node | O(n²) / **O(n)** | O(n) |
| 7 | Add Two Numbers | `AddTwoNumbers` | Digit-by-digit addition with carry | O(max(n, m)) | O(max(n, m)) |
| 8 | Find the Duplicate Number | `FindDuplicate` | Floyd's cycle detection on array indices | O(n) | O(1) |
| 9 | LRU Cache | `LRUCache` class | HashMap + doubly linked list | O(1) per op | O(capacity) |
| 10 | Merge K Sorted Lists | `MergeKLists` | Pick the smallest head each round | O(N · k) | O(1) |

### ➕ Bonus: Data Structure Implementations

| Structure | Class | Operations | Notes |
|-----------|-------|------------|-------|
| Dynamic Array | `DynamicArray` | `Get`, `Set`, `PushBack`, `PopBack`, `GetSize`, `GetCapacity` | Doubles its capacity when full, so `PushBack` is O(1) amortized |
| Min Stack | `MinStack` | `Push`, `Pop`, `Top`, `GetMin` | All operations O(1) |

---

## 🧩 Techniques Used

| Pattern | Where it shows up |
|---------|-------------------|
| **Hashing (HashSet / Dictionary)** | Contains Duplicate, Two Sum, Group Anagrams, Longest Consecutive, 3Sum, Copy Random List, LRU Cache |
| **Frequency counting** | Valid Anagram, Top K Frequent |
| **Prefix / suffix arrays** | Product of Array Except Self |
| **Two pointers** | Valid Palindrome, Two Sum II, Container With Most Water, Trapping Rain Water, Remove Nth From End |
| **Monotonic stack** | Daily Temperatures, Largest Rectangle in Histogram, Car Fleet |
| **Binary search on the answer** | Koko Eating Bananas |
| **Binary search on a partition** | Median of Two Sorted Arrays |
| **Fast & slow pointers (Floyd)** | Linked List Cycle, Find the Duplicate Number |
| **Doubly linked list + HashMap** | LRU Cache |
| **Amortized resizing** | Dynamic Array |

---

## 🗓 Timeline

Based on the commit history:

| Date | Milestone |
|------|-----------|
| **Feb 4, 2026** | Repository created, first commit |
| **Feb 8, 2026** | Finished **Arrays & Hashing**, started **Two Pointers** |
| **Feb 13, 2026** | Finished **Two Pointers**, started **Stack** |
| **Feb 22, 2026** | Finished **Stack**, started **Binary Search** |
| **Feb – Apr 2026** | Finished **Binary Search** and **Linked List** |
| **Apr 24, 2026** | Latest update (Merge K Sorted Lists, LRU Cache) |

---

## 🛣 Roadmap

- [x] Arrays & Hashing
- [x] Two Pointers
- [x] Stack
- [x] Binary Search
- [x] Linked List
- [ ] Sliding Window
- [ ] Trees
- [ ] Tries
- [ ] Heap / Priority Queue
- [ ] Backtracking
- [ ] Graphs
- [ ] Advanced Graphs
- [ ] 1-D Dynamic Programming
- [ ] 2-D Dynamic Programming
- [ ] Greedy
- [ ] Intervals
- [ ] Math & Geometry
- [ ] Bit Manipulation

---

## 🐞 Known Issues / TODO

Things I've spotted and plan to fix:

- [ ] **Valid Sudoku**: the 3×3 box loop runs `i < 2` / `j < 2`, so it only checks 4 of the 9 boxes. It should be `i < 3` / `j < 3`.
- [ ] **Time Based Key-Value Store**: `mid = (l + r) / 1` should be `/ 2`.
- [ ] **Copy List with Random Pointer (v1)**: the inner loop increments `i` instead of `j`.
- [ ] **Encode / Decode Strings**: splitting on a space fails when a string contains a space. Switch to length-prefix encoding (`"4#word"`).
- [ ] **Merge K Sorted Lists**: upgrade to a `PriorityQueue` (O(N log k)) or divide & conquer.
- [ ] Split `Program.cs` into one file per topic.
- [ ] Add an xUnit test project.
- [ ] Add a `.gitignore` for `bin/`, `obj/` and `.vs/`.

---

## 👤 Author

**Omar Gomaa**

- GitHub: [@omargomah](https://github.com/omargomah)

If this repo helps you, consider giving it a ⭐!

---

<div align="center">
<sub>Built with ❤️ and lots of practice in C#.</sub>
</div>
