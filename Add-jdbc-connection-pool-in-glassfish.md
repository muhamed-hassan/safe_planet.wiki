### using `asadmin` commandline tool:

```
asadmin create-jdbc-connection-pool --datasourceclassname com.mysql.jdbc.jdbc2.optional.MysqlDataSource --restype javax.sql.DataSource --property user=example_DB_username:password=example_DB_password:url="jdbc:mysql://localhost:3306/example_DB_name" mysql_db_pool

asadmin create-jdbc-connection-pool --connectionpoolid mysql_db_pool jdbc/JNDI_dataSource_name
```

***

For more information about this argument `create-jdbc-connection-pool`, run `asadmin create-jdbc-connection-pool --help`