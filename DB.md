## SQL
[MySQL - MySQL Extensions to ANSI SQL92](http://dba.fyicenter.com/Interview-Questions/MySQL/MySQL_MySQL_Extensions_to_ANSI_SQL92.html)

**with**  - оператор работы с деревьями

#### Выбрать первые 10 элементов не используя limit и т.д.:

    select t.id from t
    where (
      select count(t2.id)
      from t2 where t2.id
    )<10

## MySql

**Export (template for .bat file):**

    mysqldump --default-character-set=cp1251 auto >auto_data.sql

**Import (template for .bat file):**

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

## Oracle
**Find who lock table and delete locks:**

    select object_id, object_name from user_objects where object_name = 'DISTRIBUTION_STATUS'

    -- Get session IDs (SID):
    select * from v$lock where id1=99389

    -- Get session info:
    select * from v$session where sid in (395, 396)

    -- Kill sission:
    alter system kill session '395,12645'