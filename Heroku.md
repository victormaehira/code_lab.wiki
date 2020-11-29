heroku login

heroku create crypto-mgm-api

https://financial-mgm-api.herokuapp.com/ | https://git.heroku.com/financial-mgm-api.git

heroku addons:create jawsdb

heroku config:get JAWSDB_URL

heroku config:set JDBC_DATABASE_URL=jdbc:mysql://blabla:3306/blabla JDBC_DATABASE_USERNAME=blabla JDBC_DATABASE_PASSWORD=blabla

heroku config

heroku logs --tail -a crypto-mgm-api