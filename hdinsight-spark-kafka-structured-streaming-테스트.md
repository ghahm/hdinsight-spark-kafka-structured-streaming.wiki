## [hdinsight-spark-kafka-structured-streaming](https://github.com/Azure-Samples/hdinsight-spark-kafka-structured-streaming) 테스트 중 Tip을 정리

### 본 테스트는 Spark 클터스터의 Jupyter 노트북의 spark-structured-streaming-kafka.ipynb 코드에서 Kafka의 Provider 역할을 수행하고 Spark에서 배치와 Streaming으로 Read 후 Blob에 저장하는 시나리오

1. %%configure -f의 Cell이 No active sessions와 함께 에러가 발생할 경우, Retrieve data on taxi trips의 Cell을 실행한 후 실행하면 실행 가능 (이유는 ???)

2. YOUR_ZOOKEEPER_HOSTS 정보는 kafka 클러스터의 ambari --> ZooKeeper --> Config 정보에서도 확인 가능 / topic 생성 (예: zk0-kafka.ztgnbfvxu2mudoa5h5zzc1uncg.cx.internal.cloudapp.net:2181,zk1-kafka.ztgnbfvxu2mudoa5h5zzc1uncg.cx.internal.cloudapp.net:2181)

3. YOUR_KAFKA_BROKER_HOSTS 정보는 kafka 클러스터의 ambari --> Kafka --> Config 정보에서도 확인 가능 (예 : "wn0-skiska.uft4ti2a3t5elowntdozptw4zf.syx.internal.cloudapp.net:9092,wn1-skiska.uft4ti2a3t5elowntdozptw4zf.syx.internal.cloudapp.net:9092,wn2-skiska.uft4ti2a3t5elowntdozptw4zf.syx.internal.cloudapp.net:9092,wn3-skiska.uft4ti2a3t5elowntdozptw4zf.syx.internal.cloudapp.net:9092")