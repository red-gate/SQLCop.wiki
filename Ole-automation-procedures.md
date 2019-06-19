You may want to disable these if surface area is a serious concern for you - e.g. https://www.stigviewer.com/stig/ms_sql_server_2016_instance/2018-03-09/finding/V-79333 recommends it.

On the other hand, disabling them will cause some features of SSMS to stop working, and there are few recent reports of the memory leaks etc that made turning them off recommended in earlier SQL Server versions.