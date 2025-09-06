# Binary Search

## Description
This program demonstrates the **Binary Search algorithm** in C++. It works only with **sorted arrays** and efficiently finds a target element by repeatedly dividing the array into halves. 

`low` and `high` mark the current search range, while `mid` is calculated as `(low + high)/2`. If the target is smaller than `arr[mid]`, `high = mid - 1` to search the left half; if the target is larger, `low = mid + 1` to search the right half. This process repeats until the element is found or the search range becomes invalid.

## Key Points
- Works only on sorted arrays.
- Reduces the number of comparisons compared to linear search.
- Efficient for large datasets.
- Uses `low`, `high`, and `mid` pointers to narrow the search range.
