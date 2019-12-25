Welcome to the ml wiki!

**Installing jupyter notebook extension <br>**

pip install jupyter_contrib_nbextensions --user

**Creating virual enviroment with specific python run below commands**

sudo apt-get install python3-pip <br>
sudo pip3 install virtualenv <br>
virtualenv -p /usr/bin/python3.7 venv<br>


** installation of mysql and configurations** 
install mysql and use mysql as root without password.

CREATE USER 'user1'@'localhost' IDENTIFIED BY 'password';

GRANT ALL PRIVILEGES ON *.* TO 'user1'@'localhost';

FLUSH PRIVILEGES;

pip install mysqlclient

sudo apt-get install python3.7-dev libmysqlclient-dev

mysql -u user1 -p --local-infile=1

LOAD DATA LOCAL INFILE '/home/suraj/xseed/restaurantsa9126b3.csv' 
INTO TABLE api_design_restaurant 
FIELDS TERMINATED BY ',' 
ENCLOSED BY '"'
LINES TERMINATED BY '\n'
IGNORE 1 ROWS;
