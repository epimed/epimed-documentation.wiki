  * **host**: epimed-db.imag.fr
  * **gate**: 5432
  * **database**: epimed_prod
  * **schema**: epimed_prod
  * **login**: your personal login
  * **password**: your personal password

Your password can be changed at all times with the following command:
```sql
ALTER USER "your_login" WITH PASSWORD 'your_new_password';
```


### Connection with PgAdmin

To easily display data in the database, it can be useful to install ''pgAdmin'' tool ([[http://www.pgadmin.org/]]). 

After installation, you need to create a new connection with your own login and password:
<img src="https://raw.githubusercontent.com/epimed/epimed-documentation/master/wiki/images/pg_admin_1.jpg" width="300">

When connected, browse through the following items: 
Servers -> Epimed database -> Databases -> epimed_prod -> Schemas -> epimed_prod -> Tables
<a href="https://raw.githubusercontent.com/epimed/epimed-documentation/master/wiki/images/pg_admin_2.jpg"><img src="https://raw.githubusercontent.com/epimed/epimed-documentation/master/wiki/images/pg_admin_2.jpg" width="500"></a>

### Connection with R
* [Database query with R script](https://github.com/epimed/epimed-documentation/wiki/Database-query-with-R-script)