## 🧱 Main Class: `DataFrame`

The `DataFrame` class is the central data structure in **Fahmatrix**, inspired by Python’s pandas. It allows developers to work with tabular data in a clean, intuitive, and flexible way entirely within Java. The class is designed for operations such as importing CSV files, printing data, selecting rows/columns, and generating simple statistical summaries — all without any external dependencies.

---

### 📥 Data Input

#### `readCSV(String filePath)`
Loads a CSV or TSV file into the DataFrame. It parses headers as column names and uses the row order as index.
- **Use Case:** Quickly load data for analysis.
- **Note:** Make sure the file path is correct before calling.

#### `addColumn(String name, List<Object> data)`
Adds a new column to the existing DataFrame.
- **Use Case:** Manually create a DataFrame or append computed columns.

---

### 👁️ Data Viewing & Display

#### `print()`
Prints the DataFrame in a clean tabular format to the console.
- **Use Case:** Preview your data easily without needing a GUI.

#### `head()` and `head(int n)`
Returns the top 5 rows (or top `n` rows) of the DataFrame as a new DataFrame object.
- **Use Case:** Quick peek at how the data starts.

#### `tail()` and `tail(int n)`
Returns the last 5 rows (or last `n` rows) of the DataFrame as a new DataFrame object.
- **Use Case:** Check how the dataset ends or verify appended data.

---

### 🔍 Data Selection

#### `getColumn(String name)`
Returns a `Series` object containing all values in the specified column.
- **Use Case:** Work with one column for transformations or statistics.

---

### 📊 Data Summary

#### `describe()`
Prints a summary of the numeric columns, including:
- Count of non-null values
- Minimum and maximum
- Mean and standard deviation
- Quartiles (25%, 50%, 75%)

- **Use Case:** Get a quick statistical profile of the dataset.

---

### 🧪 Construction & Custom Indexing

#### Constructors:
- `DataFrame()` – creates an empty DataFrame
- `DataFrame(List<String> index)` – creates a DataFrame with custom row labels
- `DataFrame(List<String> index, Map<String, List<Object>> columns)` – full control over initial structure

These allow both dynamic data loading and static/manual table creation.

---

### ✅ Example Usage
```java
DataFrame df = new DataFrame();
df.readCSV("data.csv");
df.print();
df.describe();
```

---

Explore how to manipulate individual columns using the [`Series`](./Series) class next.
