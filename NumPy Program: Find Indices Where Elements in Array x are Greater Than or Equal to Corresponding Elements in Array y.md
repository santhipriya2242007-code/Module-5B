<img width="507" height="37" alt="image" src="https://github.com/user-attachments/assets/490f41c7-ecf8-48b1-960b-78ae842baf7b" /># # NumPy Program: Find Indices Where Elements in Array x are Greater Than or Equal to Corresponding Elements in Array y

## 🎯 Aim
To write a Python program using **NumPy** that finds the indices where elements in array `x` are greater than or equal to their corresponding elements in array `y`.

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

x = np.array([1, 2, 3, 4, 5])
y = np.array([0, 2, 4, 3, 5])

indices = np.where(x >= y)

print("Indices where x >= y:", indices)
```

## Output
<img width="420" height="37" alt="image" src="https://github.com/user-attachments/assets/659f9b56-20f5-41c4-8b30-e141d45ca49e" />

## Result
# **NumPy Program: Find Indices Where Elements in Array x are Greater Than or Equal to Corresponding Elements in Array y**

## **🎯 Aim**

To write a Python program using NumPy to find the indices where elements in array `x` are greater than or equal to the corresponding elements in array `y`.

## **🧠 Algorithm**

1. Import the NumPy library.
2. Define two arrays `x` and `y`.
3. Compare the elements using `x >= y`.
4. Use `np.where()` to find the matching indices.
5. Print the indices.

## **🧾 Program**

```
import numpy as npx = np.array([1, 2, 3, 4, 5])y = np.array([0, 2, 4, 3, 5])indices = np.where(x >= y)print("Indices where x >= y:", indices)
```

## **🖥️ Output**

<img width="430" height="42" alt="image" src="https://github.com/user-attachments/assets/9c0a3956-b99a-4912-a77d-aad52e968681" />

## **✅ Result**

Thus, the NumPy program to find the indices where elements in array `x` are greater than or equal to corresponding elements in array `y` was executed successfully.

