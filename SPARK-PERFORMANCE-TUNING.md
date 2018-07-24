
JAI SRIMANNARAYANA
Spark Performance Tuning:
1.	Application Level changes :
a.	Collecting the data
b.	Shuffling the data
c.	Garbage Collection

2.	 M

Collecting the data:
One of the best feature of spark is in memory processing.
We can collect the data to cache and we can able to process the data. 
The issue is when we collect the data using collect () from RDD, the entire data is copied through driver to master node. When the dataset is huge and unable to fit into memory it will through memory Exception.
Collect () will create big array which is more than heap size,
       Exception: java. lang. OutOfMemoryError
•	Increase the driver memory for the application using the Explicit parameter
--conf spark.driver.maxResultSize= (size in Mbs/Gigs)
•	If the Purpose of collect is to assign the data to executors, then use count instead of collect.
•	If you want Return or access the data from spark RDD use sample and taksapmle.
Sample:
To Retrieve sample data from Spark RDD
Rdd_data = sc.textFile("Usersdata")
To Generate 20% random sample of RDD Rdd_data which contain 100000 rows Rdd_data.sample(False,0.02,None).collect()
Parameters defined for takesample are
withReplacement, fraction, seed=None
Takesample:
Return a fixed-size sampled subset of this RDD in an array
def takeSample(withReplacement: Boolean, N: Int, seed: Long = Utils.random.nextLong): Array[T])
withReplacement: Boolean value to specify sampling required or not
           	N: size of the returned sample
Seed: seed it used to initialize and Generate sequence or random set of numbers. Expected Return value is int.
val rdd_takesample_test = sc.parallelize{ Seq(11,22,44,33,55,77,66,99)}
rdd_takesample_test(true,4,System.nanoTime.toInt)
		Result: 11,33,22,77
SHUFFLING IN SPARK:
If the data coming from various sources and multiple values, we need to convert it as a validation sets.
Data coming from different partitions with same key and multiple values across the partitions are need to be shuffled to create possible key value pair combinations.
Sending the data over the network during shuffles involves huge disk input and output operations,    Network i/o , data serialization

Ex: 
Sprint 1	Sprint 2	Sprint 3
Ajay  2
Chandrima 4
Ajay 2
Waseem 2
Waseem 2
Suhaas 3
Rahul 3
Rahul,2
	Ajay 1
Hannah 2
Srinivas 3
Waseem 3
Chandrima 2	Ajay 2
Rahul 3
Suhas 2
Srinivas 2
Hannah 2
Chandrima 2

In order, count no of tasks done by each user we need to covert the data as key value pair Combination.
Key is the username,
Value is the no of tasks done by each user in each sprint.
To convert the data as key value pair combination 
val c = SparkContext("yarn”, Project_Assignments")
// define spark context to run on Yarn
val proj_assignments= conf.textFile ("sprint1.txt")
//Converting data to a tuple, by splitting at delimiter. Score converted to a number explicitly
val tasksdone= proj_assignments.map{line => (line.split(" ")(0),line.split("  ")(1).toInt)}
The above code creates possible key value pair combinations
(Ajay, 2)
(Srinivas,4)
(Waseem,2)
(Suhas,3)
(Rahul,3)
(Chandrima,4)
groupByKey: 
groupBykey gives for each key, returns iterable values list. When we use groupByKey on a dataset of (key, value) pairs returns a dataset of (key, iterable_values) pairs.
tasksdone.groupByKey().foreach(println)
Ajay(2,2)
Chandrima(4,2)
Waseem(2,2)
Suhaas(3,2)
Rahul (3,2)
To Count the total no of tasks done by each user, we need perform reduce operation on possible values of each key.
tasksdone.groupByKey().mapValues
{line => line.reduce ((a,b)=>a + b) }.foreach(println)
Will give you the Result as: 
(Ajay,4) (Chandrima, 6) (Waseem, 5) (Suhas, 5) (Rahul,5)
When we use groupByKey on a RDD pair, data in the partitions are shuffled over the network in the form of a key and list of values.  When the data is huge, sending all the possible values of each key over the network degrades the Performance as lot of data transfer over the network happens.
reduceByKey : 
It combines values of each common key on each partition before shuffling the data.
In reducebyKey first performs reduce operation on values of each key first, then the resultant data shuffled over the network. As we are performing reduce operation initially, all the values of same key combined first then shuffling happens next.

reduceByKey { case (a, b) => a + b }.foreach { println }
tasksdone.reduceByKey { case (a, b) => a + b }.foreach { println }
combineByKey :
We use combineByKey in two different scenarios:
•	when we are working on dataset of (k,v) pairs, expecting a new value return type for example if you are performing the computation of integer values and expecting a result in string then use combineByKey.
(ajay,2) (ajay,3) value of type int and Expecting a result as (ajay, five) use combinebyKey.
•	when we have same key with multiple values exist in different partitions, it will take each key unique and combine all the values. 
combineByKey performs three functions
createCombiner, mergeValues, mergeCombiner

Collect vs cache
groupByKey vs ReducebyKey  vs

One of the Biggest Challenge in spark is Deployment of jobs running in Production clusters.
The Memory calculation,
Resource management,
Allocating the resources to executors are main Criteria.



  



