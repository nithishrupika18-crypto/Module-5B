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

# Example 2D array (you can replace this with user input)
arr = np.array([[9, 2, 7],
                [4, 8, 1],
                [6, 3, 5]])

print("Original array:")
print(arr)

# Sort each column in ascending order (axis=0 sorts down the columns)
sorted_arr = np.sort(arr, axis=0)

print("\nColumn-wise sorted array:")
print(sorted_arr)
```

## Output
<img width="1377" height="201" alt="image" src="https://github.com/user-attachments/assets/bba70cee-68d1-42cf-85a9-e6984b3040af" />

## Result
The given program is executed
