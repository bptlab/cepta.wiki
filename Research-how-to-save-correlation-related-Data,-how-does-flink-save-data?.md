# Research how flink saves data

- internal State
	- everything is saved as a key/ value pair
	- used for keeping track of user defined variables, aggregates, flink's windows etc.
	- if checkpointing is on, state is persisted
	- can run on different backends:
	
	1. _MemoryStateBackend_

		everything is in the java heap,
		is thus by default 5MB, but can grow as big as the memory of the flink JobManager

	2. _FsStateBackend_

		everything is situated in the FileSystem, flink keeps metadata ready to read from there
		possible memory is much larger

	3. _RocksDBStateBackend_

		can keep alot of space (total available memory), is perhaps slightly slower due to having to communicate between flink and the database (object de-/serialization)

Sources: 
https://ci.apache.org/projects/flink/flink-docs-stable/ops/state/state_backends.html
https://ci.apache.org/projects/flink/flink-docs-release-1.9/dev/stream/state/index.html

# Is this method useful for us?

The state's purpose is mainly to store internal flink variables. I haven't found any approaches for storing complete databases inside of it. It could be possible if we do alot of precomputation on our data but that might be too much effort (so that we dont need to do complex SQL).

For now, a good approach seems to be connecting from flink to a relational database that holds our data.

# Alternatives
DatasetAPI, apparently only works for streams of data, and is mainly used to do transformations on data. 
Since our usecase would be having many queries on that data, this doesn't seem to be a good idea.

Flink offers asynchronous I/O which we could use with a relational database: https://ci.apache.org/projects/flink/flink-docs-stable/dev/stream/operators/asyncio.html
A parralel function could be used to make asynchronous queries to e. g.enrich our data. Due to it being asynchronous we wouldn't have to wait for the queries to finish, allowing us to have a much higher thoughput.

A suitable database (client) would thus need to support asynchronous queries.

## which databases could we use?

### RocksDB

- is already used in flink's state backend.
- is highly efficient at saving key/ value pairs, doesn't support relational data apparently
- has java support
- no SQL 


### Postgres

- OpenSource
- lots of java support like JDBC
- also has asynchronous clients like jasync (https://github.com/jasync-sql/jasync-sql)
- vertx (https://vertx.io/docs/vertx-mysql-postgresql-client/java/) is a client that uses jasync, but needs a higher scala version than flink which could lead to problem
- apparently its possible to write from flink to postgre: https://tech.signavio.com/2017/postgres-flink-sink 

## We decided to use Postgres to correlate Data within Flink
 
__Because we already have some experience with it and it is supposed to be very reliable__

A small example how it could be implemented can be found here:

https://github.com/bptlab/cepta/blob/21-db-for-flink/src/main/java/org/bptlab/dbForFlink/flinkWithJasync.java

In the example the actors OF TABLE X will be correlated WITH TABLE Y to get the information about how many times they appeared in TABLE Y.

### How to use the example

The following dependency must be in your pom.xml for this type of connector:

```
<dependency>
	<groupId>com.github.jasync-sql</groupId>
	<artifactId>jasync-postgresql</artifactId>
	<version>1.0.11</version>
</dependency>
```

Also be sure you have an example database you can work with:

I've put a small dataset into the git repository. IN WHICH FORM AND WHERE?

#### For importing TABEL? AND DATA?:
1. Open psql-shell
2. use `\i <path_to_file>/imdb_database_dump.sql`
#### For check if import was correct
1. Open psql-shell
2. use `\c dbs1_imdb` to change to the dbs1_imdb database you created with the command above

- use `\d` to show the table
- use `\conninfo` to show where your database can be queried

#### Necessary changes to INSERT JAVA CLASS NAME OR FILE

1. Change the `TextInputPath` Path in the main method
2. Change the `actorNamesStream` to you own paths
3. Adjust the connection configuration in the `MapActorsToAppearances` according to the `\conninfo` and `user&password` of your postgres role(user).

Starting the Programm HOW EXACTLY WHICH FILE OR COMMAND should then correlate the actors to how many times they appeared in the database.

__Since the Program worked fairly well, I suggest sticking to postgre for now for our database.__


