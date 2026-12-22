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

arr = np.array([[1, 2, 3],
                [4, 5, 6],
                [7, 8, 9]])

new_col = np.array([10, 20, 30])

arr = np.delete(arr, 1, axis=1)
arr = np.insert(arr, 1, new_col, axis=1)

print("Updated Array:")
print(arr)
```

## Output
<img width="156" height="120" alt="image" src="https://github.com/user-attachments/assets/f0d53d82-26dc-4145-b457-2f4218188018" />


## Result
# **NumPy Program: Replace the Second Column in a 2D Array**

## **🎯 Aim**

To write a NumPy program that deletes the second column from a given 2D array and inserts a new column at the same position.

## **🧠 Algorithm**

1. Import the NumPy library.
2. Create a 2D array.
3. Create a new column.
4. Use `np.delete()` to delete the second column (index 1).
5. Use `np.insert()` to insert the new column at index 1.
6. Print the updated array.

## **🧾 Program**

```
import numpy as nparr = np.array([[1, 2, 3],                [4, 5, 6],                [7, 8, 9]])new_col = np.array([10, 20, 30])arr = np.delete(arr, 1, axis=1)arr = np.insert(arr, 1, new_col, axis=1)print("Updated Array:")print(arr)
```

## **🖥️ Output**

```
Updated Array:
[[ 1 10  3]
 [ 4 20  6]
 [ 7 30  9]]
```

## **✅ Result**

Thus, the NumPy program to delete the second column and insert a new column at the same position was executed successfully.
