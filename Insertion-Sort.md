**Algorithm**

// Sort an arr[] of size n
insertionSort(arr, n)
Loop from i = 1 to n-1.
……a) Pick element arr[i] and insert it into sorted sequence arr[0…i-1]

**Example: **

![](https://github.com/ypavanchowdary/Sorts/blob/master/images/insertion-sort.png)

**Time Complexity:** O(n*n)

**Auxiliary Space:** O(1)

**Boundary Cases:** Insertion sort takes maximum time to sort if elements are sorted in reverse order. And it takes minimum time (Order of n) when elements are already sorted.

**Algorithmic Paradigm:** Incremental Approach

**Sorting In Place:** Yes

**Stable:** Yes

**Online:** Yes

**Uses:** Insertion sort is used when the number of elements is small. It can also be used when input array is almost sorted, only a few elements are misplaced in a complete big array. 

