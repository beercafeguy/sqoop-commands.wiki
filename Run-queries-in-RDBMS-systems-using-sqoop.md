`eval` is an important utility in sqoop package. This is used for running SQL queries against any RDBMS database without logging in to RDBMS. For example, let me check the description of the `customers` table in `retail_db`. <br>

``` 
sqoop eval \
	--connect "jdbc:mysql://ms.beercafeguy.com:3306/retail_db" \	
	--username sqoopuser \
	--driver "com.mysql.jdbc.Driver" \
	--query "desc customers" \
	-P
```

Now let me check the number of records in table and later I will get the sample records from customers. <br>
```
sqoop eval \
	--connect "jdbc:mysql://ms.beercafeguy.com:3306/retail_db" \
	--username sqoopuser \
	--driver "com.mysql.jdbc.Driver" \
	--query "select count(*) from customers" \
	-P
```
Fetching sample data from **customers** table. <br>
```
sqoop eval \
	--connect "jdbc:mysql://ms.beercafeguy.com:3306/retail_db" \
	--username sqoopuser \
	--driver "com.mysql.jdbc.Driver" \
	--query "select * from customers limit 10" \
	-P
```

`eval` can also be used to run DDL commands in RDBMS systems. <br>
```
sqoop eval \
	--connect "jdbc:mysql://ms.beercafeguy.com:3306/retail_db" \
	--username sqoopuser \
	--driver "com.mysql.jdbc.Driver" \
	--query "create table customers_nonprofit(cust_id int(10) NOT NULL,name VARCHAR(50))" \
	-P
```


