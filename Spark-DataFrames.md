
**# Spark Dataframes :**

DataFrame is a Distributed collection of data orgnized as 
a named columns.
which are similar like dataframes in python and R,
we can create a dataframes from various resources such as

		Structured datafiles
		Hive tables
		External Databases
		Existing RDDs.

Dataframe  Features :

Able to work in a standalone and cluster Environments with small data to Huge datasets.
Dataframes supports various File formats.
Supports writing SQL Queries
we can Use Differents API in Python, Java and Scala.


Dataframes represents the data as a collection of rows with Schema.
we use structured resources to create Dataframes.

Dataframes uses the immutable, in-memory, resilient, distributed and parallel capabilities of RDD,
and applies a structure called schema to the data. 
Main difference between DataFrames and RDDs are, when working with DataFrames 
you have much more information about the structure of the data.
Information such as names of the column, the data types, etc are already known,
which enables a whole bunch of optimization which won’t be possible in RDD

How to create Dataframes :


we can derive Dataframe operation from the package
org.apache.spark.sql.DataFrame

Ex1 :
*/
`**val df = Seq((“Android 1.6”, Donut),**`
`**(“Android 2.1”, Eclair),(“Android 2.2”, froyo).toDF(“Release”, “Name”)**`


`**df.show()**`

`**//prints data in tablur datamodes.**`


`**val df = Seq("hare rama hare rama").toDF("text")**`

`**//df: org.apache.spark.sql.DataFrame = [text: string]**`

`**//Ex2 :**`

`**val rddex = sc.parallelize(Seq((“Android 1.6”, Donut),**`
`**(“Android 2.1”, Eclair),(“Android 2.2”, froyo)))**`

`**val df_from_rddex = rddex.map({case Row(Release:string,name:string) =>temp(release,name)}.toDF()**`

`**//Ex3 :**`

`**val releases = List(1.6,2.1,2.2,2.3,3.0.4.0)**`
`**val Rdd_releases = sc.parallelize(releases)**`
`**val Rdd_releases_to_DF = Rdd_releases.toDF**`
`**Rdd_releases_to_DF.show**`