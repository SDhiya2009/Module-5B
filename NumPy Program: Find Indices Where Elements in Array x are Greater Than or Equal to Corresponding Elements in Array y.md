# # NumPy Program: Find Indices Where Elements in Array x are Greater Than or Equal to Corresponding Elements in Array y

## 🎯 Aim
The NumPy program successfully reads a 2D array from the user and sorts each column independently in ascending order using np.sort() with axis=0.

## 🧠 Algorithm
1. **Import NumPy**: Import the NumPy library.
2. **Define Arrays**: Define two NumPy arrays, `x` and `y`, with the same shape (i.e., same number of elements).
3. **Use Boolean Indexing**: 
   - `x > y` gives a boolean array where elements of `x` are greater than `y`.
   - `x == y` gives a boolean array where elements of `x` are equal to `y`.
4. **Find Indices**: Use `np.where()` to get the indices where the conditions `x >= y` are satisfied.
5. **Print Indices**: Print the indices where the condition holds true.

## 🧾 Program
```
import numpy as np

x = np.array([10, 4, 25, 8, 15])
y = np.array([10, 7, 12, 8, 20])

indices = np.where(x >= y)[0]

print("Array x:", x)
print("Array y:", y)
print("Indices where x >= y:", indices)
```


## Output
```
Array x: [10  4 25  8 15]
Array y: [10  7 12  8 20]
Indices where x >= y: [0 2 3]
```
## Result
The NumPy program successfully compares corresponding elements of arrays x and y using x >= y and finds the matching indices ([0 2 3]) using np.where(x >= y)[0].
