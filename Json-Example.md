## 🕯️ JSON Example

This example demonstrates how to:
* Load JSON files
* Save JSON files

⚠️ Note: the JSON must be in simple non-nested format. so it can be translated to table easily like the following

        [
          {"age": 25, "name": "Alice"},
          {"age": 30, "name": "Bob"},
          {"age": 35, "name": "Charlie"}
        ]

or

        [
          {
            "name": "Jane Smith",
            "address": "123 Maple Street",
            "city": "Pretendville",
            "state": "NY",
            "zip": "12345"
          },
          {
            "name": "John Smith",
            "address": "123 Maple Street",
            "city": "Pretendville",
            "state": "NY",
            "zip": "12345"
          },
          {
            "name": "John Smith",
            "address": "123 Maple Street",
            "city": "Pretendville",
            "state": "NY",
            "zip": "12345"
          },
          {
            "name": "John Smith",
            "address": "123 Maple Street",
            "city": "Pretendville",
            "zip": "12345"
          }
        ]

## 
The following code demonstrates how to use it 

        import java.util.Arrays;
        import com.fahmatrix.DataFrame;
        import com.fahmatrix.Series;

        public class JsonExample {

            public static void main(String[] args) {
                
                DataFrame json1 = new DataFrame();
                json1.readJson(".\\examples\\exampleFiles\\small_data.json");
                json1.print();

                DataFrame df = new DataFrame();
                df.addColumn("age", Arrays.asList(25, 30, 35));
                df.addColumn("name", Arrays.asList("Alice", "Bob", "Charlie"));
                df.writeJson(".\\examples\\exampleFiles\\small_data_edited.json");
                
            }

        }



## ✅ Key Features

* `.readJson()` handles both simple non-nested JSON data
* `.writeJson()` converts table into simple JSON data
* Works with small and large datasets out of the box


> You can find the example files [over here](https://github.com/moustafa-nasr/Fahmatrix/tree/main/examples/exampleFiles)