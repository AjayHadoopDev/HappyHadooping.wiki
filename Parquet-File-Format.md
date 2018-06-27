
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
