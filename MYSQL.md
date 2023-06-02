## Commands

mysqldump -uroot -p'N0F0r3!gnK3y$' knaps > knapslocalwithnewmigrations.sql

mysqldump -uroot -p'N0F0r3!gnK3y$' authweb > ../authweb.sql

mysqldump -uroot -p'N0F0r3!gnK3y$' knaps > ../sandbox.sql

mysql -uroot -p'N0F0r3!gnK3y$' authweb < ../2019.12.08-08.38.41.sql

mysql -uroot -p'N0F0r3!gnK3y$' knaps < ../20200401_backup.sql

mysql -uroot -p'N0F0r3!gnK3y$' authweb < ../2019.12.07-13.57.21.sql

## TAR to SQL

tar xf 20200401_backup.tar.gz

## SQL to TAR

tar -czvf 20191202_backup(1).tar.gz knaps.sql

438Authweb3HHBB$%#