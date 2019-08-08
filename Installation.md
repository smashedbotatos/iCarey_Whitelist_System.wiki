## Prerequisites
* Linux OS (Ubuntu, CentOS)
* Apache or NGINX
* PHP 7+
* MySQL or Mariadb
* NodeJS 10.x (Discord Bot)
* Python 3 (Stats Script)

#### You must also have the following information.
* The username of the user that owns/run the minecraft process on the server.
  * Access to this users home directory. 
  * The example I use here is the user `smashedbotatos`, the home directory for this user is `/home/smashedbotatos`

## Database Installation
1. From the release `iCarey_Whitelist_System_*.zip`, upload the file `minecraft.sql` from the database folder to your server. 
2. Log in to the remote server via SSH and import the database to MySQL `mysql -u username -p database_name < minecraft.sql` <br>
  a. If you already have a SQL database for Minecraft "database_name" will be that database and `username` will be the user that owns it, and skip step 3. <br>
  b. If you do no have a SQL database for Minecraft "database_name" can be any name you choose.
3. Create a MySQL user and grant access to the imported database. <br>
  a. Login to MySQL on the server from the command line. `mysql -u root -p` <br>
  b. Create the new user `CREATE USER 'user'@'localhost';` <br>
  c. Give user access to the new database and set a password `GRANT ALL PRIVILEGES ON database_name.* TO 'user'@'localhost' IDENTIFIED BY 'password';` <br>
  d. Reload newly assigned privileges `FLUSH PRIVILEGES;` and quit `quit;`

## Website Installation
1. From the release `iCarey_Whitelist_System_*.zip`, upload the `html` folder to your server.
2. Copy all of the files/folder inside the `html` folder to your webroot. Default for Apache is `/var/www/html`
3. Give the files/folders correct permissions. <br>
   a. Change the owner/group of the webroot for the site. `sudo chown smashedbotatos:www-data -R /var/www/html` <br>
      1a. replace `smashedbotatos` with the user that owns/runs the Minecraft process. <br>
      2a. Replace `/var/www/html` with your webroot directory. <br>
   b. Give write access to the `img/skins` folder. <br>
      1b. `sudo chown g+w -R /var/www/img/skins` <br>
4. Edit the config `includes/config.ini.php` [Web Config Breakdown](https://github.com/smashedbotatos/iCarey_Whitelist_System/wiki/Website-Configuration)
5. Browse to the website and login using the credentials `demo@icarey.net` password `testme19`
#### MinecraftStats script Installation (For stats/awards on the site)
1. From the release `iCarey_Whitelist_System_*.zip`, upload the `bin` folder to your minecraft users home directory. <br>
   a. This location for me is `/home/smashedbotatos` so full path to `bin` is `/home/smashedbotatos/bin` <br>
2. Create a cron job for the script to update the stats to the website. (This must be done as the user that owns the minecraft process) <br>
   a. `crontab -e` <br>
   b. Add the line `*/5 * * * * python3 /home/smashedbotatos/bin/mcstats/update.py -s /your/minecraft/server/folder/ -d /var/www/html/data --inactive-days 30` <br>
3. After 5 minutes. Browse to your website and check for user data on the hall of fame page. <br>
    a. If your server has no user data, because nobody has logged in yet. It will be empty. 