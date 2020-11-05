docker run -p 3306:3306 --name dev-mysql -e MYSQL_ROOT_PASSWORD=root -e MYSQL_DATABASE=smartcity -d mysql:5.7

docker exec -it dev-mysql /bin/bash<br>
mysql -h localhost -uroot -P 3306 -p