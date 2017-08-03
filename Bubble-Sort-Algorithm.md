**Bubble Sort Algorithm**

***
**Illustration :** 

![](https://github.com/ypavanchowdary/Sorts/blob/master/images/bubble-sort1.png)

**Worst and Average Case Time Complexity:** O(n*n). The worst case occurs when an array is reverse sorted.

**Best Case Time Complexity:** O(n). Best case occurs when an array is already sorted.

**Auxiliary Space:** O(1)

**Boundary Cases:** Bubble sort takes minimum time (Order of n) when elements are already sorted.

**Sorting In Place:** Yes

**Stable:** Yes

Due to its simplicity, bubble sort is often used to introduce the concept of a sorting algorithm.
In computer graphics, it is popular for its capability to detect a very small error (like a swap of just two elements) in almost-sorted arrays and fix it with just linear complexity (2n). For example, it is used in a polygon filling algorithm, where bounding lines are sorted by their x coordinate at a specific scan line (a line parallel to x axis) and with incrementing y their order changes (two elements are swapped) only at intersections of two lines


**How to implement it recursively?**

Recursive Bubble Sort has no performance/implementation advantages, but can be a good question to check one’s understanding of Bubble Sort and recursion.
If we take a closer look at Bubble Sort algorithm, we can notice that in the first pass, we move the largest element to end (Assuming sorting in increasing order). In the second pass, we move the second largest element to second last position and so on.

**Recursion Idea:**

Base Case: If the array size is 1, return.

Do One Pass of normal Bubble Sort. This pass fixes the last element of the current subarray.

Recur for all elements except last of the current subarray.
