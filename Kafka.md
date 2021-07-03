Kafka

Exemplos (spring sample): https://github.com/eugenp/tutorials/tree/master/spring-kafka

Exemplos (kafka docker): https://github.com/confluentinc/cp-docker-images/tree/5.3.3-post/examples/kafka-single-node

git clone https://github.com/victormaehira/cp-docker-images

cd cp-docker-images\examples\kafka-single-node

docker-compose up -d

docker-compose ps

docker-compose logs zookeeper | grep -i binding

docker-compose logs kafka

docker-compose exec kafka kafka-topics --create --topic meu-primeiro-topic --partitions 1 --replication-factor 1 --if-not-exists --zookeeper zookeeper:2181

docker-compose exec kafka kafka-topics --describe --topic meu-primeiro-topic --zookeeper zookeeper:2181

<hr>
<pre>
$ bin/kafka-topics.sh --create --zookeeper localhost:2181 --replication-factor 1 --partitions 1 --topic baeldung
$ bin/kafka-topics.sh --create --zookeeper localhost:2181 --replication-factor 1 --partitions 5 --topic partitioned
$ bin/kafka-topics.sh --create --zookeeper localhost:2181 --replication-factor 1 --partitions 1 --topic filtered
$ bin/kafka-topics.sh --create --zookeeper localhost:2181 --replication-factor 1 --partitions 1 --topic greeting

docker-compose exec kafka kafka-topics --create --topic baeldung --partitions 1 --replication-factor 1 --if-not-exists --zookeeper zookeeper:2181
docker-compose exec kafka kafka-topics --create --topic partitioned --partitions 5 --replication-factor 1 --if-not-exists --zookeeper zookeeper:2181
docker-compose exec kafka kafka-topics --create --topic filtered --partitions 1 --replication-factor 1 --if-not-exists --zookeeper zookeeper:2181
docker-compose exec kafka kafka-topics --create --topic greeting --partitions 1 --replication-factor 1 --if-not-exists --zookeeper zookeeper:2181

docker-compose exec kafka kafka-topics --describe --topic baeldung --zookeeper zookeeper:2181
docker-compose exec kafka kafka-topics --describe --topic partitioned --zookeeper zookeeper:2181
docker-compose exec kafka kafka-topics --describe --topic filtered --zookeeper zookeeper:2181
docker-compose exec kafka kafka-topics --describe --topic greeting --zookeeper zookeeper:2181

docker-compose exec kafka bash -c "seq 100 | kafka-console-producer --request-required-acks 1 --broker-list localhost:29092 --topic meu-primeiro-topic && echo 'Produced 100 messages.'"

docker-compose exec kafka kafka-console-consumer --bootstrap-server localhost:29092 --topic meu-primeiro-topic --from-beginning --max-messages 100
</pre>


