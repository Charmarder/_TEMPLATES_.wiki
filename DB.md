## SyBase - Adaptive Server Enterprise (ASE)
#### Environment Variables
    export SYBASE=/path/to/sybase/OpenClientServer
    export SYBASE_OCS=OCS-15_0
    export ISQL=$SYBASE/$SYBASE_OCS/bin/isql
    export BCP=$SYBASE/$SYBASE_OCS/bin/bcp 

    export SYBASE_INCLUDE=$SYBASE/$SYBASE_OCS/include
    export SYBASE_LIB=$SYBASE/$SYBASE_OCS/lib
    export LD_LIBRARY_PATH=$SYBASE_LIB:${LD_LIBRARY_PATH}

#### Interfaces file contains entries for all Sybase servers (Service Names)
    $SYBASE/interfaces

#### SyBase command line tools
    $SYBASE/$SYBASE_OCS/bin/isql -SServiceName -Uuserid -Ppassword


## Oracle
#### Environment Variables
    # Used by sqlplus for local db connection
    ORACLE_SID=<SERVICE_NAME from tnsnames.ora>
    # Used by sqlplus for remote db connection and will overrides the ORACLE_SID
    TWO_TASK=<SERVICE_NAME>

    export ORACLE_HOME=$ORACLE_HOME ORACLE_SID=$ORACLE_SID TWO_TASK=$TWO_TASK
    export PATH=$ORACLE_HOME/bin:$PATH LD_LIBRARY_PATH=$ORACLE_HOME/lib:$LD_LIBRARY_PATH

#### Location of tnsnames.ora file
    # All Oracle SIDs which sqlplus can connect stored in this file
    $ORACLE_HOME/network/admin/tnsnames.ora

#### Perl liner to check connection and print list of user tables
    perl -I/path/to/cpan/lib -MDBI -e 'my $dbh = DBI->connect("dbi:Oracle:host:port/service","user","passwort") || die "Fail to connect: $DBI::errstr"; my $sth = $dbh->prepare(qq{SELECT table_name FROM user_tables}); $sth->execute(); print "List of tables:\n\n"; while(my $row = $sth->fetchrow_hashref() ) {my $aa = join(",", map{"$_: $row->{$_}"} keys %$row); print $aa} $sth->finish();'

#### Oracle command line client
    sqlplus 'user/password[@DB]'  # where DB is SERVICE_NAME from tnsnames.ora file
    sqlplus 'username/password@host:port/service' 
    echo "select 1 from dual;" | sqlplus -s username/password@host:1521/service

#### Find who lock table and delete locks:

    select object_id, object_name from user_objects where object_name = 'DISTRIBUTION_STATUS'

    -- Get session IDs (SID):
    select * from v$lock where id1=99389

    -- Get session info:
    select * from v$session where sid in (395, 396)

    -- Kill sission:
    alter system kill session '395,12645'

## MySql

#### Export (template for .bat file):
    mysqldump --default-character-set=cp1251 auto >auto_data.sql

#### Import (template for .bat file):
    mysqladmin -f drop $db
    ::mysqladmin create $db
    mysql --execute="create database $db character set cp1251"
    ::mysql --default-character-set=cp1251 --execute="source $file_name" $db
    mysql --execute="source $file_name" db

    # set privileges
    grant all on $db.* to $user identified by '$password';
    use mysql
    insert into user (host, user, password) values ('localhost', '$user', '*6028407E07FC9324650F21AB77FB454DDFF0A5BA');  # $password = 'Sti3H9_N'
    flush privileges;

#### IP (IPv4) coding to 32-bit number:
```sql
# ATON - Address To Number, NTOA - Number To Address
INET_ATON(ip) -- coding
INET_NTOA(ip) -- decoding
```

#### Change character set for DB and tables
```sql
ALTER TABLE table1 CONVERT TO CHARACTER SET utf8;
ALTER TABLE table1 DEFAULT CHARACTER SET utf8;
ALTER DATABASE database1 DEFAULT CHARACTER SET utf8;
SHOW VARIABLES LIKE 'ch%';
```

## SQLite
    sqlite3 database.sqldb 'select count(*) from table'

## LDAP
#### Use *ldapsearch*
    ldapsearch [options] filter [attributes...]
    ldapsearch -h <ldap server> -p <port> -w '<password>' -D <user dn> -b <base dn for search> "(cn=$role)" attr1 attr2

## SQL
[MySQL - MySQL Extensions to ANSI SQL92](http://dba.fyicenter.com/Interview-Questions/MySQL/MySQL_MySQL_Extensions_to_ANSI_SQL92.html)

**with**  - оператор работы с деревьями

#### Выбрать первые 10 элементов не используя limit и т.д.:
```sql
select t.id from t
where (
  select count(t2.id)
  from t2 where t2.id
) < 10
```

#### Task: get row with max date
```sql
-- 1. use LIMIT (mySQL)
SELECT * FROM table ORDER BY date DESC LIMIT 1;

-- 2. use NOT EXIST subquery
SELECT * FROM table t1 
WHERE id=10 AND date <= '4/4/2004 14:30' 
  AND NOT EXISTS(
    SELECT * FROM table t2
    WHERE t2.id=10 
      AND t2.date<='4/4/2004 14:30' 
      AND t2.date>t1.date
  );
```

#### Task: Выборка первой/последней записи в группах.
```sql
USE `test`;
DROP TABLE `user`;
CREATE TABLE `user` (
  `id` bigint(20) unsigned NOT NULL AUTO_INCREMENT,
  `name` varchar(100) DEFAULT NULL,
  `rate` bigint(20) unsigned NOT NULL DEFAULT '0',
  `group_id` bigint(20) unsigned DEFAULT NULL,
  PRIMARY KEY (`id`)
);
INSERT INTO user VALUES (1, 'Name1', 1, 1);
INSERT INTO user VALUES (2, 'Name2', 2, 1);
INSERT INTO user VALUES (3, 'Name3', 3, 1);
INSERT INTO user VALUES (4, 'Name4', 1, 2);
INSERT INTO user VALUES (5, 'Name5', 1, 3);
INSERT INTO user VALUES (6, 'Name6', 3, 3);
INSERT INTO user VALUES (7, 'Name7', 3, 3);

/* С1: Агрегатный подселект в FROM блоке */
SELECT t1.*
FROM user t1 JOIN
  (SELECT MAX(t2.id) pid FROM user t2 GROUP BY group_id ) t
    ON t.pid=t1.id;

/* С2: Агрегатный подселект в WHERE блоке */
SELECT t1.*
FROM  user t1
WHERE t1.rate = (SELECT MAX(t2.rate) FROM user t2 WHERE t2.group_id=t1.group_id);

SELECT t1.*
FROM  user t1
WHERE t1.id = (SELECT min(t2.id) FROM user t2 
               WHERE t2.group_id=t1.group_id
                 and t2.rate = (SELECT max(t3.rate) FROM user t3 WHERE t3.group_id=t2.group_id )
               );

/* C3: (ORDER BY column LIMIT 1) подселект в WHERE блоке */
SELECT *
FROM  user t1
WHERE t1.id = (SELECT t2.id
               FROM user t2
               WHERE t2.group_id=t1.group_id
               ORDER BY -t2.rate, -t2.id
               LIMIT 1);
-- using "-" in not best practice use DESC instead

/* C4: LEFT JOIN с неравенством и проверкой на NULL */
SELECT t1.*
FROM user t1
          LEFT JOIN user t2
                 ON t1.group_id=t2.group_id AND t1.rate < t2.rate
WHERE t2.id IS NULL;
```

