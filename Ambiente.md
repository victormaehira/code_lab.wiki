docker run -p 3306:3306 --name dev-mysql -e MYSQL_ROOT_PASSWORD=root -e MYSQL_DATABASE=smartcity -d mysql:5.7

docker exec -it dev-mysql /bin/bash<br>
mysql -h localhost -uroot -P 3306 -p

***
Dica para testar com MySQL docker local:

docker run -p 3306:3306 --name dev-mysql -e MYSQL_ROOT_PASSWORD=root -d mysql:5.7

docker exec -it dev-mysql /bin/bash<br>
mysql -h localhost -uroot -P 3306 -p<br>
_mysql> show databases;_<br>
_mysql> create database cryptoapi;_<br>


***
TODO<br>
Obs: new MySQL versions can throw this Exception:<br>
_Caused by: java.sql.SQLException: Unable to load authentication plugin 'caching_sha2_password'._

***
docker run --name mongodb -p 27017:27017 -d mongo:4.2.3

***
ReactJS

Create reactJs app: npx create-react-app e-glicemia-frontend

npm start

***
MYSQL no openshift<br>
oc new-app -e MYSQL_DATABASE=vitalsigns -e MYSQL_ROOT_PASSWORD=root mysql:5.7