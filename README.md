# 📊 Sorting Algorithms in Java

A collection of fundamental sorting algorithm implementations written in Java. This module demonstrates clean, beginner-friendly code along with time and space complexity analyses.

---

## 📂 Included Algorithms

Here are the algorithms included in this directory:

### 1. 🫧 Bubble Sort (`Bubble_Sort.java`)
Repeatedly steps through the list, compares adjacent elements, and swaps them if they are in the wrong order.
* **Best Case Time:** $O(n)$
* **Average / Worst Case Time:** $O(n^2)$
* **Space Complexity:** $O(1)$ (In-place)

---

### 2. 🃏 Insertion Sort (`Insertion_Sort.java`)
Builds the final sorted array one item at a time by picking the current element and inserting it into its correct position among the already-sorted elements.
* **Best Case Time:** $O(n)$
* **Average / Worst Case Time:** $O(n^2)$
* **Space Complexity:** $O(1)$ (In-place)

---

### 3. 🎯 Selection Sort (`Selection_Sort.java`)
Repeatedly finds the minimum element from the unsorted part of the array and puts it at the beginning.
* **Best / Average / Worst Case Time:** $O(n^2)$
* **Space Complexity:** $O(1)$ (In-place)

---

## ⚡ Quick Summary Table

| Algorithm | Best Time | Average Time | Worst Time | Space | Stable? |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Bubble Sort** | $O(n)$ | $O(n^2)$ | $O(n^2)$ | $O(1)$ | Yes |
| **Insertion Sort** | $O(n)$ | $O(n^2)$ | $O(n^2)$ | $O(1)$ | Yes |
| **Selection Sort** | $O(n^2)$ | $O(n^2)$ | $O(n^2)$ | $O(1)$ | No |

---

## 💻 How to Run

1. Open terminal and navigate to the `Sorting` directory:
   ```bash
   cd Sorting