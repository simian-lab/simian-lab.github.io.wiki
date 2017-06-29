# Description
- The server enviroments we are using on AWS just have one way to export the databases, thats through
 ssh using `mysqldump` and download it by scp; the trouble shows up when you try to import that sql file somewhere, the special characters like `á, ñ, ü` can't get imported fine even defining the reciever database as UTF8. This is caused by a group of "no universal" definitions between the application parts
- The AWS databases its UTF8
- Mysqldump reads the database as latin1 and tranform it to UTF8
- The exported database appears as UTF8 but the special characters are corrupted
- Wordpress creates UTF8 tables even inside a latin database

# Solution
- Follow up this steps to import it right
- Connect through ssh to the server and execute `mysqldump -h host -u user -pPassword --default-character-set=latin1 wordpress > /path/to/file/DumpDB.sql` this will avoid the database to corrupt the characters inside the sql file
- Download by `scp conection@server:/path/to/file/DumpDB.sql /home/User/Downloads/`
- Now on the reciever server make sure that your database is latin1 - Default collation
- Execute `mysql -u user -pPassword newdb < /home/User/Downloads/DumpDB.sql`
- At this point your database should be okay, if you still having some trouble try to modify the line `/*!40101 SET NAMES latin1 */;` inside the sql file changing "latin1" with "utf8" and alter your schema to UTF8
- If you are using wordpress and still having troubles change the wp-config.php file and check that the `DB_CHARSET` and `DB_COLLATE` match with your database