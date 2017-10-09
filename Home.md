# getar_shooting
Set up Blacklight and Solr 
1.	To get started with Blacklight, first [install Ruby](https://gorails.com/setup/#ruby) and [install Rails](https://gorails.com/setup/#rails), if you don't have it installed already. You'll need Ruby 2.2 or higher, and Rails 5.0 or higher. Install the latest java platform on ubuntu. This manual uses Mysql as the database. Remember to write down the Mysql user name (usually "root") and password.

To run Mysql after booting, run 
```
sudo service mysql start
```
Enter your ubuntu user password (not the Mysql password). You should see
```
Starting MySQL database server mysqld                                                                         [ OK ]
```
2. Download Solr from Solr official website. A tutorial can be found at [How to install solr on Ubuntu](https://www.digitalocean.com/community/tutorials/how-to-install-solr-on-ubuntu-14-04). I use "wget" to download the tgz file from the official website. [Apache Solr](https://lucene.apache.org/solr/). Then unpack the file by 
```
wget http://apache.claz.org/lucene/solr/7.0.1/solr-7.0.1.tgz
```
After downloading:
```
tar -xvzf /path/to/yourfile.tgz
```
The folder will be the Solr project. The version I use is solr-7.0.1.

3. Try to run the Solr. If you have everything installed successfully, you can run the following code:
```
cd solr-7.0.1/
bin/solr start
```
You should see
```
Waiting up to 180 seconds to see Solr running on port 8983 [/]
```
Open a webbrowser, type in http://localhost:8983/. You should see the Solr homepage:
![solr homepage](https://cdn.nopio.com/blog/wp-content/uploads/2016/07/solr-1200x427.jpg?iv=221)
4.  Create a new Rails application
```
rails new getar_shooting --skip-test-unit --database=mysql
```
You can change the name “getar_shooting” to other names. 
Then 
```
cd getar_shooting
```
5. Add the Mysql authentication to getar_shooting/config/database.yml

# MySQL. Versions 5.1.10 and up are supported.
#
# Install the MySQL driver
#   gem install mysql2
#
# Ensure the MySQL gem is defined in your Gemfile
#   gem 'mysql2'
#
# And be sure to use new-style password hashing:
#   http://dev.mysql.com/doc/refman/5.7/en/old-client.html
#
default: &default
  adapter: mysql2
  encoding: utf8
  pool: <%= ENV.fetch("RAILS_MAX_THREADS") { 5 } %>
  username: root
  password: YOUR_PASSWORD_HERE
  socket: /var/run/mysqld/mysqld.sock

development:
  <<: *default
  database: getar_shooting_development
  username: root
  password: YOUR_PASSWORD_HERE
```
# Warning: The database defined as "test" will be erased and
# re-generated from your development database when you run "rake".
# Do not set this db to the same as development or production.
test:
  <<: *default
  database: getar_shooting_test
  username: root
  password: YOUR_PASSWORD_HERE

# As with config/secrets.yml, you never want to store sensitive information,
# like your database password, in your source code. If your source code is
# ever seen by anyone, they now have access to your database.
#
# Instead, provide the password as a unix environment variable when you boot
# the app. Read http://guides.rubyonrails.org/configuring.html#configuring-a-database
# for a full rundown on how to provide these environment variables in a
# production deployment.
#
# On Heroku and other platform providers, you may have a full connection URL
# available as an environment variable. For example:
#
#   DATABASE_URL="mysql2://myuser:mypass@localhost/somedatabase"
#
# You can use this database configuration with:
#
#   production:
#     url: <%= ENV['DATABASE_URL'] %>
#
production:
  <<: *default
  database: getar_shooting_production
  username: getar_shooting
  password: <%= ENV['GETAR_SHOOTING_DATABASE_PASSWORD'] %>
```

