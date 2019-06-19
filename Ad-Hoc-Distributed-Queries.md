If you use OPENROWSET and OPENDATASOURCE to access data you need to enable Ad Hoc Distributed Queries. By default it is disabled. To enable Ad Hoc Distributed Queries run the following:

`sp_configure ''Ad Hoc Distributed Queries'', 1;`
`GO`
`RECONFIGURE`
`GO`
`sp_configure ''Ad Hoc Distributed Queries'', 1;`
`GO`
`RECONFIGURE`
`GO`