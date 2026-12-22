# Pandas Program: Create and Display a DataFrame with Custom Index Labels

## 🎯 Aim

To create and display a **DataFrame** using the **Pandas** library in Python from a given dictionary, and apply specific index labels to the rows.

---

## 🧠 Algorithm

1. **Import Libraries**: Import the required libraries – `pandas` and `numpy`.
2. **Create Dictionary**: Define a dictionary `exam_data` with keys: `'name'`, `'score'`, `'attempts'`, and `'qualify'`.
3. **Index Labels**: Create a list of custom index labels called `labels`.
4. **Create DataFrame**: Use `pd.DataFrame()` to create the DataFrame by passing the dictionary and index labels.
5. **Display Output**: Display the DataFrame using `print()` or by simply calling the DataFrame variable.

---

## 💻 Program
```
import pandas as pd
import numpy as np

exam_data = {
    'name': ['Anu', 'Bala', 'Charan', 'David'],
    'score': [12.5, 9, 16.5, np.nan],
    'attempts': [1, 3, 2, 3],
    'qualify': ['yes', 'no', 'yes', 'no']
}

labels = ['a', 'b', 'c', 'd']

df = pd.DataFrame(exam_data, index=labels)

print(df)
```

## Output
<img width="335" height="137" alt="image" src="https://github.com/user-attachments/assets/5428a456-06a8-40ac-b038-88bf402858ea" />


## Result
# **Pandas Program: Create and Display a DataFrame with Custom Index Labels**

## **🎯 Aim**

To create and display a DataFrame using the Pandas library from a dictionary and apply custom index labels to the rows.

## **🧠 Algorithm**

1. Import Pandas and NumPy libraries.
2. Create a dictionary named `exam_data`.
3. Define custom index labels using a list.
4. Create a DataFrame using `pd.DataFrame()`.
5. Display the DataFrame.

## **💻 Program**

```
import pandas as pdimport numpy as npexam_data = {    'name': ['Anu', 'Bala', 'Charan', 'David'],    'score': [12.5, 9, 16.5, np.nan],    'attempts': [1, 3, 2, 3],    'qualify': ['yes', 'no', 'yes', 'no']}labels = ['a', 'b', 'c', 'd']df = pd.DataFrame(exam_data, index=labels)print(df)
```

## **🖥️ Output**

```
     name  score  attempts qualify
a     Anu   12.5         1     yes
b    Bala    9.0         3      no
c  Charan   16.5         2     yes
d   David    NaN         3      no
```

## **✅ Result**

Thus, the Pandas program to create and display a DataFrame with custom index labels was executed successfully.
