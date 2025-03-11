```bash
# update and upgrade your packages
sudo apt update && sudo apt upgrade -y

# install apache2 and php with its composants
sudo apt-get install apache2 php8.3-mysqli php8.3-bcmath php8.3-mbstring php8.3-sockets php8.3-gd php8.3-xml php8.3-xmlwriter php8.3-xmlreader php8.3-ctype -y

# install mysql server and start it
sudo apt-get install mysql-server -y
sudo systemctl enable mysql
sudo systemctl enable apache2
sudo service mysql start

# start apache2
sudo service apache2 start

# secure mysql installation
sudo mysql_secure_installation
y
1
y
y
y
y
# Set MySQL root password with native authentication
sudo mysql -u root

# change the root password. replace #password by your own.
ALTER USER 'root'@'localhost' IDENTIFIED WITH mysql_native_password BY '#Password';
FLUSH PRIVILEGES;
EXIT;

# install ODBC driver
# Source : https://learn.microsoft.com/en-us/sql/connect/odbc/linux-mac/installing-the-microsoft-odbc-driver-for-sql-server?view=sql-server-ver16&tabs=ubuntu18-install%2Cubuntu17-install%2Cubuntu16-install%2Credhat7-13-install%2Crhel7-offline

# Download the package to configure the Microsoft repo
curl -sSL -O https://packages.microsoft.com/config/ubuntu/$(grep VERSION_ID /etc/os-release | cut -d '"' -f 2)/packages-microsoft-prod.deb

# Install the package
sudo dpkg -i packages-microsoft-prod.deb

# Delete the file
rm packages-microsoft-prod.deb

# Install the driver
sudo apt-get update
sudo ACCEPT_EULA=Y apt-get install -y msodbcsql18

# optional: for bcp and sqlcmd
sudo ACCEPT_EULA=Y apt-get install -y mssql-tools18
echo 'export PATH="$PATH:/opt/mssql-tools18/bin"' >> ~/.bashrc
source ~/.bashrc

# optional: for unixODBC development headers
sudo apt-get install -y unixodbc-dev

# to be able to run these from zabbix web page
sudo apt install nmap -y
sudo apt install traceroute -y

# Zabbix installation
wget https://repo.zabbix.com/zabbix/7.2/release/ubuntu/pool/main/z/zabbix-release/zabbix-release_latest_7.2+ubuntu24.04_all.deb

sudo dpkg -i zabbix-release_latest_7.2+ubuntu24.04_all.deb

sudo apt update

sudo apt install zabbix-server-mysql zabbix-frontend-php zabbix-apache-conf zabbix-sql-scripts zabbix-agent -y

mysql -uroot -p  
# Password 
create database zabbix character set utf8mb4 collate utf8mb4_bin;  
create user zabbix@localhost identified by 'Pa$$w0rd';  
grant all privileges on zabbix.* to zabbix@localhost;  

# This command will cause a warning since it's deprecated and will be removed in a future release. 

# To verify : SHOW WARNINGS
set global log_bin_trust_function_creators = 1;  
quit;

# This will take a while
zcat /usr/share/zabbix/sql-scripts/mysql/server.sql.gz | mysql --default-character-set=utf8mb4 -uzabbix -p zabbix
# Password

mysql -uroot -p  
# Password

# This command will cause a warning too
set global log_bin_trust_function_creators = 0;  
quit;


sudo nano /etc/zabbix/zabbix_server.conf
# DBPassword=password
# ListenPort=10051
# StatsAllowedUP=192.168.175.0/24

sudo nano /etc/zabbix/zabbix_agentd.conf
# Server=192.168.175.110
# ListenPort=10050
# ServerActive=192.168.175.110
# Hostname=zabbix-srv  
# RefreshActiveChecks=5
# HeartbeatFrequency=60
# AllowRoot=0


sudo systemctl restart zabbix-server zabbix-agent apache2  
sudo systemctl enable zabbix-server zabbix-agent apache2
```
Where "#Password" - enter your own password.

