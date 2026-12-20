# NumPy Program: Column-wise Sorting of a 2D Array

## 🎯 Aim
To write a **NumPy** program that sorts the elements in each column of a given 2D array in ascending order.

## 🧠 Algorithm

1. **Import NumPy**: Start by importing the NumPy library.
2. **Get Input**: Accept a 2D NumPy array from the user.
3. **Sort Column-wise**: Use the `np.sort()` function with `axis=0` to sort each column in ascending order.
4. **Store Result**: Store the sorted result in a new array.
5. **Display Output**: Print the original array and the column-wise sorted array.

## 🧾 Program
```
import numpy as np

# Accept number of rows and columns from the user
rows = int(input("Enter the number of rows: "))
cols = int(input("Enter the number of columns: "))

# Accept 2D array elements row by row
elements = []
print(f"Enter {rows * cols} elements row-wise:")
for i in range(rows):
  row_vals = list(map(int, input(f"Row {i + 1}: ").split()))
  if len(row_vals) != cols:
    raise ValueError(f"Expected {cols} elements, got {len(row_vals)}.")
  elements.append(row_vals)

# Convert input into a 2D NumPy array
arr = np.array(elements)

# Sort elements in each column (axis=0) in ascending order
sorted_arr = np.sort(arr, axis=0)

# Display output
print("\nOriginal 2D Array:")
print(arr)

print("\nColumn-wise Sorted 2D Array (Ascending):")
print(sorted_arr)
```

## Output
```
Enter the number of rows: 3
Enter the number of columns: 3
Enter 9 elements row-wise:
Row 1: 45 12 89
Row 2: 18 67 23
Row 3: 72 34 56

Original 2D Array:
[[45 12 89]
 [18 67 23]
 [72 34 56]]

Column-wise Sorted 2D Array (Ascending):
[[18 12 23]
 [45 34 56]
 [72 67 89]]
```
## Result
The NumPy program successfully reads a 2D array from the user and sorts each column independently in ascending order using np.sort() with axis=0.
