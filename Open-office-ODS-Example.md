## 📋 Open office ODS spreedsheet Example

This example demonstrates how to:
* Load ODS files
* Save ODS files


## 
The following code demonstrates how to use it 

To Load

        import java.util.Arrays;
        import com.fahmatrix.DataFrame;
        import com.fahmatrix.Series;

        public class OdsImportExample {
            
            public static void main(String[] args) {

                // simple ods file
                DataFrame ods1 = new DataFrame();
                ods1.readOds(".\\examples\\exampleFiles\\small_data-google.ods");
                ods1.print();

            }
        }

And To Save

        import java.util.*;
        import com.fahmatrix.DataFrame;
        import com.fahmatrix.Series;

        public class OdsExportExample {
            
            public static void main(String[] args) {
                
                // Create a sample DataFrame
                DataFrame df = new DataFrame();
                
                // Add some sample data
                List<Object> names = Arrays.asList("Alice", "Bob", "Charlie", "Diana");
                List<Object> ages = Arrays.asList(25, 30, 35, 28);
                List<Object> salaries = Arrays.asList(50000.0, 60000.0, 75000.0, 55000.0);
                List<Object> active = Arrays.asList("Yes", "No", "Yes", "Yes");
                
                // Assuming you have methods to add columns to your DataFrame
                df.addColumn("Name", names);
                df.addColumn("Age", ages);
                df.addColumn("Salary", salaries);
                df.addColumn("Active", active);
                
                // Export to ODS
                df.writeOds("output.ods");
                
            }
        }

## 📂 Input Data

* [`small_data-google.ods`](https://github.com/moustafa-nasr/Fahmatrix/blob/main/examples/exampleFiles/small_data.tsv) — sample data saved by Google Docs


## ✅ Key Features

* `.readOds()` handles loading ODS files
* `.writeOds()` handles saving ODS files
* Works with small and large datasets out of the box
