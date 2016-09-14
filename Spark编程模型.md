#
#在对Spark的设计进行全面的介绍前，先介绍SparkContext对象以及Spark shell
#后面通过他们来了解Spark编程模型的基础知识
#SparkContext类与SparkConf类
#任何Spark程序的编写都是从SparkContext或者用Java编写是的
#JavaSparkContext)开始的，SparkContext的初始化需要一个
#SparkConf对象,后者包含了Spark集群配置的各种参数(比如主节点的URL)
#初始化后,我们便可用SparkContext对象所包含的各种方法来创建和操作分布式
#数据集和共享变量,Spark shell(在Scala和Python下可以,java不支持)
#能自动完成上述初始化,若要用Scala代码来实现的话,可以参照如下代码：
#var conf=new SparkConf().setAppName("Test Spark App")
#,setMaster("local[4]");val sc=new SparkContext(conf);
#这段代码会创建一个4线程的SparkContext,并将其相应的任务命名
#为Test Spark APP,我们也可以通过如下方式调用SparkContext
#的简单构造函数,以默认的参数值来创建相应的对象,其效果一样
#var sc=new SparkContext("local[4]","Test Spark App");
#Spark Shell
#Spark支持Scala或者Python REPL(Read-Eval-Print-Loop即交互
#式shell)来进行交互式程序编写,由于输入的店会被立即计算
#shell能在输入代码时给出实时反馈.在Scala shell里,命令执行结果
#的值与类型在代码执行完成后也会显示出来。
#要想通过Scala来使用Spark shell，只需从Spark的主目录执行./bin/spark-shell。它会启动Scala shell并初始化一个SparkContext对象。
#我们可以通过sc这个Scala值来调用这个对象
#要想在Python shell中使用Spark，直接运行./bin/pyspark命令即可。与Scala shell类似， 
#Python下的SparkContext对象可以通过Python变量sc来调用。
#弹性分布式数据集(RDD)
#RDD(Resilient Distribution Dataset弹性分布式数据集)是Spark的核心概念之一
#一个RDD代表一系列的"记录"(严格来说,某些类型的对象)
#这些记录被分配或分区到一个集群的多个节点上(在本地模式下,
#可以理解为单个进行里的多个线程上)Spark中的RDD具备容错性
#即当某个节点或任务失败时（因非用户代码错误的原因而引起，如硬件故障、网络不通等），
#RDD会在余下的节点上自动重建，以便任务能最终完成。
#1.创建RDD
#RDD可从现有的集合创建,比如Scala shell中:
#val collection=List("a","b","c","d","e");
#val rddFromCollection=sc.parallelize(collection);
#RDD也可以基于Hadoop的输入源创建,比如本地文件系统
#HDFS和Amazon S3,基于Hadoop的RDD可以使用任何使用Hadoop
#InputFormat接口的输入格式,包括文本文件,其他Hadoop标准格式
#Hbase,Cassandra等,举例说明如何用本地文件系统里的文件创建RDD
#val rddFromTextFile=sc.textFile("LICENSE");
#上述代码的textFile函数(方法)会返回以RDD对象,该对象的每一条记录都是
#一个表上文本文件某一行文件的String（字符串）对象
#2.Spark操作

