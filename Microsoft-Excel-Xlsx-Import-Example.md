## 🎩 Microsoft Excel Xlsx Import Example

This example demonstrates how to import Xlsx files.

        import java.util.Arrays;
        import com.fahmatrix.DataFrame;
        import com.fahmatrix.Series;

        public class XlsxImportExample {
            
            public static void main(String[] args) {

                // Import Excel sheet
                DataFrame xlsx1 = new DataFrame();
                xlsx1.readXlsx(".\\examples\\exampleFiles\\small_data.xlsx");
                xlsx1.print();
                
                // same excel sheet but saved by Google Sheets
                DataFrame xlsx2 = new DataFrame();
                xlsx2.readXlsx(".\\examples\\exampleFiles\\small_data-google.xlsx");
                xlsx2.print();

            }
        }

## 📂 Input Data

* [`small_data.xlsx`](https://github.com/moustafa-nasr/Fahmatrix/blob/main/examples/exampleFiles/small_data.xlsx) — sample data saved by Microsoft Office

* [`small_data-google.xlsx`](https://github.com/moustafa-nasr/Fahmatrix/blob/main/examples/exampleFiles/small_data-google.xlsx) — sample data saved by Google Docs


## ✅ Key Features

* `.readXlsx()` handles xlsx files
* `.print()` helps with quick inspection
* Works with small and large datasets out of the box



