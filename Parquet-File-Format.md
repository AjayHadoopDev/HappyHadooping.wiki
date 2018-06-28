
Parquet files are columnar oriented data representataion file formats.
which are similar like the RCF and ORCF file formats.
we Represent the data in columnar format

Parquets files provides best data compression and encoding schema to handle
huge and complex datasets.

Parquet Recent version 1.9.0 and this file format is developed by cloudera and twitter.

The algorithm used in parquet file format is "record-shredding and assembly algorithm"

	
1. 	compression of data performed at column by column and column level
1. 	Difference encoding schema can be applied to different columns
1. 	To fetch specific columns as a result, no need to read entire row
1. 	Parquet format supports schema evolution.  according to change in the data we can modify the schema.


![](https://2xbbhjxc6wk3v21p62t8n4d4-wpengine.netdna-ssl.com/wp-content/uploads/2013/10/ORCFile.png)

(img source: hortonworks.com)

# Configurable properties:
**parquet.block.size = 128 MB**
_The size in bytes of a block (row_
_group)._

**parquet.page.size = 1MB**
_The size in bytes of a page._

**parquet.dictionary.page.size = 1MB**
The maximum allowed size in bytes of a dictionary before falling back to plain encoding for a page.

**parquet.enable.dictionary = true**
_Whether to use dictionary encoding._

**parquet.compression =  UNCOMPRESSED**

users have flexibility choose the Compression method. 
for example in Hive :
                     **set parquet.compression=GZIP;** (Allowed compressions are snappy/Gzip/uncompressed

To examine the internal structure and data of a Parquet file we use the Utility
**parquet-tools**
we can use following arguments to retrieve information about a parquet file.

* **parquet-tools cat**: Prints the content of a parquet file
* **parquet-tools cat -j** filename.parq prints the parquet file content as a json file format
* **parquet-tools head:** Prints the first few records of a file.
* **parquet-tools schema:** Print the Parquet schema
* **parquet-tools dump:** Print all data and metadata
* **parquet-tools meta:** Print the file footer metadata, including key-value properties (like Avro schema), 
    compression ratios, encoding, compression used, and row group information.

# Using Spark to Read and Write Parquet files:

using spark to read parquet files:

**Reading static collection elements and converting as parquet format**

	val ids = Array(1 to 50)

	val ids_rdd = sc.parrellelize(ids)

	val ids_rdd_df=ids_rdd.toDF()

	ids_rdd_df.write("/user/cloudera/ids.parquet") //writing the data to a parquet file

        //ids_rdd_df.write.mode("overwrite").parquet("/cloudera/ids.parquet")

	newid_list = sqlcontext.read.parquet("/user/cloudera/ids.parquet") //Reading data from a parquet file

	newid_list.show()`

# Reading and writing Parquet file from the file system:

If You are using  Spark to read and write the parquet data use dataframes instead of RDDs.
RDD's Does not require any schema, but parquet files needs schema.
use dataframes to Read and write parquet files instead of RDD's.

we can also use Spark SQL to read and write parquet files.

`val prod_info_df = spark.read.json("/user/cloudera/prod_data/prodinfo.json")`

`//to write JSON data as a parquet format`

`spark.read.parquet("/user/cloudera/prod_dataprodinfo.parquet")`


`//To read a parquet file to dataframe`

`val parque_DF = spark.read.parquet("/user/cloudera/prod_dataprodinfo.parquet")`


`// Parquet files allow to create temp tables and Querying through SQL`

`parque_DF.createOrReplaceTempView("prod_dataprodinfo")`

`val highpriced = spark.sql("Select * from prod_dataprodinfo where price > 35000.0").show()`


















# Hive : 

        **To create a parquet file in hive :**
	hive version 0.13 onwards have built-in serde to work with parquets files. 
	for previous version of hive 0.13 we have to use hive-parquet serde to read and write parquet files.
		
`	  * create table table_name_parquet(col1 int,col2 string) stored as parquet.`

		we can not able to load text data directly to hive parquet tables.
		alternate create temp table in hive and load the data in it.
		use insert into table table_name_parquet select * from temp_table.
## Example : 

**Step 1:**
               create table new_parquet_create(id int,name string) stored as parquet

**Step 2:**
                `create table temp_table(id int,name string)`
              
                row format delimited

                fields terminated by ','

                stored as textfile `

**Step 3:**
                  `load data inpath '/user/cloudera/file1.csv' into table temp_table`

**Step 4:**
                   `insert into table new_parquet_create select * from temp_table`

## Using Hive External Tables :
`create external table hive_parquet_create_ext(id int,name string)`

`row format serde 'parquet.hive.serde.ParquetHiveSerDe'`

`stored as`

`inputformat "parquet.hive.DeprecatedParquetInputFormat"`

`outputformat "parquet.hive.DeprecatedParquetOutputFormat"`

`LOCATION '/user/cloudera/Ajay/parquet`

Step 1: 

hive tables with Partitions:

		create table parq_partition(id int,name string,city string)

		partitioned by (city string)

		stored as parquet;


Step 2:
create temp table  and load the data:

		create table temp_table(id int,name string,city string)


		row format delimited


		fields terminated by ','


		stored as textfile 


		load data inpath '/user/cloudera/file1.csv' into table temp_table


Step 3:

		Enable dynamic Partition

		set hive.exec.dynamic.partition=true;

		set hive.exec.dynamic.partition.mode=nonstrict
	
		
		insert overwrite table parq_partition partition(city) select * from temp_table

_Note :if any exceptions like illegal arguments, column not found_
       _then enable hive.optimize.index.filter to false._


# Using Pig to create and Read Parquet files:

### To Read and write data Parquet files:

_we can specify the compression using _
_SET parquet.compression = gzip;( allowed values are : snappy,gzip, uncompressed)_



		data = LOAD '/user/cloudera/prod/prod_info.parquet'
		USING parquet.pig.ParquetLoader AS (Prodid:int,prod_name:chararray,price:double);

		high_priced = filter data by price > 45000.00;

		highpriced_list = foreach high_priced generate prod_name,price;
		
		store highpriced_list into '/user/cloudera/op_files' USING parquet.pig.ParquetStore;`

# SQOOP to create Parquet files
## Importing the data from Production databases to HDFS in parquet file format
sqoop import parameter --as-parquetfile	Imports data to Parquet File in hdfs.

              ` sqoop import --connect jdbc:mysql://198.161.8.1/prod --table prodinfo -m 1 \`

               `--target-dir '/user/cloudera/parq_files' --as-parquetfile --username user1 -P`







