Loading CSV
-----------

For loading data from comma-separated-value files (CSV), a modified CSV JDBC driver has been prepared.

Is is available from 

	<repository>
            <id>github-release-repo</id>
            <url>https://github.com/xbib/maven-repo/raw/master/releases</url>
        </repository>

	<dependency>
	    <groupId>org.xbib</groupId>
	    <artifactId>jdbc-csv</artifactId>
	    <version>2.0.0</version>
	</dependency>

An example river:

	curl -XPUT 'localhost:9200/_river/my_jdbc_river/_meta' -d '{
	    "type" : "jdbc",
	    "jdbc" : {
	        "driver" : "org.xbib.jdbc.csv.CsvDriver",
	        "url" : "jdbc:csv:plugins/river-jdbc/datadir?separator=;",
	        "user" : "",
	        "password" : "",
	        "sql" : "select * from Gesamtfinanzplan"
	    }
	}'

This example reads the CSV file ``Gesamtfinanzplan.csv`` in the directory ``plugins/river-jdbc/datadir`` and indexes it into Elasticsearch (into the default index ``jdbc`` and type ``jdbc``. 

Note, in the JDBC URL, you can specify the path where the CSV files are located. With 'separator' you can select the separator char between columns.

Currently, only ``string`` column types are recognized. Other features will be supported in future versions.