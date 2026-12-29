<!-- this is running on ubuntu 24.04 -->

2. Log into your server as root: `ssh root@<your-server-ip>`
3. Update Linux packages: `apt update && apt upgrade -y`
4. Create a new user: `adduser <username>`
5. Add this user to the sudo group: `usermod -aG sudo <username>`
6. Logout from your server: `logout`
7. Log in with your new user account: `ssh <username>@<your-server-ip>`
8. Check if sudo works: `sudo -v` (If you don't get an error, it's good)
9. Create the SSH key folder: `mkdir ~/.ssh && chmod 700 ~/.ssh`
10. Confirm the folder exists: `ls -a`
11. Logout again: `logout`
12. Generate an SSH key on your local machine: `ssh-keygen -t ed25519 -C "your_email@example.com"`
13. Push this SSH key to your server:
  - Windows: `scp $env:USERPROFILE/.ssh/id_ed25519.pub <username>@<your-server-ip>:~/.ssh/authorized_keys`
  - Mac: `scp ~/.ssh/id_ed25519.pub <username>@<your-server-ip>:~/.ssh/authorized_keys`
  - Linux: `ssh-copy-id <username>@<your-server-ip>`
14. Log back into your server: `ssh <username>@<your-server-ip>`
15. Open SSH configuration: `sudo nano /etc/ssh/sshd_config`
  - Disable IPv6: `AddressFamily inet`
  - Disable password: `PasswordAuthentication no`
  - Disable root login: `PermitRootLogin no`
