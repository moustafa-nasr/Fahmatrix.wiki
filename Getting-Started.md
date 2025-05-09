Let’s walk through a minimal example to get Fahmatrix up and running in your project.

## 📁 Step 1: Setup
Download the jar or build it manually (see [Installation](https://github.com/moustafa-nasr/Fahmatrix/wiki/Installation)).

Then, include it in your project:.

    javac -cp fahmatrix.jar Main.java
    java -cp .:fahmatrix.jar Main


## 🧪 Step 2: Sample Code
    import com.fahmatrix.DataFrame;
    public class Main {
        public static void main(String[] args) {
            DataFrame df = DataFrame.readCSV("data.csv");
            df.print(); // Display full table
            df.head(5); // Show first 5 rows
            df.describe(); // Show stats if data is numeric
        }
    }


## 📂 CSV Example (data.csv)

    Name,Age,Score
    Alice,30,88
    Bob,25,95
    Carol,27,78


## 🧠 What This Does:

* Loads data.csv into memory
* Pretty-prints it to console
* Displays statistical summary


You're ready to explore the rest of the API now!