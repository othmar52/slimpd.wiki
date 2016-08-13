> [Wiki](Home) ▸ **MySQL/MariaDB Database Creation**

Welcome to the slimpd wiki!

###MySQL/MariaDB DATABASE CREATION###
* In this section [MySQL](https://dev.mysql.com/doc/refman/5.5/en/data-directory-initialization.html "MySQL initialization") and [MariaDB](https://mariadb.com/kb/en/mariadb/mariadb-vs-mysql-compatibility/ "MariaDB vs. MySQL compatibility") will be used interchangeably to describe the same database setup.  "For all practical purposes, MariaDB is a binary drop in replacement of the same MySQL version" [MariaDB](https://mariadb.com/kb/en/mariadb/mariadb-vs-mysql-features/ "MariaDB vs. MySQL features") is the recommended choice for installation.  "It’s made by the original developers of MySQL and guaranteed to stay open source." [MariaDB](https://mariadb.com/kb/en/mariadb/mariadb-vs-mysql-features/ "MariaDB vs. MySQL features") uses much of the same [MySQL](https://dev.mysql.com/doc/refman/5.5/en/data-directory-initialization.html "MySQL initialization") code and language _(for example, the line of code below to initialize the server uses <code>"mysql"_install_db...</code> This language does not change regardless of which server you are using.  "mysql" is the default name used in code whether you are using MySQL or MariaDB)_.
* Install [MySQL](https://dev.mysql.com/doc/refman/5.5/en/data-directory-initialization.html "MySQL initialization")/[MariaDB](https://mariadb.com/kb/en/mariadb/installing-system-tables-mysql_install_db/ "MariaDB installing system tables") and initialize the server.  As superuser run _(check your distributions instructions, they may vary)_:
            <code>$ mysql_install_db --user=mysql --basedir=/usr --datadir=/var/lib/mysql</code>  
    
  * Now the [MySQL](https://dev.mysql.com/doc/refman/5.5/en/data-directory-initialization.html "MySQL initialization") or [MariaDB](https://mariadb.com/kb/en/mariadb/mariadb-vs-mysql-features/ "MariaDB vs. MySQL features") service may be started and/or enabled _(systemctl or init-scripts)_.  As superuser run the following command to secure your installation _(follow the prompts. Remember there is no 'password' connected to the installation at this point)_:   
 
        <code>$ mysql_secure_installation</code> 
 
  * Configuration options are read from the following files in the given order: <code>'/etc/my.cnf' '/etc/mysql/my.cnf' '~/.my.cnf'</code>.  
  * Create the [MySQL user and password](https://dev.mysql.com/doc/refman/5.6/en/create-user.html "Create MySQL user"), we'll call our user '_slimpduser_' and password '_mypassword_'.  And create the [MySQL database](https://dev.mysql.com/doc/refman/5.5/en/creating-database.html "Create MySQL database"), we'll call it '_slimpddb_'.  Select your 'hostname'.  'Hostname' tells [MySQL](http://dev.mysql.com/doc/refman/5.7/en/connecting.html "MySQL connecting to the server") what hosts the user can connect from. If you only want it from the same machine you are on/using, use '_localhost_'.  
  * First start [MySQL](http://dev.mysql.com/doc/refman/5.7/en/tutorial.html "MySQL tutorial") in terminal at the command prompt:

       <code>$ mysql -u _user_ -p</code>

  * _User_ is the default admin user name that you created during initialization _(probably 'root')_, and the <code>'-p'</code> will ask you for your password after you hit 'enter'. After correctly entering the password you are in the [MySQL](https://dev.mysql.com/doc/refman/5.7/en/mysql-shell.html "MySQL shell user guide")/[MariaDB](https://mariadb.com/kb/en/mariadb/mariadb-vs-mysql-features/ "MariaDB vs. MySQL features") shell ('mysql>' or 'MariaDB>').  Next create your __sliMpd__ user,password, database, and select your hostname _(omit the **'** from the front and end of names):_  
```php
      MariaDB> CREATE USER 'slimpduser'@'localhost' IDENTIFIED BY 'mypassword';
      MariaDB> CREATE DATABASE 'slimpddb';
      MariaDB> GRANT ALL PRIVILEGES ON 'slimpddb'.* TO 'slimpduser'@'localhost';
      MariaDB> FLUSH PRIVILEGES;
      MariaDB> quit
```  
* Create database tables and begin the import of your music from your [Mpd-database](https://github.com/killhellokitty/slimpd/wiki/Configuration#mpd):

    <code>$ php '*/slimpd/slimpd' hard-reset</code>
***
<p align="right"><a href="#top"><strong>Return To Top</strong></a></p>