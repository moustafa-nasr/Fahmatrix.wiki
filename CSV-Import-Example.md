## 📂 CSV Import Example

This example demonstrates how to:
* Load multiple CSV/TSV files
* Preview raw tabular data
* Quickly verify data loading with `.print()`

        import com.fahmatrix.DataFrame;

        public class CSVImportExample {
            public static void main(String[] args) {
                // Dataset by Florida State University
                DataFrame csv1 = new DataFrame();
                csv1.readCSV("addresses.csv");
                csv1.print();

                DataFrame csv2 = new DataFrame();
                csv2.readCSV("snakes_count_10000.csv");
                csv2.print();

                // Dataset by GitHub user datablist
                DataFrame csv3 = new DataFrame();
                csv3.readCSV("customers-100000.csv");
                csv3.print();

                // Local custom data
                DataFrame csv4 = new DataFrame();
                csv4.readCSV("small_data.csv");
                csv4.print();

                // TSV file support
                DataFrame csv5 = new DataFrame();
                csv5.readCSV("small_data.tsv");
                csv5.print();
            }
        }



## ✅ Key Features

* `.readCSV()` handles both CSV and TSV
* `.print()` helps with quick inspection
* Works with small and large datasets out of the box


> You can find the example files [over here](https://github.com/moustafa-nasr/Fahmatrix/tree/main/examples/exampleFiles)