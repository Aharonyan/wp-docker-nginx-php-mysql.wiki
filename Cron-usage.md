Some times we need to do more and complexes thinks with cron and if we do not change the cron running to the server-side it will slow up the site performance.
Cron installed in the www-php_wp-cli container, what wee need to do

**Enter to the container** 
```sh
docker exec -it www-php_wp-cli bash
```
**We need to open the crontab file** 
```sh
crontab -e
```
**!Important the path of corn can be different that is why copy path from env for this docker setup this here it is, add to crontab too**

`PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin`

**And here we can add for example the code that will run wp cron every 1 minute** 
```sh
* * * * *  cd /var/www/html/public/your_wp_directory; /bin/wp cron event run --due-now >/dev/null 2>&1 --allow-root
```

**If you using [action scheduler](https://actionscheduler.org/) and it is stuck**
```sh
wp action-scheduler run --allow-root
```