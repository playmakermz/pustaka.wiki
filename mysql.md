## Install mysql
```
sudo pacman -S mysql
mariadb-install-db --user=mysql --basedir=/usr --datadir=/var/lib/mysql
```
## Aktifkan mysql
`sudo sysmtemctl start mariadb`

pranala menarik:
- https://stackoverflow.com/questions/69935085/mysql-mariadb-cant-open-and-lock-privilege-tables-table-mysql-servers-doesn
