
****# Spark Dataframes :****

DataFrame is a Distributed collection of data orgnized as 
a named columns.
which are similar like dataframes in python and R,
we can create a dataframes from various resources such as

		Structured datafiles
		Hive tables
		External Databases
		Existing RDDs.

**Dataframe  Features :**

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

**Creating the Dataframes :**
we can derive DataFrame operation from the package
org.apache.spark.sql.DataFrame

# Ex1 :
*/
val df = Seq((“Android 1.6”, Donut),
(“Android 2.1”, Eclair),(“Android 2.2”, froyo).toDF(“Release”, “Name”)


df.show()

//prints data in tablur data models.


val df = Seq("hare rama hare rama").toDF("text")
//df: org.apache.spark.sql.DataFrame = [text: string]

# //Ex2 :

val rddex = sc.parallelize(Seq((“Android 1.6”, Donut),
(“Android 2.1”, Eclair),(“Android 2.2”, froyo)))

val df_from_rddex = rddex.map({case Row(Release:string,name:string) =>temp(release,name)}.toDF()

# //Ex3 :

val releases = List(1.6,2.1,2.2,2.3,3.0.4.0)
val Rdd_releases = sc.parallelize(releases)
val Rdd_releases_to_DF = Rdd_releases.toDF
Rdd_releases_to_DF.show


# //EX4 :

**creating DataFrames along with Schema:**

case class os_Releases(Release: String,Name:String)
os_Releases_to_Df =Seq(os_Releases(“Android 1.6”, Donut),
os_Releases(“Android 2.1”, Eclair),os_Releases(“Android 2.2”, froyo).toDF()
os_Releases_to_Df.show()

Result :
+ — — + — -+--+__+
|Release|Name  |
+ — — + — -+--+--+
|Android 1.6| Donut|
|Android 2.1|Eclair|
|Android 2.2|froyo|
+ — — + — -+--+---+

# Ex: 5
**creating a DataFrame using CreateDataFrame:**
RDD_list is a RDD containing Rows. 
First define  schema,
create DataFrame and 
map the schema to RDD rows

val RDD_list  = sc.parallelize(Seq(Row(“Android 1.6”, Donut),
Row(“Android 2.1”, Eclair),
Row(“Android 2.2”, froyo)))

val schema = new StructType()
.add(StructField("Release",StringType, true))
.add(StructField("Name",StringType, true))

val rdd_to_df = sqlContext.createDataFrame(RDD_list,schema)
rdd_to_df.show()



