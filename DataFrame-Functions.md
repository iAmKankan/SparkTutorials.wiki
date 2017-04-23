### All DataFrame functions   


There are total 85 DataFrame functions in Spark 2.1    
`agg, alias, apply, as, asInstanceOf, cache, checkpoint, coalesce, col, collet, collectAsList, columns, count, createGlobalTempView, createOrReplaceTempView, createTempView, crossJoin, cube, describe, distinct, drop, dropDuplicates, dtype, except, explain, explode, filter, first, flatMap, foreach, foreachPartition, groupBy, groupByKey, head, inputFiles, intersect, isInstanceOf, isLocal, isStreaming, javaRDD, join, joinWith, limit, map, mapPartition, na, orderBy, persist, printSchema, queryExecution, randomSplit, randomSplitAsList, rdd, reduce, registerTempTable, repartition, rollup, sample, schema, select, selectExpr, show, sort, sortWithinPartitions, sparkSession, sqlContext, stat, storageLevel, take, takeAsList, toDF, toJavaRDD, toJSON, toLocalIterator, toString, transform, union, unionAll, unpersist, where, withColumn, withColumRenamed, withWatermark, write, writeStream`    

Let's see some functions-   
**agg():**   
The agg function allows you to perform aggregations on your Spark DataFrame, and returns a new column with the calculated output.   
Syntax: `agg(<data_to_work_on>,<aggrigate_function>)`  
Example:   
`val df1 = sc.parallelize(List(("2016-6","arijit","500"),("2016-7","ankit","375"),("2016-7","arijit","200"),("2016-8","raju","850"),("2017-2","arijit","550"),("2017-3","ankit","50"),("2017-4","arijit","100"))).toDF("Date","Name","Amount")`   

`import org.apache.spark.sql.functions._ //  for max()`   
`import org.apache.spark.sql.types._ //for cast(DoubleType)`         
`df1.groupBy("Name").agg(max(col("amount").cast(DoubleType)).alias("max"),sum("Amount").alias("Total Debt")).show()` 
 
`+------+-----+----------+`   
 | Name| max|Total Debt|   
` +------+-----+----------+`   
 | raju|850.0| 850.0|    
 | ankit|375.0| 425.0|   
 |arijit|550.0| 1350.0|   
` +------+-----+----------+`

**groupBy():**  
Groups data on a specific column. Should be followed by a aggregate function.    
Syntax: `groupBy(<data_to_work_on>)` 

**alias() and as():**  
 Alias Names of Columns  
Syntax: `alias(<string>)`    
      `<out_put_as_a_column> as <string>`  
Example: Converting a DF to RDD  
           `myDF.as[(String, Int,Int)].rdd`   

**display():**  
Shows the data of the DataFrame in DataFrame style.    
Syantax: `display(<DataFrame_name>)`

**show():**  
Shows the data of the DataFrame in Data Base style.    
Syantax: `<DataFrame_name>.show()`

**count():**
Count the number of rows in a Long value.  
Syntax: `<dataframe_name>.count()

**printSchema():**
Returns the schema of a DataFrame.   
Syntax: `<dataframe_name>.printSchema()`   

**describe():**  
Performs a group of operations and returns those results as a new column alongside the old DataFrame. Those operations are count(number of rows),standard deviation(a quantity expressing by how much the members of a group differ from the mean value for the group),mean,max,min.  
Syntax: `<dataframe_name>.describe(<column_name>)`  //column name is optional here   

**select():**
Just like its DB counter part  
Syntax: `<dataframe_name>.select("*")` //no need to put "from <table_name>"

**filter():**  
Filters some condition(s)  
Syntax: `<df_name>.filter(<condition1> ||...&& <conditionN>)`

**where():**  
Equivalent to filter().  
Syntax: `<df_name>.where(<condition1> ||...&& <conditionN>)`

**map():**  
Returns a DataFrames.  
Syntax: `<df_name>.map(<each_row>)`  
Example: `import org.apache.spark.sql.Row`//needed to use Row object  
`val myRDD=myDF.map{case Row(a: String, b: Int) => (a, b)}` // we are converting a DataFrame to a Dataset 
