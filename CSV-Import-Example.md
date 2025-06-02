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


## 📂 Input Data

* [`addresses.csv`](https://github.com/moustafa-nasr/Fahmatrix/blob/main/examples/exampleFiles/addresses.csv) — large dataset names and addresses

* [`snakes_count_10000.csv`](https://github.com/moustafa-nasr/Fahmatrix/blob/main/examples/exampleFiles/snakes_count_10000.csv) — large dataset with game session lengths

* [`customers-100000.csv`](https://github.com/moustafa-nasr/Fahmatrix/blob/main/examples/exampleFiles/customers-100000.csv) — large customer list with numeric phone column

* [`small_data.csv`](https://github.com/moustafa-nasr/Fahmatrix/blob/main/examples/exampleFiles/small_data.csv) — sample data CSV format

* [`small_data.tsv`](https://github.com/moustafa-nasr/Fahmatrix/blob/main/examples/exampleFiles/small_data.tsv) — sample data TSV format


## ✅ Key Features

* `.readCSV()` handles both CSV and TSV
* `.print()` helps with quick inspection
* Works with small and large datasets out of the box
