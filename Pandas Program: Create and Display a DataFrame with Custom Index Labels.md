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

# Dictionary containing column data (each list must have the same length)
data = {
    "Name": ["Aarav", "Diya", "Rohan", "Meera"],
    "Subject": ["Math", "Physics", "Chemistry", "Biology"],
    "Score": [88, 92, 79, 95],
}

# Custom row index labels
row_labels = ["Row1", "Row2", "Row3", "Row4"]

# Create DataFrame with custom row labels
df = pd.DataFrame(data, index=row_labels)

# Display the DataFrame
print("DataFrame with Custom Row Index Labels:")
print(df)
```

## Output
```
DataFrame with Custom Row Index Labels:
       Name    Subject  Score
Row1  Aarav       Math     88
Row2   Diya    Physics     92
Row3  Rohan  Chemistry     79
Row4  Meera    Biology     95
```
## Result
The Pandas program successfully creates a DataFrame from the given dictionary using pd.DataFrame() and applies custom row index labels via the index parameter before displaying the table.
