UTStats not working for you? Maybe the following will help:

## Requirements

- Access to the Unreal Tournament log files
- PHP & MySQL enabled webserver
- PHP needs to allow ftpconnect etc. if you wish to use auto-ftp of logs

## Errors and Warnings

UTStats is pretty old so errors or warnings you'll encounter are most likely caused by deprecated or functions that are not supported any more. If you find any please [file an issue](https://github.com/sn3p/utstats/issues) so it can be fixed. Some examples that I've encountered in the past:

--

> ### Expression #1 of SELECT list is not in GROUP BY clause and contains nonaggregated column 'utstats.uts_player.gamescore' which is not functionally dependent on columns in GROUP BY clause; this is incompatible with sql_mode=only_full_group_by

Errors similar to this are caused by the [`ONLY_FULL_GROUP_BY`](https://dev.mysql.com/doc/refman/5.7/en/sql-mode.html#sqlmode_only_full_group_by) SQL Mode. If you encounter this please [file an issue](https://github.com/sn3p/utstats/issues).  
You can fix it by removing the `ONLY_FULL_GROUP_BY` SQL Mode in your MySQL config:

```ini
[mysqld]
sql_mode="TRADITIONAL"
```

Or by executing the following SQL statements:

```mysql
SET GLOBAL sql_mode='TRADITIONAL';
SET SESSION sql_mode='TRADITIONAL';
```

To determine the current `sql_mode` value, use the following statements:

```mysql
SELECT @@GLOBAL.sql_mode;
SELECT @@SESSION.sql_mode;
```

## Still Having a Problem?
Check the [UTStats Forums on unrealadmin.org](http://www.unrealadmin.org/forums/forumdisplay.php?f=174)  
[File an issue](https://github.com/sn3p/utstats/issues) - be sure to include as many details as possible.  
Contact me on IRC (#passionategaming @ Quakenet.org)