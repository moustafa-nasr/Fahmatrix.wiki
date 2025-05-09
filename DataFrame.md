## 🧱 Main Class: `DataFrame`

The `DataFrame` class is the core structure for working with tabular data in **Fahmatrix**. It provides powerful yet intuitive methods to load, inspect, and manipulate data just like in Python's pandas — but in Java.

---

### 🔧 Constructors

| Constructor | Description |
|------------|-------------|
| `DataFrame()` | Create a new DataFrame with no rows or columns |
| `DataFrame(List<String> index)` | Create a DataFrame with predefined row labels (index) |
| `DataFrame(List<String> index, Map<String,List<Object>> columns)` | Initialize with both index and columns |

---

### 🧰 Method Summary

| Modifier & Return Type | Method | Description |
|------------------------|--------|-------------|
| `void` | `addColumn(String name, List<Object> data)` | Adds a new column with a list of values |
| `Series` | `getColumn(String name)` | Returns a `Series` containing values from the specified column |
| `void` | `print()` | Pretty-prints the DataFrame to the console |
| `void` | `describe()` | Prints basic statistical summary (count, min, max, etc.) |
| `DataFrame` | `head()` | Returns the first 5 rows as a new `DataFrame` |
| `DataFrame` | `head(int n)` | Returns the first `n` rows |
| `DataFrame` | `tail()` | Returns the last 5 rows as a new `DataFrame` |
| `DataFrame` | `tail(int n)` | Returns the last `n` rows |
| `DataFrame` | `readCSV(String filePath)` | Loads a CSV/TSV file from disk. Ensure the file path is valid |

---

### ✅ Example
```java
import com.fahmatrix.DataFrame;

public class Main {
    public static void main(String[] args) {
        DataFrame df = new DataFrame();
        df.readCSV("data.csv");
        df.print();
        df.describe();
    }
}
```

---

For a list of supported features and examples, see the [Examples](./Examples) section.
