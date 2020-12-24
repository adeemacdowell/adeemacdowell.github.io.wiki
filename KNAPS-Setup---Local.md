Ref: https://confluence.knaps.io/display/DEV/Linux+Server+Setup

## Setup PYENV

Install python 3.7.5 using pyenv

https://github.com/adeemacdowell/adeemacdowell.github.io/wiki/Virtual-Enviroments-PYENV

##Create VENV

Use Pycharm (might need to restart first)

## Install dependencies in VENV

sudo apt install -y git build-essential libmysqlclient-dev libssl-dev libffi-dev python3-dev python-dev libcurl4-openssl-dev libtiff5-dev libjpeg8-dev zlib1g-dev libfreetype6-dev liblcms2-dev libwebp-dev tcl8.6-dev tk8.6-dev python-tk xvfb libxrender1 libfontconfig1 language-pack-en-base

pip install -r requirements_dev.txt

pip install mysqlclient

## Database

### Install

sudo apt-get update

sudo apt-get install mysql-server

### Set The Password

sudo mysql_secure_installation

Go through all the steps there to set the new pw

sudo mysql

ALTER USER 'root'@'localhost' IDENTIFIED WITH mysql_native_password BY 'new-pw';

exit

mysql -u root -p

It should enter with new password

Open /etc/mysql/my.cnf

Add:

[mysqld]

max_allowed_packet=256M

default-time-zone='+00:00'

collation-server=utf8_general_ci

character-set-server=utf8

default-storage-engine=INNODB

sql_mode=NO_ENGINE_SUBSTITUTION,STRICT_TRANS_TABLES

Then run this in bash:

mysql_tzinfo_to_sql /usr/share/zoneinfo | mysql -u root -p'N0F0r3!gnK3y$' mysql

### Load The KNAPS DB

Get db from AWS

TAR to SQL

tar -xvzf xxx.tar.gz

mysql -uroot -p'pwhere'

create database knaps;

exit

mysql -uroot -p'pwhere' knaps < ../xxx.sql

## Pycharm Run Config

Host: localhost, port 8000

Add Options: --settings config.settings.local

Run Browser: http://127.0.0.1:8000

Python interperator: 3.7.5

Working dir: set it to project root

## Set Mysql in Pycharm

Usual setup

## Celery (ubuntu)

sudo apt install rabbitmq-server

To start a celery worker you can run:

celery worker -A knaps -l info




