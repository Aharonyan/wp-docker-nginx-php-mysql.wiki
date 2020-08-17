**Enter to youre server using SSH**

`ssh root@ip_address`

**Create new user and give him sudo permitions**

`sudo adduser user_name`

`usermod -aG sudo user_name`

then log in with the new user credentials `ssh user_name@ip_adress`

****Generate ssh keys****

```ssh-keygen -t rsa```

**Creat swap file**

`sudo fallocate -l 4G /swapfile`

**Change permissions swap file**

`sudo chmod 600 /swapfile`

**Tell the system that this is a swap file**

`sudo mkswap /swapfile`

**Activating swap file**

`sudo swapon /swapfile`

**Installing text editor nano**

`sudo apt install nano`

**Need if you want to copy ssh key**

`sudo apt install vim`

**Adding line of code too this file to activate swap file on a system boot**

`sudo nano /etc/fstab`

**Line of code:** `/swapfile none swap sw 0 0`

**Installing docker**

`curl https://get.docker.com > install-docker.sh`

`chmod 755 install-docker.sh`

`sudo ./install-docker.sh`

**Add your user to docker group to not use sudo before command**

`sudo usermod -aG docker user_name`

**Install docker compose**

`https://docs.docker.com/compose/install/`

**Cloning docker repo**

`git clone https://github.com/Aharonyan/wp-docker-nginx-php-mysql www`

**Open www/.env file and change MySQL root password**

**Go to folder www**

`docker-compose up -d`

**Make public folder writable by www-data user**

`sudo chown -R www-data:www-data www/web/public`

**Create a folder with a domain name in `www/web/public`**

**Add DB in PHPMyAdmin in `youre_server_ip:8080`**

Now it needs to be working!

**If you need to add cron job to docker in your server**

https://github.com/Aharonyan/wp-docker-nginx-php-mysql/wiki/Cron-usage