# Hadoop
Software platform that lets one easily write and run applications that process vast amounts of data. 
It includes:
* MapReduce – offline computing engine
* HDFS – Hadoop distributed file system


Here's what makes it especially useful:

**Scalable:** It can reliably store and process petabytes.

**Economical:** It distributes the data and processing across clusters of commonly available computers (in thousands).

**Efficient:** By distributing the data, it can process it in parallel on the nodes where the data is located.

**Reliable:** It automatically maintains multiple copies of data and automatically redeploys computing tasks based on failures.

### What does it do?
* Hadoop implements Google’s MapReduce, using HDFS
* MapReduce divides applications into many small blocks of work. 
* HDFS creates multiple replicas of data blocks for reliability, placing them on compute nodes around the cluster. 
* MapReduce can then process the data where it is located. 
* Hadoop ‘s target is to run on clusters of the order of 10,000-nodes.

![mr](https://user-images.githubusercontent.com/20734777/48350524-80d56700-e6ad-11e8-86c0-2f06f0cdc96b.jpg)





