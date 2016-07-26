Welcome to the huginn wiki!
-------------------------
Install for Ubuntu 14.04
-------------------
sudo apt-get update

install my sql download on http://dev.mysql.com/downloads/ 
---------------------------------------------------------
sudo apt-get install git-core curl zlib1g-dev build-essential libssl-dev libreadline-dev libyaml-dev libsqlite3-dev sqlite3 libxml2-dev libxslt1-dev libcurl4-openssl-dev python-software-properties libffi-dev
-------------------------------------------------

-------------------------------------------------
cd
git clone git://github.com/sstephenson/rbenv.git .rbenv
echo 'export PATH="$HOME/.rbenv/bin:$PATH"' >> ~/.bash_profile
echo 'eval "$(rbenv init -)"' >> ~/.bash_profile
-----------------------------------------------
git clone git://github.com/sstephenson/ruby-build.git ~/.rbenv/plugins/ruby-build
echo 'export PATH="$HOME/.rbenv/plugins/ruby-build/bin:$PATH"' >> ~/.bash_profile
source ~/.bash_profile
-----------------------------------------------
sudo apt-get install git-core curl zlib1g-dev build-essential libssl-dev libreadline-dev libyaml-dev libsqlite3-dev sqlite3 libxml2-dev libxslt1-dev libcurl4-openssl-dev python-software-properties libffi-dev

cd
git clone git://github.com/sstephenson/rbenv.git .rbenv
echo 'export PATH="$HOME/.rbenv/bin:$PATH"' >> ~/.bash_profile
echo 'eval "$(rbenv init -)"' >> ~/.bash_profile

git clone git://github.com/sstephenson/ruby-build.git ~/.rbenv/plugins/ruby-build
echo 'export PATH="$HOME/.rbenv/plugins/ruby-build/bin:$PATH"' >> ~/.bash_profile
source ~/.bash_profile
-----------------------------------------------
rbenv install -v 2.2.3
rbenv global 2.2.3
-----------------------------------------------
-----------------
Then, after restarting the shell

rbenv install 2.2.4 # it takes a while so just get a short break
rbenv global 2.2.4
rbenv rehash

---------------------------------------------------
sudo adduser huginn
su huginn
--------------
-------------- The actual install of huginn----------------------------------------------------------------------
git clone git@github.com:cantino/huginn.git

cd huginn
 
sudo aptitude install libmysqlclient-dev # Required for gem mysql2
 
gem install 
rake bundle # Reply No if rake is conflicting with an existing version.
rbenv rehash
 
bundle install
rbenv rehash
 
cp .env.example .env
rake secret #you get the APP_secret_token
 
nano .env # Define value of APP_SECRET_TOKEN returned by previous command.
 
rake db:create
Then we add a  security for MySQL.

mysql -u root -p

CREATE USER 'huginn'@'localhost' IDENTIFIED BY 'password';
GRANT ALL PRIVILEGES ON huginn_test.* TO 'huginn'@'localhost';
GRANT ALL PRIVILEGES ON huginn_development.* TO 'huginn'@'localhost';
nano .env #To define DATABASE_USERNAME and DATABASE_PASSWORD
chmod g-wr .env # Secure configuration files
chmod g-wr config # Secure configuration files
 
rake db:migrate
rake db:seed
 
foreman start
And Huginn is running ! We browse on port 3000 of the computer, and log on with default account admin/password to change the password.#default username is root default password is password

And last thing to do is creating a small upstart configuration to install Huginn as a service.

sudo nano /etc/init/huginn.conf

start on (filesystem and networking) or runlevel [2345]
stop on runlevel [016]
 
env uid=huginn
env gid=huginn
env umask=022
 
exec start-stop-daemon -S -c $uid:$gid -k $umask -d /home/huginn/huginn -x start.sh -- -d


