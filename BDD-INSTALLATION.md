image docker:
 - _sudo docker pull mysql:latest_

création du container:
 - _sudo docker run --name=mysql -e MYSQL_ROOT_PASSWORD=XXX -d -p 3306:3306 mysql:latest_

lancement du container:
 - _sudo docker exec -ti mysql bash_