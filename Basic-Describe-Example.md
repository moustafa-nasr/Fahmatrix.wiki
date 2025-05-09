## 📊 Basic Example: Summary Statistics

Use `DataFrame.describe()` to generate a quick statistical summary of numeric columns.

    import java.util.Arrays;
    import com.fahmatrix.DataFrame;
    
    public class BasicDescribeExample {
        public static void main(String[] args) {
            DataFrame df = new DataFrame();
            df.addColumn("age", Arrays.asList(25, 30, 35));
            df.addColumn("name", Arrays.asList("Alice", "Bob", "Charlie"));
    
            df.print();      // Show the full DataFrame
            df.describe();   // Output statistical summary of numeric columns
        }
    }


🧠 What You Learn

* `describe()` provides: count, min, max, mean, median, std dev, and quantiles
* Non-numeric columns (like "name") are excluded from stats
