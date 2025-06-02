## 🧱 Main Class: `DataFrame`

The `DataFrame` class is the central data structure in **Fahmatrix**, inspired by Python’s pandas. It allows developers to work with tabular data in a clean, intuitive, and flexible way entirely within Java. The class is designed for operations such as importing CSV files, printing data, selecting rows/columns, and generating simple statistical summaries — all without any external dependencies.

---

### 📥 Data Input

#### `readCSV(String filePath)`
Loads a CSV or TSV file into the DataFrame. It parses headers as column names and uses the row order as index.
- **Use Case:** Quickly load data for analysis.
- **Note:** Make sure the file path is correct before calling.

#### `readXlsx(String filePath)`
Loads a Microsft Excel xlsx file into the DataFrame. It parses headers as column names and uses the row order as index.
- **Use Case:** Quickly load data for analysis.
- **Note:** Make sure the file path is correct before calling.

#### `readOds(String filePath)`
Loads an ODS (OpenDocument Spreadsheet) file into the DataFrame. It parses headers as column names and uses the row order as index.
- **Use Case:** Quickly load data for analysis.
- **Note:** Make sure the file path is correct before calling.

#### `readJson(String filePath)`
Loads a JSON file into the DataFrame. It parses headers as column names and uses the row order as index.
- **Use Case:** Quickly load data for analysis.
- **Note:** Make sure the file path is correct before calling.
- **Note:** Make sure it has a simple non-nested JSON format.

#### `addColumn(String name, List<Object> data)`
Adds a new column to the existing DataFrame.
- **Use Case:** Manually create a DataFrame or append computed columns.

---

### 📥 Data Output

#### `writeCSV(String filePath)`
Saves DataFrame data into CSV file with default delimiter
- **Use Case:** Quickly save data to certain file.

#### `writeCSV(String filePath, char delimiter, boolean hasQuotes)`
Saves DataFrame data into CSV file with custom options
- **Use Case:** Quickly save data to certain file.

#### `writeXlsx(String filePath)`
Saves DataFrame data into Microsoft Xlsx file with default sheet name 'sheet1'
- **Use Case:** Quickly save data to certain file.
 
#### `writeOds(String filePath)`
Saves DataFrame data into ODS (OpenDocument Spreadsheet) with default sheet name 'sheet1'
- **Use Case:** Quickly save data to certain file.

#### `writeJson(String filePath)`
Saves DataFrame data into txt file with JSON format
- **Use Case:** Quickly save data to certain file.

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

#### `getByLabel(String rowLabel, String colLabel)`
Returns an object containing cell value.
- **Use Case:** Used to select cell by row and column name.
- this is different than traditional Excel naming system "A1"❌, "B1"❌, "A" "1"❌

#### `getByLabels(String[] rowLabels, String[] colLabels)`
Returns a `DataFrame` object containing all values in the specified rows and columns.
- **Use Case:** Used to select only the needed rows and columns.

#### `getColumn(String name)`
Returns a `Series` object containing all values in the specified column.
- **Use Case:** Work with one column for transformations or statistics.

#### `getColumnsByPosition(int[])`
Returns a `DataFrame` object containing all values in the specified columns.
- **Use Case:** Used to select only the needed columns.

#### `getColumnsByLabel(String[] columnLabels)`
Returns a `DataFrame` object containing all values in the specified columns.
- **Use Case:** Used to select only the needed columns.

#### `getRowsByLabel(String[] rowLabels)`
Returns a `DataFrame` object containing all values in the specified rows.
- **Use Case:** Used to select only the needed rows.

#### `getByPosition(int rowIdx, int colIdx)`
Returns an object containing cell value.
- **Use Case:** Used to select cell by row and column positions.

#### `getByPositions(int[] rowIndices, int[] colIndices)`
Returns a `DataFrame` object containing all values in the specified rows and columns.
- **Use Case:** Used to select only the needed rows and columns.

#### `getRowsByPosition(int[] rowIndices)`
Returns a `DataFrame` object containing all values in the specified rows.
- **Use Case:** Used to select only the needed rows.

#### `select()`
Returns a `DataSelector` builder object that is used to select data in builder pattern format.
- **Use Case:** dataframe.select().rows(rowIndices or rowLabels).columns(columnIndices or columnLabels).get()

---

### 🗄️ Data Filtering

#### `filterContains(String columnName, String substring)`
Returns a `DataFrame` object containing filtered rows where the specified column contains the given substring.
- **Use Case:** Used to filter string data that contains substring.

#### `filterEquals(String columnName, String value)`
Returns a `DataFrame` object containing filtered rows where the specified column equals the given value (case-sensitive).
- **Use Case:** Used to filter string data that is equal to value.

#### `filterEqualsIgnoreCase(String columnName, String value)`
Returns a `DataFrame` object containing filtered rows where the specified column equals the given value (case-insensitive).
- **Use Case:** Used to filter string data that is equal to value.

#### `filterByStringPredicate(String columnName, java.util.function.Predicate<String> predicate)`
Returns a `DataFrame` object containing filtered rows where the specified column matches the predicate.
- **Use Case:** Used to filter string data using custom filters and lambda expressions.

#### `filterStartsWith(String columnName, String prefix)`
Returns a `DataFrame` object containing filtered rows where the specified column starts with the given prefix.
- **Use Case:** Used to filter string data that starts with prefix.

#### `filterEndsWith(String columnName, String suffix)`
Returns a `DataFrame` object containing filtered rows where the specified column ends with the given suffix.
- **Use Case:** Used to filter string data that ends with suffix.

#### `filterRegex(String columnName, String regex)`
Returns a `DataFrame` object containing filtered rows where the specified column matches the given regex pattern.
- **Use Case:** Used to filter string data that matches the regex expression.

#### `filterNotEmpty(String columnName)`
Returns a `DataFrame` object containing filtered rows where the specified column is not null and not empty.
- **Use Case:** Used to filter empty data. 



---

### ⚙️ Data Operations

#### `transpose()`
Returns a `DataFrame` object containing all values but columns are rows and rows are columns.
- **Use Case:** Used to reverse the data.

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
df.select().rows(new int[]{1,2,3,5,6,8,110,10000,99}).columns(new int[]{1,2,5}).filterNotEmpty("Name").get().writeXlsx("output.xlsx");
```

---

Explore how to manipulate individual columns using the [`Series`](./Series) class next.
