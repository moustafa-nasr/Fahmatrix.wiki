## 🔹 Main Class: `Series`

The `Series` class in **Fahmatrix** represents a single column of data — including both its values and associated index. Inspired by the one-dimensional structure in Python’s pandas, `Series` provides a convenient way to analyze, transform, and summarize columnar data independently from the full table.

Use `Series` to explore a single field, perform numeric operations, and even run parallel transformations — all with clean Java code and no external libraries.

---

### 🏗️ Construction

#### Constructor
```java
Series(List<Object> values, List<String> index)
```
Creates a new Series object with custom values and labeled index.

- **Use Case:** Manually construct a column or extract and manipulate one from a `DataFrame`.

---

### 🔍 Access & Inspection

#### `get(int position)`
Returns the value at the specified index (by position).
- **Use Case:** Direct access to elements when iterating or debugging.

#### `get(String indexValue)`
Returns the value at the specified index label.
- **Use Case:** Look up values by row label, not position.

#### `print()`
Displays the entire Series in a readable format in the console.
- **Use Case:** Quickly view a column’s content.

#### `count()`
Returns the number of non-null values in the Series.
- **Use Case:** Identify missing data or get a basic size measure.

---

### 📈 Statistical Summary

These methods work with numeric data:

- `min()` – Minimum value  
- `max()` – Maximum value  
- `mean()` – Arithmetic average  
- `sum()` – Total of all numeric values  
- `median()` – Median value  
- `stdDev()` – Standard deviation  

All return `OptionalDouble`, making them null-safe.

---

### 📊 Percentiles & Quartiles

#### `percentile(double p)`
Calculates a single percentile (e.g., 99.0 for 99th percentile).

#### `percentiles()`
Returns a map with 25%, 50%, and 75% percentiles.

#### `percentiles(double[] percentiles)`
Returns custom percentiles using a numeric array.

#### `quantile25()` / `quantile50()` / `quantile75()`
Shortcut methods for the 25th, 50th (median), and 75th percentiles.

- **Use Case:** Analyze distribution and data spread.

---

### ⚙️ Parallel Processing

#### `processInParallel(DoubleUnaryOperator function)`
Applies a mathematical transformation to all numeric values in parallel. Returns a `double[]`.

- **Use Case:** Normalize, scale, or process data efficiently.

#### `forEachParallel(Consumer<Object> action)`
Runs any action on each value in parallel.

- **Use Case:** Side-effect operations or quick data scanning in multithreaded contexts.

---

### ✅ Example Usage

```java
Series s = new Series(List.of(10, 20, 30), List.of("a", "b", "c"));
System.out.println("Sum: " + s.sum().orElse(0));
System.out.println("Max: " + s.max().orElse(0));
s.print();

