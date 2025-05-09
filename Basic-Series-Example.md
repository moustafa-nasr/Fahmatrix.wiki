## 🔢 Basic Example: Working with a Series

Here’s how to construct a `Series`, set a custom index, and perform basic statistics.

import java.util.Arrays;
import java.util.List;
import com.fahmatrix.Series;

    public class BasicSeriesExample {
        public static void main(String[] args) {
            List<Object> data = Arrays.asList(10, 20, null, 30, 40.5, 15);
            List<String> idx = Arrays.asList("a", "b", "c", "d", "e", "f");
    
            Series s = new Series(data, idx);
    
            System.out.println("Count: " + s.count());                  // 5 (non-null values)
            System.out.println("Min: " + s.min().orElse(Double.NaN));   // 10.0
            System.out.println("Max: " + s.max().orElse(Double.NaN));   // 40.5
        }
    }

## 🧠 What You Learn

* Create a `Series `with values and custom index
* Handle `null `values
* Use built-in `count()`, `min()`, and `max()` methods