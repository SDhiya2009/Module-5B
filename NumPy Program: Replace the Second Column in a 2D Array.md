# NumPy Program: Replace the Second Column in a 2D Array

## 🎯 Aim
To write a **NumPy** program that deletes the second column from a given 2D array and inserts a new column at the same position.

## 🧠 Algorithm
1. **Import NumPy**: Start by importing the NumPy library.
2. **Get Input**: Get a 2D NumPy array and a new column (as another array) from the user.
3. **Delete Column**: Use `np.delete()` to remove the second column (index 1) from the original array.
4. **Insert Column**: Use `np.insert()` to insert the new column at the second column's original position.
5. **Display Result**: Print the updated array with the replaced column.

## 🧾 Program
```
import numpy as np

# Read dimensions of the 2D array
rows = int(input("Enter the number of rows: "))
cols = int(input("Enter the number of columns: "))

if cols < 2:
  raise ValueError("The 2D array must have at least 2 columns.")

# Read 2D array elements row-wise
elements = []
print(f"Enter {rows * cols} elements row-wise:")
for i in range(rows):
  row_vals = list(map(int, input(f"Row {i + 1}: ").split()))
  if len(row_vals) != cols:
    raise ValueError(f"Expected {cols} elements, got {len(row_vals)}.")
  elements.append(row_vals)

arr = np.array(elements)

# Read the replacement column elements
new_col_vals = list(
    map(int, input(f"Enter {rows} elements for the new column: ").split())
)
if len(new_col_vals) != rows:
  raise ValueError(f"Expected {rows} elements, got {len(new_col_vals)}.")

new_col = np.array(new_col_vals)

# Delete the second column (index 1) along axis=1
arr_without_col1 = np.delete(arr, 1, axis=1)

# Insert the new column at index 1 along axis=1
updated_arr = np.insert(arr_without_col1, 1, new_col, axis=1)

# Display the result
print("\nOriginal 2D Array:")
print(arr)

print("\nUpdated 2D Array (Second Column Replaced):")
print(updated_arr)
```
## Output
```
Enter the number of rows: 3
Enter the number of columns: 3
Enter 9 elements row-wise:
Row 1: 10 20 30
Row 2: 40 50 60
Row 3: 70 80 90
Enter 3 elements for the new column: 99 88 77

Original 2D Array:
[[10 20 30]
 [40 50 60]
 [70 80 90]]

Updated 2D Array (Second Column Replaced):
[[10 99 30]
 [40 88 60]
 [70 77 90]]
```
## Result
The NumPy program successfully deletes the second column (index 1) from the given 2D array using np.delete(..., 1, axis=1) and inserts the new column at index 1 using np.insert(..., 1, new_col, axis=1).
