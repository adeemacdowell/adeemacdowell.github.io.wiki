# Setup PYENV

https://github.com/adeemacdowell/adeemacdowell.github.io/wiki/Virtual-Enviroments-PYENV

pyenv virtualenv 3.7.5 knaps

cd knaps

pyenv local knaps

# Install dependencies in VENV

sudo apt install -y git build-essential libmysqlclient-dev libssl-dev libffi-dev python3-dev python-dev libcurl4-openssl-dev libtiff5-dev libjpeg8-dev zlib1g-dev libfreetype6-dev liblcms2-dev libwebp-dev tcl8.6-dev tk8.6-dev python-tk xvfb libxrender1 libfontconfig1 language-pack-en-base

pip install -r requirements_dev.txt

# Database

## Install

sudo apt-get update

sudo apt-get install mysql-server

## Set The Password

sudo mysql_secure_installation

Go through all the steps there to set the new pw

sudo mysql

ALTER USER 'root'@'localhost' IDENTIFIED WITH mysql_native_password BY 'new-pw';

exit

mysql -u root -p

It should enter with new password

## Load The KNAPS DB

Get db from AWS

TAR to SQL

tar -xvzf xxx.tar.gz

mysql -uroot -p'N0F0r3!gnK3y$'

create database knaps;

exit

mysql -uroot -p'N0F0r3!gnK3y$' knaps < ../xxx.sql





