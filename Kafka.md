Kafka

git clone https://github.com/victormaehira/cp-docker-images

cd cp-docker-images\examples\kafka-single-node

docker-compose up -d

docker-compose ps

docker-compose logs zookeeper | grep -i binding

docker-compose logs kafka

docker-compose exec kafka kafka-topics --create --topic meu-primeiro-topic --partitions 1 --replication-factor 1 --if-not-exists --zookeeper zookeeper:2181

docker-compose exec kafka kafka-topics --describe --topic meu-primeiro-topic --zookeeper zookeeper:2181

docker-compose exec kafka bash -c "seq 100 | kafka-console-producer --request-required-acks 1 --broker-list localhost:29092 --topic meu-primeiro-topic && echo 'Produced 100 messages.'"

docker-compose exec kafka kafka-console-consumer --bootstrap-server localhost:29092 --topic meu-primeiro-topic --from-beginning --max-messages 100



