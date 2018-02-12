`--options-file` is an important option in sqoop tool set. I use it in a lot of my projects in productions. We have a lot of repetitive arguments in our sqoop import and export commands like `--connection` , `--username`, `--driver` etc. Other then that giving password in command is not a good idea at all. So for productinizing sqoop applications, we put these repetitive parameters in a plain text file and pass the path to that file in our sqoop command. <br>

**Note:** `--options-file` should always be used before any other argument in you sqoop command. <br>

```
sqoop --options-file jdbc_details.txt \
	--table products \
	--target-dir "/user/hchandra/data/retail_db/products_text"
```
JDBC File `jdbc_details.txt` is committed in the root of this repo. <br>

`--options-file` can be used with any sqoop tool if required. Usually is a good practice to keep the repetitive arguments in a static file on driver node and use it in commands wherever required. 