Kafka

git clone https://github.com/victormaehira/cp-docker-images

cd cp-docker-images\examples\kafka-single-node

docker-compose up -d

docker-compose ps

docker-compose logs zookeeper | grep -i binding

docker-compose logs kafka

