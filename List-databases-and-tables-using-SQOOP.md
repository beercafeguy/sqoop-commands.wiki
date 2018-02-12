Sqoop can be used to check the list of databases and tables in any RDBMS system which supports JDBC. <br>

``` sqoop list-databases \
	--connect "jdbc:mysql://ms.beercafeguy.com:3306" \
	--username sqoopuser \
	--password sqoop \
	--driver "com.mysql.jdbc.Driver" \
```
List Tables:
``` sqoop list-tables \
    --connect "jdbc:mysql://ms.beercafeguy.com:3306/retail_db" \
    --username sqoopuser \
    --driver "com.mysql.jdbc.Driver" \
    -P
```
Note that in second command, I am not passing password in command and I am using db name in URL.

