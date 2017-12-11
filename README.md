# Bubble Sort in Java

Sort an integer array in ascending order by comparing adjacent values and swapping them when the left one is larger. Each pass moves the largest remaining value to the end of the unsorted prefix. The next pass can skip that position. A pass with no swaps means the array is already sorted.

For example, the first pass over `[3, 2, 1]` swaps 3 with 2, then 3 with 1, leaving `[2, 1, 3]`. The next pass swaps 2 with 1. Equal values never swap with each other, so the sort is stable.

## Big O complexity

| Case | Time |
| --- | --- |
| Best case, already sorted | O(n) |
| Average case, random ordering | O(n²) |
| Worst case, reverse sorted | O(n²) |

The algorithm sorts in place using **O(1) auxiliary space**. For n elements in reverse order, it makes n(n − 1)/2 comparisons. For an already-sorted array of at least two elements, it makes just n − 1 comparisons.

## Run

```sh
javac BubbleSort.java
java BubbleSort
```

Expected output

```text
[-2, 0, 4, 4, 5]
```
