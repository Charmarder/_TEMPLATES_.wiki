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
    select t.id from t
    where (
      select count(t2.id)
      from t2 where t2.id
    )<10
