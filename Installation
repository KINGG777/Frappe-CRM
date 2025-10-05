Frappe CRM Installation (Ubuntu 22.04)

1. Create a new user with sudo access
--------------------------------------------------
sudo adduser kingg
sudo usermod -aG sudo kingg
su - kingg

2. Update and upgrade system
--------------------------------------------------
sudo apt-get update && sudo apt-get upgrade -y

3. Install dependencies
--------------------------------------------------
sudo apt-get install git python3-dev python3.10-dev python3-setuptools python3-pip python3-distutils python3.10-venv -y
sudo apt install mariadb-server mariadb-client redis-server xvfb libfontconfig wkhtmltopdf libmysqlclient-dev -y

4. Secure and configure MariaDB
--------------------------------------------------
sudo mysql_secure_installation
sudo nano /etc/mysql/my.cnf
Paste It
******
[mysqld]
character-set-client-handshake = FALSE
character-set-server = utf8mb4
collation-server = utf8mb4_unicode_ci
[mysql]
default-character-set = utf8mb4
******

sudo service mysql restart

5. Install Node.js (via NVM) and Yarn
--------------------------------------------------
curl https://raw.githubusercontent.com/creationix/nvm/master/install.sh | bash
source ~/.profile
nvm install 18
sudo apt-get install npm -y
sudo npm install -g yarn

6. Install Frappe Bench
--------------------------------------------------
sudo pip3 install frappe-bench

7. Initialize new Frappe project
--------------------------------------------------
bench init --frappe-branch version-15 frappe-crm
cd frappe-crm/
bench --version

8. Create new site and install CRM app
--------------------------------------------------
bench new-site crm
bench get-app crm --branch main
bench --site crm install-app crm
bench use crm
bench start
Access CRM Only Using Your PublicIP:8000

9. Start and configure production setup
--------------------------------------------------
bench --site crm enable-scheduler
bench --site crm set-maintenance-mode off
sudo bench setup production kingg

10. Configure NGINX and Supervisor
--------------------------------------------------
bench setup nginx
bench setup supervisor
sudo cp config/supervisor.conf /etc/supervisor/conf.d/frappe-bench.conf
sudo supervisorctl reread
sudo supervisorctl update
sudo systemctl restart supervisor
sudo supervisorctl status
sudo supervisorctl restart all
chmod o+rx /home/kingg
sudo systemctl reload nginx
Now Access CRM Only using Your Public IP 
--------------------------------------------------
Summary
--------------------------------------------------
User: kingg
Database: MariaDB
App: Frappe CRM (v15)
Web Server: Nginx
Process Manager: Supervisor
Dependencies: Node 18, Redis, wkhtmltopdf, Yarn
