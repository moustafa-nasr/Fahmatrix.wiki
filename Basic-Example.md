## 🧪 Basic Example: Creating a DataFrame

This example demonstrates how to create a simple DataFrame, add columns, retrieve a column as a Series, and print both.

    import java.util.Arrays;
    import com.fahmatrix.DataFrame;
    import com.fahmatrix.Series;
    
    public class BasicExample {
        public static void main(String[] args) {
            DataFrame df = new DataFrame();
            df.addColumn("age", Arrays.asList(25, 30, 35));
            df.addColumn("name", Arrays.asList("Alice", "Bob", "Charlie"));
    
            Series ages = df.getColumn("age");
    
            df.print();    // Print full table
            ages.print();  // Print the "age" column as a Series
        }
    }

## 🧠 What You Learn

* Create a `DataFrame` manually
* Add named columns
* Extract and print a `Series`