# ODBC Driver installation for Linux: <br>
(This step has already been described earlier in Zabbix Installation)

```bash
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
```

# Grant monitoring permissions:

```sql
-- create a zabbix user

--

-- PERMS FOR Zabbix_monitor:

USE msdb;

GRANT SELECT ON OBJECT::msdb.dbo.sysjobs TO zabbix_monitor;

GRANT SELECT ON OBJECT::msdb.dbo.sysjobservers TO zabbix_monitor;

GRANT SELECT ON OBJECT::msdb.dbo.sysjobactivity TO zabbix_monitor;

GRANT EXECUTE ON OBJECT::msdb.dbo.agent_datetime TO zabbix_monitor;

GRANT SELECT ON sysjobservers TO zabbix_monitor;
```

When creating a login don’t forget to turn it into a user of a msdb database

**Note! Credentials in the** `**odbc.ini**` **do not work for MSSQL.**

[Microsoft SQL monitoring and integration with Zabbix](https://www.zabbix.com/integrations/mssql#mssql_odbc)

to see the name of the driver:
``` bash
cat /etc/odbcinst.ini 
```

# Configuration:

``` bash
sudo nano /etc/odbc.ini
```

```bash
[SRV-YK-SQL] # Name of your DSN (System data source name.)
Description = MSSQL server
Driver = ODBC Driver 18 for SQL Server # Must match the one in 
Server = 192.168.175.112
Port = 1433
User = zabbix_monitor
Password = Pa$$w0rd
Database = msdb
TrustServerCertificate = yes
Trace = yes
TraceFile = /tmp/odbc_trace.log
```
Put the macros on the MSSQL host machine:
![image](https://github.com/user-attachments/assets/41cd60dd-f268-4e48-8cdc-815202948faf)


