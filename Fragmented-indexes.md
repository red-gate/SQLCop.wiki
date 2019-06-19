Your index will get fragmented over time if you do a lot of updates or insert and deletes.

There are two ways to fix fragmentation, one is to reorganize the index and the other is to rebuild the index.	

Reorganize is an online operation while rebuild is not unless you specify ONLINE = ON

ONLINE = ON will only work on Enterprise editions of SQL Server.

ALTER INDEX indexName ON tableName REORGANIZE;

ALTER INDEX indexName ON tableName REBUILD;