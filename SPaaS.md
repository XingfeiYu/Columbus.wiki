
### Install Scala from IntelliJ
https://www.scala-lang.org/download/

### Install Kafka
https://kafka.apache.org/quickstart

### Install Cassandra
https://medium.com/@areeves9/cassandras-gossip-on-os-x-single-node-installation-of-apache-cassandra-on-mac-634e6729fad6

### Run the program on your Mac
* Go to Kafka folder, start a zookeeper 
    _bin/zookeeper-server-start.sh config/zookeeper.properties_

* Start Kafka server
_bin/kafka-server-start.sh config/server.properties_

* Check the topics already created
_bin/kafka-topics.sh --list --zookeeper localhost:2181_

* Create a topic
_bin/kafka-topics.sh --create --zookeeper localhost:2181 --replication-factor 1 --partitions 1 --topic sales_

* Send some message to Kafka...

* Start Cassandra
_cassandra -f_

* Access the Cassandra Query Language shell 
_cqlsh _

* Review all key spaces
_DESCRIBE KEYSPACES_

* Create a key space
_    CREATE KEYSPACE test01_
    _WITH REPLICATION = {_
        _'class': 'SimpleStrategy', _
        _'replication_factor': 1_
    _};_


* Create table if needed.


