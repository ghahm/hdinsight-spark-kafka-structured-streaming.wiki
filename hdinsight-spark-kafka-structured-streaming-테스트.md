## [hdinsight-spark-kafka-structured-streaming](https://github.com/Azure-Samples/hdinsight-spark-kafka-structured-streaming) 테스트 중 Tip을 정리

### 1. %%configure -f의 Cell이 No active sessions와 함께 에러가 발생할 경우, Retrieve data on taxi trips의 Cell을 실행한 후 실행하면 실행 가능 (이유는 ???)

### 2. YOUR_ZOOKEEPER_HOSTS 정보는 kafka 클러스터의 ambari의 ZooKeeper 정보에서도 확인 가능하며 2181 포트를 입력하지 않아도 topic 생성 가능 (예: zk0-kafka.ztgnbfvxu2mudoa5h5zzc1uncg.cx.internal.cloudapp.net,zk1-kafka.ztgnbfvxu2mudoa5h5zzc1uncg.cx.internal.cloudapp.net)
