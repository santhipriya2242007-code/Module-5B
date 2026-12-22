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

arr = np.array([[9, 3, 7],
                [4, 8, 2],
                [6, 1, 5]])

print("Original Array:")
print(arr)

sorted_arr = np.sort(arr, axis=0)

print("Column-wise Sorted Array:")
print(sorted_arr)
```

## Output
<img width="227" height="232" alt="image" src="https://github.com/user-attachments/assets/bb02430b-d5b9-4b02-aca5-a1ffe9b99889" />

## Result
# **NumPy Program: Column-wise Sorting of a 2D Array**

## **🎯 Aim**

To write a NumPy program that sorts the elements in each column of a given 2D array in ascending order.

## **🧠 Algorithm**

1. Import the NumPy library.
2. Create a 2D array.
3. Use `np.sort()` with `axis=0` to sort each column.
4. Store the sorted array in a new variable.
5. Print the original and sorted arrays.

## **🧾 Program**

```
import numpy as nparr = np.array([[9, 3, 7],                [4, 8, 2],                [6, 1, 5]])print("Original Array:")print(arr)sorted_arr = np.sort(arr, axis=0)print("Column-wise Sorted Array:")print(sorted_arr)
```

## **🖥️ Output**

```
Original Array:
[[9 3 7]
 [4 8 2]
 [6 1 5]]

Column-wise Sorted Array:
[[4 1 2]
 [6 3 5]
 [9 8 7]]
```

## **✅ Result**

Thus, the NumPy program to sort the elements of a 2D array column-wise in ascending order was executed successfully.
