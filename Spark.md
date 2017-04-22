Welcome to the SparkTutorials wiki!
## Basic Concept on DataFrames 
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

**********How to create DataFrames From Files:**********    
`val babynames = spark.read.option("inferSchema","true").option("header","true").csv("/FileStore/tables/1oiejwr41491830958743/baby_names_reduced.csv")`   
There is "inferSchema" option to automatically recognize the type of the variable. Where as "header" is to take the first line of the csv file as the header.

**********How to create DataFrames From Collections:**********   
// Create the case classes for our domain  
`case class Department(id: String, name: String)`   
`case class Employee(firstName: String, lastName: String, email: String, salary: Int)`    
`case class DepartmentWithEmployees(department: Department, employees: Seq[Employee])`   

// Create the Departments  
`val department1 = new Department("123456", "Computer Science")`    
`val department2 = new Department("789012", "Mechanical Engineering")`   
`val department3 = new Department("345678", "Theater and Drama")`   
`val department4 = new Department("901234", "Indoor Recreation")`   

// Create the Employees   
`val employee1 = new Employee("michael", "armbrust", "no-reply@berkeley.edu", 100000)`   
`val employee2 = new Employee("xiangrui", "meng", "no-reply@stanford.edu", 120000)`  
`val employee3 = new Employee("matei", null, "no-reply@waterloo.edu", 140000)`  
`val employee4 = new Employee(null, "wendell", "no-reply@princeton.edu", 160000)`   

// Create the DepartmentWithEmployees instances from Departments and Employees      
`val departmentWithEmployees1 = new DepartmentWithEmployees(department1, Seq(employee1, employee2))`   
`val departmentWithEmployees2 = new DepartmentWithEmployees(department2, Seq(employee3, employee4))`   
`val departmentWithEmployees3 = new DepartmentWithEmployees(department3, Seq(employee1, employee4))`   
`val departmentWithEmployees4 = new DepartmentWithEmployees(department4, Seq(employee2, employee3))`   

//Create the first DataFrame from a List of the Case Classes.      
`val departmentsWithEmployeesSeq1 = Seq(departmentWithEmployees1, departmentWithEmployees2)`  
`val df1 = departmentsWithEmployeesSeq1.toDF()`   
`display(df1)`  
//Create a 2nd DataFrame from a List of Case Classes.       
`val departmentsWithEmployeesSeq2 = Seq(departmentWithEmployees3, departmentWithEmployees4)`  
`val df2 = departmentsWithEmployeesSeq2.toDF()`  
`display(df2)`    
//Union of two DataFrames   
`val unionDF = df1.unionAll(df2)`    
`display(unionDF)`     

//Write the Unioned DataFrame to a Parquet file   
`unionDF.write.parquet("/tmp/databricks-df-example.parquet")`   
//read the file        
`val parquetDF = sqlContext.read.parquet("/tmp/databricks-df-example.parquet")`        
//divide the dictionary on "employees" column         
`val explodeDF = parquetDF.explode($"employees") {`      
 ` case Row(employee: Seq[Row]) => employee.map{ employee =>`     
    `val firstName = employee(0).asInstanceOf[String]`       
    `val lastName = employee(1).asInstanceOf[String] `       
    `val email = employee(2).asInstanceOf[String]`    
    `val salary = employee(3).asInstanceOf[Int]`      
    `Employee(firstName, lastName, email, salary)`       
 ` }`       
`}.cache()`                  
`display(explodeDF)`   

****All DataFrame functions****   
agg, alias, apply, as, asInstanceOf, cache, checkpoint, coalesce, col, collet, collectAsList, columns, count, createGlobalTempView, createOrReplaceTempView, createTempView, crossJoin, cube, describe, distinct, drop, dropDuplicates, dtype, except, explain, explode, filter, first, flatMap, foreach, foreachPartition, groupBy, groupByKey, head, inputFiles, intersect, isInstanceOf, isLocal, isStreaming, javaRDD, join, joinWith, limit, map, mapPartition, na, orderBy, persist, printSchema, queryExecution, randomSplit, randomSplitAsList, rdd, reduce, registerTempTable, repartition, rollup, sample, schema, select, selectExpr, show, sort, sortWithinPartitions, sparkSession, sqlContext, stat, storageLevel, take, takeAsList, toDF, toJavaRDD, toJSON, toLocalIterator, toString, transform, union, unionAll, unpersist, where, withColumn, withColumRenamed, withWatermark, write, writeStream

