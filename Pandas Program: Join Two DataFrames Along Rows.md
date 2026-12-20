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

# First DataFrame
df1 = pd.DataFrame({
    "Name": ["Aarav", "Diya"],
    "Subject": ["Math", "Physics"],
    "Score": [88, 92],
})

# Second DataFrame
df2 = pd.DataFrame({
    "Name": ["Rohan", "Meera"],
    "Subject": ["Chemistry", "Biology"],
    "Score": [79, 95],
})

# Join (concatenate) along rows and assign to a new DataFrame
combined_df = pd.concat([df1, df2], axis=0, ignore_index=True)

# Display the DataFrames
print("First DataFrame (df1):")
print(df1)

print("\nSecond DataFrame (df2):")
print(df2)

print("\nCombined DataFrame (Row-wise):")
print(combined_df)
```

## Output
```
First DataFrame (df1):
    Name  Subject  Score
0  Aarav     Math     88
1   Diya  Physics     92

Second DataFrame (df2):
    Name    Subject  Score
0  Rohan  Chemistry     79
1  Meera    Biology     95

Combined DataFrame (Row-wise):
    Name    Subject  Score
0  Aarav       Math     88
1   Diya    Physics     92
2  Rohan  Chemistry     79
3  Meera    Biology     95
```
## Result
The Pandas program successfully joins two DataFrames along rows (axis=0) into a new DataFrame using pd.concat([df1, df2], axis=0, ignore_index=True) and displays the combined result.
