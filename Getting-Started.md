Let’s walk through a minimal example to get Fahmatrix up and running in your project.

## 📁 Step 1: Setup
Add Fahmatrix to your project.

### Maven

Add to pom.xml before <\/dependencies>

```xml
<dependency>
  <groupId>com.fahmatrix</groupId>
  <artifactId>fahmatrix</artifactId>
  <version>0.1.5</version>
</dependency>
```

### Gradle

Add to build.gradle inside dependencies{ }

```java
  implementation 'com.fahmatrix:fahmatrix:0.1.5'
```

For more installation methods (see [Installation](https://github.com/moustafa-nasr/Fahmatrix/wiki/Installation)).

## 🧪 Step 2: Sample Code

create a new file called data.csv
### CSV Example (data.csv)

    Name,Age,Score
    Alice,30,88
    Bob,25,95
    Carol,27,78

create a new java class called Main.java inside src/java
### Java Example (Main.java)

    import com.fahmatrix.DataFrame;

    public class Main {
        public static void main(String[] args) {
            DataFrame df = DataFrame.readCSV("data.csv");
            df.print(); // Display full table
            df.head(5); // Show first 5 rows
            df.describe(); // Show stats if data is numeric
        }
    }




## 🧠 What This Does:

* Loads data.csv into memory
* Pretty-prints it to console
* Displays statistical summary


You're ready to explore the rest of the API now!