16. If there is an included `.conf` file, make it empty. E.g. `sudo nano /etc/ssh/sshd_config.d/*.conf`
17. Restart SSH: `sudo systemctl restart ssh` (On some distros it's `sshd` instead of `ssh`)
18. Logout, verify that root + password logins are disabled
19. Log back into your server
20. Install firewall: `sudo apt install ufw`
21. Whitelist ports: `sudo ufw allow ssh` + `http` + `https`
22. Enable firewall: `sudo ufw enable`
23. Check firewall status: `sudo ufw status`
24. Open firewall rules: `sudo nano /etc/ufw/before.rules`
  - Add this to the `INPUT` block: `-A ufw-before-input -p icmp --icmp-type echo-request -j DROP`
25. Reboot the server: `sudo reboot`. Log back in once the server is reachable again.
26. Download & install Node.js:
  - `curl -fsSL https://deb.nodesource.com/setup_22.x -o nodesource_setup.sh`
  - `sudo -E bash nodesource_setup.sh`
  - `sudo apt-get install nodejs -y`
27. Check Node + NPM version: `node -v`, `npm -v`
28. Install Git & check version: `sudo apt install git`, `git -v`
29. Install PostgreSQL: `sudo apt install postgresql postgresql-contrib`
30. Start PostgreSQL: `sudo systemctl start postgresql.service`
31. Check if PostgreSQL is running: `sudo service postgresql status`
32. Start the Postgres prompt: `sudo -u postgres psql`
33. Run these commands inside PostgreSQL to create a database + user:
  - `CREATE DATABASE <database_name>;`
  - `CREATE USER <username> WITH ENCRYPTED PASSWORD '<password>';`
  - `ALTER ROLE <username> SET client_encoding TO 'utf8';`
  - `ALTER ROLE <username> SET default_transaction_isolation TO 'read committed';`
  - `ALTER ROLE <username> SET timezone TO 'UTC';`
  - `GRANT ALL PRIVILEGES ON DATABASE <database_name> TO <username>;`
  - `\c <database_name> postgres`
  - `GRANT ALL PRIVILEGES ON SCHEMA public TO <username>;`
  - `GRANT ALL PRIVILEGES ON ALL TABLES IN SCHEMA public TO <username>;`
  - `GRANT ALL PRIVILEGES ON ALL SEQUENCES IN SCHEMA public TO <username>;`
  - ` ALTER DEFAULT PRIVILEGES FOR ROLE postgres IN SCHEMA public`
  - `GRANT ALL PRIVILEGES ON TABLES TO <username>;`

  - `ALTER DEFAULT PRIVILEGES FOR ROLE postgres IN SCHEMA public`
  - `GRANT ALL PRIVILEGES ON SEQUENCES TO <username>;`
  - `GRANT CREATE ON SCHEMA public TO <username>;`
  


34. Exit PostgreSQL: `\q`
34. install postgis:
    - sudo apt update
    - sudo apt install postgresql-16-postgis-3 -y
    - sudo -u postgres psql
    - \c plazorah
    - CREATE EXTENSION postgis;

# Backing up your postgresql using pgbackrest and s3 bucket
sudo apt update
sudo apt install pgbackrest -y
pgbackrest version

sudo vim /etc/pgbackrest.conf
```js
# instert this inside the  /etc/pgbackrest.conf
[plazorah]
pg1-path=/var/lib/postgresql/16/main

[global]

# S3 repository configuration
repo1-type=s3
repo1-s3-bucket=plazorah-postgres-backups
repo1-s3-region=eu-west-1
repo1-s3-endpoint=s3.eu-west-1.amazonaws.com
repo1-path=/plazorah

# S3 credentials
repo1-s3-key=YOUR_AWS_ACCESS_KEY
repo1-s3-key-secret=YOUR_AWS_SECRET_KEY

# Backup retention
repo1-retention-full=4

# S3 performance
repo1-bundle=y

# Compression
compress-type=zst

# Backup performance
start-fast=y
```
sudo vim /etc/postgresql/16/main/postgresql.conf

```js
# modify this where where necessary
archive_mode = on

archive_command = 'pgbackrest --stanza=plazorah archive-push %p'
```
sudo systemctl restart postgresql
sudo -u postgres psql -c "SHOW archive_mode;"

sudo -u postgres pgbackrest \
  --stanza=plazorah \
  stanza-create                 ----------- this is used to ensure the system is set for backup with s3

sudo -u postgres pgbackrest \
  --stanza=plazorah \
  check                            ----------- this is used to check the system is set for backup with s3

sudo -u postgres pgbackrest \
  --stanza=plazorah \
  --type=full \
  backup                          ---------- this is used for  full backup backup

sudo -u postgres pgbackrest \
  --stanza=plazorah \
  --type=incr \
  backup                          ----------this is used for  incremental backup
  
sudo -u postgres pgbackrest \
  --stanza=plazorah \
  info                             -------- this is used to check all bqackups done


sudo apt update
sudo apt install cron -y
sudo systemctl enable cron
sudo systemctl start cron
sudo systemctl status cron
sudo -u postgres crontab -e
```
# FULL BACKUP EVERY SUNDAY AT MIDNIGHT
0 0 * * 0 /usr/bin/pgbackrest --stanza=plazorah --type=full backup >> /var/log/pgbackrest/backup.log 2>&1

# INCREMENTAL BACKUP MONDAY TO SATURDAY AT MIDNIGHT
0 0 * * 1-6 /usr/bin/pgbackrest --stanza=plazorah --type=incr backup >> /var/log/pgbackrest/backup.log 2>&1

```
sudo -u postgres crontab -l


# To restore the database with the backup
after installing postgres and pgbackrest  then run the following
sudo -u postgres pgbackrest   --stanza=plazorah   restore
sudo systemctl stop postgresql
sudo systemctl start postgresql


# Install PM2
sudo npm install -g pm2

# Build your backend
npm run build

# Start your backend with PM2
pm2 start dist/src/index.js --name plazorah -i 4
# if its already running single instatnce before delete first then start
pm2 delete plazorah                                                                     

# if its already running multiple instance  before delete first then start
pm2 scale plazorah 7

# Check status
pm2 status

# View logs
pm2 logs plazorah

# Restart backend
pm2 restart plazorah

# Clear logs
pm2 flush

# Configure startup after reboot
pm2 startup

# Save running processes
pm2 save

# Stop your backend
pm2 stop plazorah

# Remove backend from PM2
pm2 delete plazorah

# Monitor CPU and memory
pm2 monit

# View process details
pm2 show plazorah

# to restart plazorah backend
npm run build
pm2 restart plazorah

# logs the error
pm2 logs plazorah --err --lines 100

# To point your Plazorah domain (plazorah.com) to your VPS
![alt text](image.png)
![alt text](image-1.png)

# Installing nginx 
sudo apt update
sudo apt install nginx -y
sudo systemctl enable nginx
sudo systemctl start nginx

# Connect your domain to nginx
sudo vim /etc/nginx/sites-available/plazorah
paste this in there
```
server {
    listen 80;
    server_name api.plazorah.com;

    location / {
        proxy_pass http://127.0.0.1:3002;

        proxy_http_version 1.1;

        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;

        # Socket.IO / WebSocket
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection "upgrade";

        # Connection timeouts
        proxy_connect_timeout 60s;
        proxy_send_timeout 3600s;
        proxy_read_timeout 3600s;
    }
}

```
sudo ln -s /etc/nginx/sites-available/plazorah /etc/nginx/sites-enabled/
sudo nginx -t
sudo systemctl reload nginx

# enable https for api.plazorah.com . install certbot
sudo apt update
sudo apt install certbot python3-certbot-nginx -y
sudo certbot --nginx -d api.plazorah.com

# Test automatic renewal of SSL certificate
sudo systemctl status certbot.timer
sudo certbot renew --dry-run



# Installing redis
sudo apt update
sudo apt upgrade -y
sudo apt install redis-server -y
sudo systemctl enable redis-server
sudo systemctl start redis-server





After the DNS changes are applied (this can take up to 48h), your Next.js website will be reachable under your domain name with an active SSL certificate. Subscribe to [Coding in Flow](https://www.youtube.com/c/codinginflow?sub_confirmation=1) for more Next.js and web dev tutorials!
