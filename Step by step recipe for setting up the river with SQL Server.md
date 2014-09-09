Suggested reading: [SQL Server and Elastic Search Sitting In A Tree...](http://nitschinger.at/Elastic-Search-and-SQL-Server-are-sitting-in-a-tree)

1) Download ElasticSearch 1.0.0.RC1

2) Download SQL Server JDBC driver from [here](http://msdn.microsoft.com/en-us/sqlserver/aa937724.aspx) Put the SQLJDBC4.jar file in the lib folder of elasticsearch. 

3) Download the version of elasticsearch-river-jdbc 1.0.0.RC1.2 using the plugin downloader.  i.e. navigate to the elasticsearch folder on your computer and run...
```
./bin/plugin -install river-jdbc -url http://bit.ly/1dKqNJy
```
4) (optional) [Download Sense the chrome plugin.](https://chrome.google.com/webstore/detail/sense-beta/lhjgkmllcaadmopgmanpapmpjgmfcfig)  This will make it easy to search, add/remove rivers etc

5)set up the database you want to be indexed.  [this includes allowing TCP/IP connections](http://stackoverflow.com/questions/2388042/connect-to-sql-server-2008-with-tcp-ip)

6) fire up elastic search using the bat file
```
./elasticsearch.bat
```

6)in sense set up the river like this
```
put _river/scorecards_river/_meta
{
    "type":"jdbc",
    "jdbc": {
        "url":"jdbc:sqlserver://localhost:1433;databaseName=ICFV",
        "user":"elasticsearch",
        "password":"elasticsearch",
        "sql":"select * from ScoreCards"
    }
}
```
You should see the river parsing the incoming data from the database in the CL