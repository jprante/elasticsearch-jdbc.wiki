The river table is an SQL table with the following definition. 


	create table my_jdbc_river (
	    `_index` varchar(64),
	    `_type` varchar(64),
	    `_id` varchar(64),
	    `source_timestamp` timestamp not null default current_timestamp,
	    `source_operation` varchar(8),
	    ...
	    [my column definitions]
	    ...
	    primary key (`_index`, `_type`, `_id`, `source_timestamp`, `source_operation`)
	);

The definition for the acknowledge table is

	create table my_jdbc_river_ack (
	    `_index` varchar(64),
	    `_type` varchar(64),
	    `_id` varchar(64),
	    `target_timestamp` timestamp,
	    `target_operation` varchar(8) default 'n/a',
	    `target_failed` boolean,
	    `target_message` varchar(255),
	    primary key (`_index`, `_type`, `_id`)
	);

The syntax used here is MySQL, but other databases are supported as well.

The name of the table is equal to the river name. You need to create the table manually before creating a JDBC river with river table management, otherwise river table based updating will not work.

Note: the columns `_index`, `_type`, and `_id` have an underscore prefix so they are not confused with SQL keywords. Because of the underscore character, they need SQL column name escaping (mostly with double quotes, MySQL uses backward upper quotes).

With the help of the table, the database takes over the job of managing objects for Elasticsearch. The database side declares `_index`, `_type`, and `_id` in the corresponding columns, and determines the Elasticsearch operation type in `source_operation`. The relational data for the object being indexed will be fetched by the other columns in the row.

There are three operation types in Elasticsearch: 

- *create* the document is only indexed if it did not exist before
- *index* document is being indexed and overwrites old documents
- *delete* the object is being deleted).

When a bulk response arrives, the JDBC river will acknowledge this in the acknowledge table by changing `target_operation` from `n/a` to the operation type and `target_timestamp` to the current time. If a failure has occurred, the columns `target_failed` will turn into `true` (or '1') and `target_message` will contain the failure message from the Elasticsearch bulk response.

To set up a JDBC river with table management:

- create the table and the acknowledge table manually

- enable the `table` strategy

For example:

	curl -XPUT 'localhost:9200/_river/my_jdbc_river/_meta' -d '{
	        "type" : "jdbc",
	        "jdbc" : {
	            "driver" : "com.mysql.jdbc.Driver",
	            "url" : "jdbc:mysql://localhost:3306/test",
	            "user" : "",
	            "password" : "",
	            "poll" : "300s",
	            "strategy" : "table"
	        },
	        "index" : {
	            "index" : "jdbc",
	            "type" : "jdbc",
	            "bulk_size" : 100,
	            "max_bulk_requests" : 30,
	            "bulk_timeout" : "60s"
	        }
	    }'
	
At each run, the table is asked for the three operation modes in the sequence *create*, *index*, *delete*. In the Elasticsearch log file you will see entries how many rows are being fetched, and the bulk activity. Example:

	[2012-06-26 18:20:34,152][INFO ][river.jdbc               ] [Hideko Takata] [jdbc][my_jdbc_river] starting JDBC connector: URL [jdbc:mysql://localhost:3306/test], driver [com.mysql.jdbc.Driver], sql [null], river table [true], indexing to [jdbc]/[jdbc], poll [5m]
	[2012-06-26 18:20:34,535][INFO ][river.jdbc               ] [Hideko Takata] [jdbc][my_jdbc_river] create: got 0 rows
	[2012-06-26 18:20:34,566][INFO ][river.jdbc               ] [Hideko Takata] [jdbc][my_jdbc_river] embedded sql gave 1 rows
	[2012-06-26 18:20:34,568][INFO ][river.jdbc               ] [Hideko Takata] [jdbc][my_jdbc_river] index: got 1 rows
	[2012-06-26 18:20:34,568][INFO ][river.jdbc               ] [Hideko Takata] [jdbc][my_jdbc_river] submitting new bulk request (1 docs, 1 requests currently active)
	[2012-06-26 18:20:34,572][INFO ][river.jdbc               ] [Hideko Takata] [jdbc][my_jdbc_river] waiting for 1 active bulk requests
	[2012-06-26 18:20:34,582][INFO ][river.jdbc               ] [Hideko Takata] [jdbc][my_jdbc_river] bulk request success (9 millis, 1 docs, total of 1 docs)
	[2012-06-26 18:20:34,601][INFO ][river.jdbc               ] [Hideko Takata] [jdbc][my_jdbc_river] delete: got 0 rows
	[2012-06-26 18:20:34,602][INFO ][river.jdbc               ] [Hideko Takata] [jdbc][my_jdbc_river] next run, waiting 5m, URL [jdbc:mysql://localhost:3306/test] driver [com.mysql.jdbc.Driver] sql [null] river table [true]
	[2012-06-26 18:25:34,620][INFO ][river.jdbc               ] [Hideko Takata] [jdbc][my_jdbc_river] create: got 0 rows
	[2012-06-26 18:25:34,629][INFO ][river.jdbc               ] [Hideko Takata] [jdbc][my_jdbc_river] index: got 0 rows
	[2012-06-26 18:25:34,642][INFO ][river.jdbc               ] [Hideko Takata] [jdbc][my_jdbc_river] delete: got 0 rows
	[2012-06-26 18:25:34,643][INFO ][river.jdbc               ] [Hideko Takata] [jdbc][my_jdbc_river] next run, waiting 5m, URL [jdbc:mysql://localhost:3306/test] driver [com.mysql.jdbc.Driver] sql [null] river table [true]
	[2012-06-26 18:30:34,660][INFO ][river.jdbc               ] [Hideko Takata] [jdbc][my_jdbc_river] create: got 0 rows
	[2012-06-26 18:30:34,668][INFO ][river.jdbc               ] [Hideko Takata] [jdbc][my_jdbc_river] index: got 0 rows
	[2012-06-26 18:30:34,676][INFO ][river.jdbc               ] [Hideko Takata] [jdbc][my_jdbc_river] delete: got 0 rows
	[2012-06-26 18:30:34,676][INFO ][river.jdbc               ] [Hideko Takata] [jdbc][my_jdbc_river] next run, waiting 5m, URL [jdbc:mysql://localhost:3306/test] driver [com.mysql.jdbc.Driver] sql [null] river table [true]

It is recommended to use an index on the table for the columns `_index`, `_type`, `_id`, `source_timestamp`, and `source_operation`. It is up to the database to clean up the table from time to time by deleting obsolete entries.

Note: acknowledging the bulk response in the acknowledge adds an overhead to the overall Elasticsearch bulk indexing, it slows down the indexing performance.