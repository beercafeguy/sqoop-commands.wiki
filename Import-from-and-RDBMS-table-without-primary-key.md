In my last [article](https://github.com/beercafeguy/sqoop-commands/wiki/Import-MySQL-table-into-HDFS-using-sqoop-import) in same repo, I discussed about importing a MySQL table `customers` into HDFS. As I discussed there, `customers` tables has a primary key column `customer_id` so in case of more then one mapper, sqoop splits you data into multiple mappers with the help of primary_key column. If you don't have primary key column in you table, you need to supply another column in `--split-by` argument if you want to use more then one mapper. Reasoning behind this is simple. Sqoop need to divide data into multiple mappers, If we don't have PK in source table, sqoop doesn't know how to do this. So in simple words, PK column is the default `--split-by` column in sqoop. <br>

Here I will create a table `customers_nopk` with the same structure as `customers` but without PK and put all my customers data into this new table.

```
CREATE TABLE `customers_nopk` (
  `customer_id` int(11),
  `customer_fname` varchar(45) NOT NULL,
  `customer_lname` varchar(45) NOT NULL,
  `customer_email` varchar(45) NOT NULL,
  `customer_password` varchar(45) NOT NULL,
  `customer_street` varchar(255) NOT NULL,
  `customer_city` varchar(45) NOT NULL,
  `customer_state` varchar(45) NOT NULL,
  `customer_zipcode` varchar(45) NOT NULL
)

insert into customers_nopk select * from customers

```
Now I will try to import this new tables using sqoop import with default 4 mappers and without `--split-by`

```
sqoop import \
	--connect "jdbc:mysql://ms.beercafeguy.com:3306/retail_db" \
	--username sqoopuser \
	--driver "com.mysql.jdbc.Driver" \
	--table "customers_nopk" \
	--target-dir "/user/beercafeguy/data/retail_db/customers_nopk_text" \
	-P
```
When I ran above command, I got following error. <br>
`ERROR tool.ImportTool: Error during import: No primary key could be found for table customers_nopk. Please specify one with --split-by or perform a sequential import with '-m 1'.` <br>

Above EROOR is one of those uncommon errors in Sqoop which fails the job and at the same time tells you the solution. It gives you either of two options, either use `--split-by` or use single mapper using `-m 1`. Later is not always an option, specially when the data volume is large. So I will choose the later path. <br>

```
sqoop import \
	--connect "jdbc:mysql://ms.beercafeguy.com:3306/retail_db" \
	--username sqoopuser \
	--driver "com.mysql.jdbc.Driver" \
	--table "customers_nopk" \
	--target-dir "/user/beercafeguy/data/retail_db/customers_nopk_text" \
	--split-by customer_id \
	-P
```
This will resolve my issue.