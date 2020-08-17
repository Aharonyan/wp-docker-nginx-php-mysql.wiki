**Start the application from root folder:**
 ```sh
 docker-compose up -d
 ```
**Docker container shell access**
```sh
docker exec -it container_name bash
```
**Start already created docker images**
```sh
sudo docker-compose start
```
**Stop already created docker images**
```sh
docker-compose stop
```
**Stop and clear services**
this will delete stop and delete docker images
```sh
docker-compose down -v
```
**Use when Dockerfile has changed**
```sh
docker-compose up -d --force-recreate --build
```
** Backup database **
```sh
docker exec www-mysql /usr/bin/mysqldump -u root --password=root DATABASE > backup.sql
```
**Restore**
```sh
cat backup.sql | docker exec -i www-mysql /usr/bin/mysql -u root --password=root DATABASE
```
