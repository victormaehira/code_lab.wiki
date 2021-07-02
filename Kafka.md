Kafka

git clone https://github.com/victormaehira/cp-docker-images

cd cp-docker-images\examples\kafka-single-node

docker-compose up -d

docker-compose ps

docker-compose logs zookeeper | grep -i binding

docker-compose logs kafka

docker-compose exec kakfa kafka-topics --create --topic meu-primeiro-topic --partitions 1 --replication-factor 1 --if-not-exists --zookeeper zookeeper:2181



