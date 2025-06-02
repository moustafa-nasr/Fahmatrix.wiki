## 🧠 Head and Tail Example

This example shows how to:
* Preview only the top few rows with `.head()`
* View the last few rows using `.tail()`

        import com.fahmatrix.DataFrame;

        public class HeadAndTail {
            public static void main(String[] args) {
                DataFrame csv1 = new DataFrame();
                csv1.readCSV("addresses.csv");
                csv1.head().print();

                DataFrame csv2 = new DataFrame();
                csv2.readCSV("small_data.csv");
                csv2.tail().print();
            }
        }

## 📂 Input Data

* [`addresses.csv`](https://github.com/moustafa-nasr/Fahmatrix/blob/main/examples/exampleFiles/addresses.csv) — large dataset names and addresses

* [`small_data.csv`](https://github.com/moustafa-nasr/Fahmatrix/blob/main/examples/exampleFiles/small_data.csv) — sample data
## 📌 What This Example Covers:

* `head()` by default shows the first 5 rows
* `tail()` shows the last 5 rows
* Great for verifying data structure before full analysis

> You can find the example files [over here](https://github.com/moustafa-nasr/Fahmatrix/tree/main/examples/exampleFiles)
