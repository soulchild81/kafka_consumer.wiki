* Kafka 정리
 - 구성
       프로듀서 : 카프카와 통신하면서 메시지를 보내는 역할
       컨슈머 : 카프카와 통신하면서 메시지를 가져오는 역할
       주키퍼 : 컨슈머와 통신, 카프카의 메타데이터 정보를 저장, 카프카의 상태관리 등 목적으로 이용

 - 실행
       주키퍼 실행 : bin/zookeeper-server-start.sh -daemon config/zookeeper.properties
       카프카 실행 : bin/kafka-server-start.sh -daemon config/server.properties
            확인 : netstat -an | grep 2181

 - Producer 실행
       카프카 토픽 생성 : bin/kafka-topics.sh --create --topic event1 --bootstrap-server localhost:9092
        --create : 생성
        --topic  : topic 명
        --bootstrap-server : 연결한 카프카 서버 주소
        --partitions : 생성하는 토픽의 파티션 수
        --replication-factor : 생성하는 토픽의 각 파티션의 replication-factor 개수
      토픽 확인 : bin/kafka-topics.sh --describe --topic data-event --bootstrap-server localhost:9092
      토픽 프로듀서 추가 : bin/kafka-console-producer.sh --topic event1 --bootstrap-server localhost:9092

 - Consumer 실행 : bin/kafka-console-consumer.sh --topic event1 --from-beginning --bootstrap-server localhost:9092


 