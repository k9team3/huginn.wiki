**Step 1** - Clone the repository

Since you are on GitHub, you have probably done this step a thousand times before.

Verify you have git installed on your machine, go to a directory where you would like to work, and clone the repository.

git clone git://github.com/cantino/huginn.git

**Step 2 **- Install ruby and gem

Now we are ready to install rbenv. The easiest way to do that is to run these commands, as the user that will be using Ruby:

    cd
    git clone git://github.com/sstephenson/rbenv.git .rbenv
    echo 'export PATH="$HOME/.rbenv/bin:$PATH"' >> ~/.bash_profile
    echo 'eval "$(rbenv init -)"' >> ~/.bash_profile

    git clone git://github.com/sstephenson/ruby-build.git ~/.rbenv/plugins/ruby-build
    echo 'export PATH="$HOME/.rbenv/plugins/ruby-build/bin:$PATH"' >> ~/.bash_profile
    source ~/.bash_profile

Install Ruby

Before using rbenv, determine which version of Ruby that you want to install. We will install the latest version, at the time of this writing, Ruby 2.2.3. You can look up the latest version of Ruby by going to the Ruby Downloads page.

As the user that will be using Ruby, install it with these commands:

    rbenv install -v 2.2.3
    rbenv global 2.2.3
It is likely that you will not want Rubygems to generate local documentation for each gem that you install, as this process can be lengthy. To disable this, run this command:

    echo "gem: --no-document" > ~/.gemrc

You will also want to install the bundler gem, to manage your application dependencies:

    **gem install bundler**

    **rbenv rehash**


**Step 3** - Install rake and bundler

**gem install rake bundler**

Step 4 - Install local dependencies (DO NOT RUN AS ROOT)

As mentioned, bundler helps to manage dependencies. Verify you are in the cloned huginn directory. Run bundle to install Huginn's dependencies.

**bundle**
**rbenv rehash**

**Step 5 **- Install and start mysql-server

Install mysql-server and start it up (apt-get will automatically start the process).

**apt-get install mysql-server**

*note you must set a password on mysql example "Huginn" remember this you gone need it later by editing the .env file

**Step 6**
**cp .env.example .env**
**rake secret**

**sudo nano .env** # Define value of APP_SECRET_TOKEN returned by previous command.
 
**rake db:create**

Then we add a bit of security for MySQL.

**mysql -u root -p**

CREATE USER 'huginn'@'localhost' IDENTIFIED BY 'Huginn';
GRANT ALL PRIVILEGES ON huginn_test.* TO 'huginn'@'localhost';
GRANT ALL PRIVILEGES ON huginn_development.* TO 'huginn'@'localhost';
**sudo nano .env** #To define DATABASE_USERNAME and DATABASE_PASSWORD
**chmod g-wr .env** # Secure configuration files
**chmod g-wr config** # Secure configuration files
 

**Step 7**
Run **bundle exec** **rake db:create**, **bundle exec** **rake db:migrate**, and then **bundle exec rake db:seed** to create a development MySQL database with some example Agents.

