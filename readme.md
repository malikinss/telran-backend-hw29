# HW29: DataFrame Categorical Converter

## 🧩 Task Definition

Write a Python module `converter.py` that provides utilities for converting categorical string values in a pandas DataFrame into sequential numeric values.

The module must include the following functions:

1. `enumerator(values: Iterable[str]) -> dict[str, int]`  
   Converts an iterable of strings into a dictionary mapping each unique value to a sequential integer.

2. `columns_mapper(columns: list[str], df: DataFrame) -> dict[str, dict[str, int]]`  
   Generates enumeration mappings for selected DataFrame columns.

3. `convert_x(df: DataFrame, mapper: dict[str, dict[str, int]]) -> DataFrame`  
   Converts categorical values in the DataFrame into numeric values using the provided mapper.

Additionally, write unit tests in `test_converter.py` to validate all functionality.

---

## 📝 Description

This project implements a small utility for preprocessing categorical data in pandas DataFrames.  
It is designed to convert string-based categorical columns into numeric representations suitable for further processing, such as machine learning tasks.

The solution follows a clean, functional approach and includes unit tests using Python’s built-in `unittest` framework.

---

## 🎯 Purpose

The purpose of this assignment is to:

-   Practice working with pandas DataFrames
-   Learn how to enumerate categorical values deterministically
-   Apply dictionary comprehensions and iterable processing
-   Write and run unit tests using `unittest`
-   Prepare tabular data for numerical analysis or ML pipelines

---

## ✨ Features

-   Enumerates categorical values while preserving order
-   Supports multiple DataFrame columns at once
-   Non-mutating DataFrame conversion (returns a copy)
-   Fully covered by unit tests
-   Simple and reusable API

---

## 🏗️ Architecture Overview

The project follows a minimal and clear structure:

```

src/
converter.py      # Core conversion logic
tests/
test_converter.py # Unit tests

```

Key concepts:

-   **Pure functions** for transformation
-   **Explicit typing** with `typing` and pandas types
-   **Test-driven validation** using `unittest`

---

## 🔍 How It Works

1. **`enumerator`**

    - Accepts an iterable of strings
    - Returns a dictionary mapping each value to its index

2. **`columns_mapper`**

    - Accepts a list of column names and a DataFrame
    - Extracts unique values per column
    - Applies `enumerator` to each column

3. **`convert_x`**
    - Takes the original DataFrame and mapper
    - Replaces categorical values using `Series.map`
    - Returns a new DataFrame with numeric values

---

## 📜 Output Example

Given the DataFrame:

```python
df = pd.DataFrame({
    "Company": ["Toyota", "Toyota", "Hundai", "Hundai", "Hundai"],
    "Model": ["Camry", "Corolla", "i10", "Elantra", "Kona"]
})
```

After conversion:

```python
{
  "Company": [0, 0, 1, 1, 1],
  "Model": [0, 1, 2, 3, 4]
}
```

---

## 📦 Usage

```python
from src.converter import enumerator, columns_mapper, convert_x

mapper = columns_mapper(["Company", "Model"], df)
df_converted = convert_x(df, mapper)
```

---

## 🚀 Usage Examples (HTTP)

Not applicable.
This is a pure Python utility module intended for local data processing.

---

## ✅ Dependencies

-   Python 3.10+
-   pandas
-   unittest (standard library)

Optional (development/testing):

-   mypy
-   VS Code Python extension

---

## 📊 Project Status

✔️ Assignment completed
✔️ All functions implemented
✔️ Unit tests passing
✔️ Ready for reuse and extension

---

## 📄 License

MIT License

---

## 🧮 Conclusion

This homework demonstrates a clean and testable approach to categorical data preprocessing in pandas.
The solution is minimal, readable, and suitable for use as a building block in data analysis or machine learning workflows.

---

Made with ❤️ and Python by **Sam Malikin**
