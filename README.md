Sparta LMS – Node.js Test App
================================

Sparta is a learning management application for learners taking various tech courses such as web development, graphics design, and DevOps. The app is built with Node.js and connects to a MongoDB database using a configurable DB_HOST environment variable. 

--------------------------------
Repository
--------------------------------

Clone the repository from GitHub:

git clone https://github.com/Smartflix/nodejs2-sparta-test-app-2025.git
cd nodejs2-sparta-test-app-2025/app

--------------------------------
Architecture Overview
--------------------------------

- App server:
  - Node.js application, listens on port 3000.
  - Managed by PM2 in production.
- Database server:
  - MongoDB 7.x running on a separate EC2 instance.
- Reverse proxy (optional):
  - Caddy (or Nginx) in front of the Node.js app, handling HTTP/HTTPS and proxying to port 3000. 
--------------------------------
Environment Variables
--------------------------------

Required environment variable:

- DB_HOST – MongoDB connection string,

  export DB_HOST="mongodb://DB-IP-ADDRESS:27017/posts"

Replace DB-IP-ADDRESS with the IP address (or hostname) of your MongoDB server.
The app listens on port 3000, so ensure security groups/firewalls are configured appropriately.

--------------------------------
1. App EC2 Setup (Node.js on Ubuntu)
--------------------------------

1.1 Update System

sudo apt update && sudo apt upgrade -y

1.2 Clone Repo and Enter App Directory

git clone https://github.com/Smartflix/nodejs2-sparta-test-app-2025.git
cd nodejs2-sparta-test-app-2025/app

1.3 Install Node.js 20.x and npm

curl -fsSL https://deb.nodesource.com/setup_20.x | sudo -E bash -
sudo apt-get install -y nodejs

This installs a modern Node.js and npm suitable for production use. 
1.4 Install Dependencies

sudo npm install

--------------------------------
2. Running the App
--------------------------------

2.1 Run Directly (Dev/Test)

Set DB_HOST, then start the app:

export DB_HOST="mongodb://DB-IP-ADDRESS:27017/posts"
npm start app.js

The app will be available at:

http://SERVER-IP:3000

2.2 Run with PM2 (Recommended for Production)

Install PM2 globally:

sudo npm install -g pm2

Kill any existing PM2 processes (optional clean-up):

pm2 kill

Start the app with PM2:

pm2 start app.js --name sparta-lms

Configure PM2 to start on reboot:

pm2 save
pm2 startup

PM2 keeps your app running and restarts it automatically on failure. 
--------------------------------
3. Reverse Proxy with Caddy
--------------------------------

3.1 Install Caddy

sudo apt install -y debian-keyring debian-archive-keyring apt-transport-https curl
curl -1sLf 'https://dl.cloudsmith.io/public/caddy/stable/gpg.key' \
  | sudo gpg --dearmor -o /usr/share/keyrings/caddy-stable-archive-keyring.gpg
curl -1sLf 'https://dl.cloudsmith.io/public/caddy/stable/debian.deb.txt' \
  | sudo tee /etc/apt/sources.list.d/caddy-stable.list

sudo apt update
sudo apt install -y caddy

3.2 HTTP Reverse Proxy (Port 80 → 3000)

sudo vim /etc/caddy/Caddyfile

Add:

:80 {
    reverse_proxy localhost:3000
}

Restart Caddy:

sudo systemctl restart caddy

3.3 HTTPS with Domain

Update the Caddyfile to use your domain:

sudo vim /etc/caddy/Caddyfile

Example:

mydomain.com {
    reverse_proxy localhost:3000
}

Restart:

sudo systemctl restart caddy

Caddy will automatically obtain TLS certificates and redirect HTTP to HTTPS for your domain. 
--------------------------------
4. MongoDB EC2 Setup
--------------------------------

On a separate Ubuntu EC2 instance:

4.1 Install MongoDB 7.x using script to automate it
#!/bib/bash
sudo apt update && sudo apt upgrade -y
sudo apt install -y gnupg curl

curl -fsSL https://www.mongodb.org/static/pgp/server-7.0.asc | \
   sudo gpg -o /usr/share/keyrings/mongodb-server-7.0.gpg \
   --dearmor --yes

echo "deb [ arch=amd64,arm64 signed-by=/usr/share/keyrings/mongodb-server-7.0.gpg ] https://repo.mongodb.org/apt/ubuntu jammy/mongodb-org/7.0 multiverse" | sudo tee /etc/apt/sources.list.d/mongodb-org-7.0.list

sudo apt update -y
sudo apt install -y mongodb-org=7.0.6 mongodb-org-database=7.0.6 mongodb-org-server=7.0.6 mongodb-mongosh=2.1.5 mongodb-org-mongos=7.0.6 mongodb-org-tools=7.0.6

MongoDB’s main configuration file is usually /etc/mongod.conf on Ubuntu. 
4.2 Allow Remote Connections (Bind IP)

sudo apt install -y sed
sudo sed -i 's/bindIp: 127.0.0.1/bindIp: 0.0.0.0/' /etc/mongod.conf

For better security, you can use the private IP of the app server instead of 0.0.0.0.
Restart and enable:

sudo systemctl restart mongod
sudo systemctl enable mongod

If it fails:

sudo chown -R mongodb:mongodb /var/lib/mongodb
sudo chown mongodb:mongodb /tmp/mongodb-27017.sock
sudo systemctl restart mongod

--------------------------------
5. Seeding the Database
--------------------------------

Back on the app server (with DB_HOST set):

cd nodejs2-sparta-test-app-2025/app
export DB_HOST="mongodb://DB-IP-ADDRESS:27017/posts"
node seeds/seed.js   # or node seed/seed.js depending on repo structure

This populates MongoDB with initial data used by the Sparta app. 
6. Managing the App
--------------------------------

6.1 Restart/Stop Using PM2

pm2 restart sparta-lms
pm2 stop sparta-lms
pm2 delete sparta-lms

6.2 Manual Stop (Without PM2)

If you ran the app directly on port 3000:

sudo lsof -i :3000
sudo kill -9 <PID>

Replace <PID> with the process ID returned.
