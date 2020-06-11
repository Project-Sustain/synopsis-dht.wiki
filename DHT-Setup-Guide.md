Given below is the list of main steps when setting up a Sustain-DHT cluster.

1. Setting up a Zookeeper cluster.
2. Configuring a storage node
3. Launching the DHT
4. Launching the proxy nodes

# 1. Setting up a Zookeeper Cluster.
Synopsis DHT uses [Apache Zookeeper](https://zookeeper.apache.org/) for membership management. We have tested our implementation with [v3.4.6](https://archive.apache.org/dist/zookeeper/zookeeper-3.4.6/) of Zookeeper.

It is recommended to run an ensemble of Zookeeper to avoid single point of failures. Please follow the [official guide](https://zookeeper.apache.org/doc/r3.4.6/zookeeperStarted.html#sc_RunningReplicatedZooKeeper) on setting up a Zookeeper cluster. Based on our experience, cluster of 3 nodes is sufficient to manage a cluster of few hundred physical nodes.

# 2. Configuring a storage node
