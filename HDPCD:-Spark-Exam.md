# **1 : Write a Spark Core application in Python or Scala**

package hdpcd_spark_qa
import org.apache.spark.SparkContext
import org.apache.spark.SparkContext._
import org.apache.spark.SparkConf

object SimpleApp {
  def main(args: Array[String])
 {
    val prodinfo = "/usr/hdp/prodinfo/prod_info.txt" 
    val conf = new SparkConf().setAppName("Simple Application")
    val sc = new SparkContext(conf)
    val prod_info = sc.textFile(prodinfo, 2).cache()
    val iphone_count = prod_info.filter(line => line.contains("Iphone")).count()
    val nokia_count = prod_info.filter(line => line.contains("Nokia")).count()
    val google_count = prod_info.filter(line => line.contains("Google")).count()

    println(s"iphones: $iphone_count, Nokia: $nokia_count",google:$google_count )
    sc.stop()
  }
}


