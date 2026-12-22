# 🧪 Pandas Program: Join Two DataFrames Along Rows

## 🎯 AIM

To write a Python program using Pandas to **join two DataFrames along rows** (row-wise concatenation) and assign all data to a new DataFrame.

---

## 🧠 ALGORITHM

1. **Import Libraries**: Import the `pandas` library.
2. **Create First DataFrame**: Use a dictionary to create `student_data1`.
3. **Create Second DataFrame**: Use another dictionary to create `student_data2`.
4. **Concatenate DataFrames**: Use `pd.concat()` with `axis=0` to concatenate both DataFrames row-wise.
5. **Display Result**: Print the new combined DataFrame.

---

## 💻 Program
```
import pandas as pd

student_data1 = pd.DataFrame({
    'Student': ['Anu', 'Bala'],
    'Marks': [85, 90]
})

student_data2 = pd.DataFrame({
    'Student': ['Charan', 'David'],
    'Marks': [88, 95]
})

result = pd.concat([student_data1, student_data2], axis=0)

print(result)
```

## Output
<img width="192" height="147" alt="image" src="https://github.com/user-attachments/assets/2fdd637f-10da-47de-8b02-09308640d2f5" />

## Result
# **Pandas Program: Join Two DataFrames Along Rows**

## **🎯 AIM**

To write a Python program using Pandas to join two DataFrames along rows and store the result in a new DataFrame.

## **🧠 ALGORITHM**

1. Import the Pandas library.
2. Create the first DataFrame named `student_data1`.
3. Create the second DataFrame named `student_data2`.
4. Use `pd.concat()` with `axis=0` to join both DataFrames row-wise.
5. Display the combined DataFrame.

## **💻 Program**

```
import pandas as pdstudent_data1 = pd.DataFrame({    'Student': ['Anu', 'Bala'],    'Marks': [85, 90]})student_data2 = pd.DataFrame({    'Student': ['Charan', 'David'],    'Marks': [88, 95]})result = pd.concat([student_data1, student_data2], axis=0)print(result)
```

## **🖥️ Output**

```
  Student  Marks
0     Anu     85
1    Bala     90
0  Charan     88
1   David     95
```

## **✅ Result**

Thus, the Pandas program to join two DataFrames along rows using `pd.concat()` was executed successfully.
