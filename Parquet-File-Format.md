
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
    compression ratios, encodings, compression used, and row group information.

	



