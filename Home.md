Welcome to the SparkTutorials wiki!
## ## DataFrames 
******What Are DataFrames?******

In Spark, a DataFrame is a distributed collection of data organized into named columns. It is conceptually equivalent to a table in a relational database or a data frame in R/Python, but with richer optimizations under the hood. DataFrames can be constructed from a wide array of sources such as: structured data files, tables in Hive, external databases, or existing RDDs.

**********Here we are going to see some DataFrame examples through Scala.**********

Basically there are three ways to create a DataFrame-
  *  From a Existing RDD
  *  From a File
  *  From Collections

**********How to creating a DataFrame From Existing RDD?**********
Creating a Scala List
val colors = List("white","green","yellow","red","brown","pink") 

Pass the List in parallelize() to create an RDD-
val rdd = sc.parallelize(colors)
val babynames = spark.read.option("inferSchema","true").option("header","false").csv("/FileStore/tables/1oiejwr41491830958743/baby_names_reduced.csv")

