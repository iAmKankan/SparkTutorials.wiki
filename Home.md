Welcome to the SparkTutorials wiki!
## DataFrames 
******What Are DataFrames?******   
In Spark, a DataFrame is a distributed collection of data organized into named columns. It is conceptually equivalent to a table in a relational database or a data frame in R/Python, but with richer optimizations under the hood. DataFrames can be constructed from a wide array of sources such as: structured data files, tables in Hive, external databases, or existing RDDs.

**********Here we are going to see some DataFrame examples through Scala.**********   
Basically there are three ways to create a DataFrame-
  *  From a Existing RDD
  *  From a File
  *  From Collections

**********How to creating a DataFrame From Existing RDD?**********   
We are creating a Scala List first  
`val colors = List("white","green","yellow","red","brown","pink")`

Passing the List in parallelize() to create an RDD-    
` val rdd = sc.parallelize(colors)`     
To create a DataFrame from an existing RDD, The RDD must be in Tuple form. In order to do this we put a map() on the RDD named rdd, we are passing each elements (x) and making a Tuple (here pair of "x,x.length")
"toDF()" is responsible to transfer a RDD to a DataFrame.    
`val myNewDF = rdd.map(x => (x,x.length)).toDF("color","length")`
