## 🔬 Advanced Example: Large Datasets & Custom Stats

This example demonstrates:

* Reading large CSVs
* Performing detailed statistical analysis on `Series`
* Using parallel processing for custom transformations
* Calculating standard quantiles and percentiles



        import java.util.*;
        import com.fahmatrix.DataFrame;
        import com.fahmatrix.Series;
        
        public class AdvancedSeriesExample {
            
            public static void main(String[] args) {
                // Dataset from Florida State University
                DataFrame csv1 = new DataFrame();
                csv1.readCSV("snakes_count_10000.csv");
                Series series = csv1.getColumn("Game Length");
        
                System.out.println("Count: " + series.count());
                System.out.println("Average: " + series.mean().orElse(0));
                System.out.println("Std Dev: " + series.stdDev().orElse(0));
        
                // Normalize data using parallel processing
                double[] normalized = series.processInParallel(x -> 
                    (x - series.mean().orElse(0)) / series.stdDev().orElse(1)
                );
        
                // Dataset from GitHub (datablist)
                DataFrame csv2 = new DataFrame();
                csv2.readCSV("customers-100000.csv");
                Series series2 = csv2.getColumn("Phone 1");
        
                System.out.println("Count: " + series2.count());
                System.out.println("Mean: " + series2.mean().orElse(0));
                System.out.println("Std Dev: " + series2.stdDev().orElse(0));
                System.out.println("Median: " + series2.median().orElse(0));
        
                Map<Double, Double> defaultPercentiles = series2.percentiles();
                System.out.println("Q1: " + defaultPercentiles.get(25.0));
                System.out.println("Median: " + defaultPercentiles.get(50.0));
                System.out.println("Q3: " + defaultPercentiles.get(75.0));
        
                OptionalDouble p99 = series2.percentile(99.0);
                p99.ifPresent(val -> System.out.println("99th percentile: " + val));
            
            }
        }

## 📂 Input Data

* [`snakes_count_10000.csv`](https://github.com/moustafa-nasr/Fahmatrix/blob/main/examples/exampleFiles/snakes_count_10000.csv) — large dataset with game session lengths
* [`customers-100000.csv`](https://github.com/moustafa-nasr/Fahmatrix/blob/main/examples/exampleFiles/customers-100000.csv) — large customer list with numeric phone column

## ⚙️ What This Example Covers:

* Reading large files into memory
* Calculating advanced statistics: mean, std dev, median, percentiles
* Normalizing values using a lambda and parallel stream
* Showing performance potential for big data


> 💡 Tip: Use `.processInParallel()` for computational-heavy row transformations on `Series`.

