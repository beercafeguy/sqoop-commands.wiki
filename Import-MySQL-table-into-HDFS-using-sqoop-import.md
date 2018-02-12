Sqoop import is a tool which is used to import RDBMS data into hadoop (HDFS/Hive/HBase etc). As part of this blog, I will explain the command to import the MySQL table into HDFS. Its one of the simplest operations which you can do sqoop. Sqoop has many tools to deal with the RDBMS data. One of them is `import`.

#### Important options of sqoop import
* `--connection` : JDBC URL to database <br>
  For MySQL, URL can be formed as follows. <br>
  `jdbc:mysql://<hostname>:<port no>/db_name` <br>
  Ex. <br>
  `jdbc:mysql://myhostname:3306/retail_db` <br>

* `--username` : JDBC Username for authentication
* `--password` : Password for authentication
* `--driver`: JDBC Driver class name <br>
  For MySQL : Driver class name is `com.mysql.jdbc.Driver`
* `--table` : name of the table to import. If DB Name is not maintained in URL, in `--table` option, table name should be mentioned as <db_name>.<table_name> 
* `--target-dir` : HDFS directory to write the data.
* `--warehouse-dir` : If we don't want to mention exact HDFS location for data, we can use `--warehouse-dir` which will create a child dir user it withe the name of the table and load the data in that dir.
* File format : Sqoop supports data import in multiple formats. Ex. <br>
      `--as-parquetfile` <br>
      `--as-avrofile` <br>
      `--as-textfile` (default format)
* `--num-mappers` or `-m` : This is one of the most important option in Sqoop. By default, sqoop uses 4 mappers to import the data. But if table does not have a primary key and we want to use more then one mappers to important the data, we need to provide one column in `--split-by` clause so that sqoop can split data into multiple mappers and do the data pull in parallel. If there is no primary key in table and we are not providing `--split-by` column, we need to set `--num-mappers` 
as 1 else job will fail.
* `--split-by` : As mentioned above, this column is used to split the data into multiple mappers. By default sqoop uses primary key column in table o split the data.

* `--delete-target-dir` : If `--target-dir` is already present and we run the sqoop command, sqoop command will fail which is a feature given for our safety purpose so that we don't delete the data accidentally. If we want to override this feature and delete the HDFS dir before loading it again, we can use this option. <br>

For other options, we can use `sqoop import --help` <br>

Now lets write our first sqoop command to import data from a table `customers` in `retail_db` in MySQL.
I am using `retail_db` data provided by cloudera for my testing purpose.  <br>

#### Command 

``` 
sqoop import \
	connect "jdbc:mysql://ms.beercafeguy.com:3306/retail_db" \
	username "sqoopuser" \
	password "sqoop" \
	driver "com.mysql.jdbc.Driver" \
	table customers \
	num-mappers 2 \
	target-dir "/user/beercafeguy/data/retail_db/customers_text" 
```
If I want to load the table again, above command will fail with and error `Output directory hdfs://user/beercafeguy/data/retail_db/customers_text already exists`. This is the default behavior of mapreduce. To resolve this either delete the HDFS directory manually beofre the job run or use `--delete-target-dir` which will delete the directory before running import job.

```
sqoop import \
	--connect "jdbc:mysql://ms.beercafeguy.com:3306/retail_db" \
	--username sqoopuser \
	--driver "com.mysql.jdbc.Driver" \
	--table "customers" \
	--target-dir "/user/beercafeguy/data/retail_db/customers_text" \
	--delete-target-dir \
	-P
```
 
		  
 