# MySQL / MariaDB — consultas básicas

Conexión y consultas a bases de datos locales con mysql/mariadb.

## 8. Bases de datos locales

```
mysql -u <usuario> -p -h localhost <basededatos>
mariadb -u <usuario> -p
```

Dentro del cliente SQL:

```
show databases;
use <basededatos>;
show tables;
select * from <tabla>;
```
