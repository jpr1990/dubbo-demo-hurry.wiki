客户端连接zookeeper并操作它

下面演示如何强制删除一个zookeeper节点
[root@WaterServer ~]# /water/pgs/zookeeper-3.4.6/bin/zkCli.sh -server localhost:2181
[zk: localhost:2181(CONNECTED) 0] ls /
[**dubbo**, disLocks, root, zookeeper]
[zk: localhost:2181(CONNECTED) 1] delete /dubbo
Node not empty: /dubbo
[zk: localhost:2181(CONNECTED) 2] ls /
[dubbo, disLocks, root, zookeeper]
[zk: localhost:2181(CONNECTED) 3] delete /dubbo/*
Node does not exist: /dubbo/*
[zk: localhost:2181(CONNECTED) 4] help
....命令不懂的话就help一下

[zk: localhost:2181(CONNECTED) 0] rmr /dubbo
[zk: localhost:2181(CONNECTED) 1] ls /
[disLocks, root, zookeeper]
[zk: localhost:2181(CONNECTED) 2]
已经成功删除节点/dubbo！


