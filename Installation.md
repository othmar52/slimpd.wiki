> [Wiki](Home) ▸ **Installation**

Welcome to the slimpd wiki!

###REQUIREMENTS
* __MPD__ music player daemon
* __PHP__
* __[MySQL](http://dev.mysql.com/doc/refman/5.7/en/tutorial.html "MySQL tutorial")__  
* __Webserver__ _(Apache, Nginx, Lighttpd, ...)_
  * read-access to MPD-database-file _(plain-text or gzip supported)_
  * read-access to filesystem configured in <code>'mpd.conf:music_directory'</code>
  * _optional:_ [enable module mod_rewrite](http://www.slimframework.com/docs/start/web-servers.html "Slimframework.com")
* __Python2.X__
* __Lame__ _(for displaying waveforms)_
    * _optional:_ 
      * __FAAD2__ _(for displaying waveforms for .m4a, .mp4, and, .aac)_
      * __Flac__ and __Metaflac__(usually included within the Flac package) _(for displaying waveforms for .flac)_
      * __Mplayer__ _(for displaying waveforms for .wma and .ac3)_
      * __Vorbis-Tools__ _(for displaying waveforms for .ogg)_
* __[Sphinx](http://sphinxsearch.com/ "Sphinxsearch.com")__ <sup>1</sup> &crarr;

***
###SETUP
* Create a virtual-host which points to your filesystem
* Create a MySQL user and database
* Copy <code>'/slimpd/config/config_local.sample.ini'</code> to <code>'/slimpd/config/config_local.ini'</code>   
  and check values  
* Make sure that your web-server has write access to these directories:
  * <code>'/slimpd/cache/'</code>
  * <code>'/slimpd/embedded/'</code>
  * <code>'/slimpd/peakfiles/'</code>  

#####CONFIGURE MySQL  
* In this section [MySQL](https://dev.mysql.com/doc/refman/5.5/en/data-directory-initialization.html "MySQL initialization") and [MariaDB](https://mariadb.com/kb/en/mariadb/mariadb-vs-mysql-compatibility/ "MariaDB vs. MySQL compatibility") will be used interchangeably to describe the same database setup.  "For all practical purposes, MariaDB is a binary drop in replacement of the same MySQL version" [MariaDB](https://mariadb.com/kb/en/mariadb/mariadb-vs-mysql-features/ "MariaDB vs. MySQL features") is the recommended choice for installation.  "It’s made by the original developers of MySQL and guaranteed to stay open source." [MariaDB](https://mariadb.com/kb/en/mariadb/mariadb-vs-mysql-features/ "MariaDB vs. MySQL features") uses much of the same [MySQL](https://dev.mysql.com/doc/refman/5.5/en/data-directory-initialization.html "MySQL initialization") code and language _(for example, the line of code below to initialize the server uses <code>"mysql"_install_db...</code> This language does not change regardless of which server you are using.  "mysql" is the default name used in code whether you are using MySQL or MariaDB)_.
* Install [MySQL](https://dev.mysql.com/doc/refman/5.5/en/data-directory-initialization.html "MySQL initialization")/[MariaDB](https://mariadb.com/kb/en/mariadb/installing-system-tables-mysql_install_db/ "MariaDB installing system tables") and initialize the server.  As superuser run _(check your distributions instructions, they may vary)_:
            <code>mysql_install_db --user=mysql --basedir=/usr --datadir=/var/lib/mysql</code>  
    
  * Now the [MySQL](https://dev.mysql.com/doc/refman/5.5/en/data-directory-initialization.html "MySQL initialization") or [MariaDB](https://mariadb.com/kb/en/mariadb/mariadb-vs-mysql-features/ "MariaDB vs. MySQL features") service may be started and/or enabled _(systemctl or init-scripts)_.  As superuser run the following command to secure your installation _(follow the prompts. Remember there is no 'password' connected to the installation at this point)_:   
 
        <code>mysql_secure_installation</code> 
 
  * Configuration options are read from the following files in the given order: <code>'/etc/my.cnf' '/etc/mysql/my.cnf' '~/.my.cnf'</code>.  
  * Create the [MySQL user and password](https://dev.mysql.com/doc/refman/5.6/en/create-user.html "Create MySQL user"), we'll call our user '_slimpduser_' and password '_mypassword_'.  And create the [MySQL database](https://dev.mysql.com/doc/refman/5.5/en/creating-database.html "Create MySQL database"), we'll call it '_slimpddb_'.  Select your 'hostname'.  'Hostname' tells [MySQL](http://dev.mysql.com/doc/refman/5.7/en/connecting.html "MySQL connecting to the server") what hosts the user can connect from. If you only want it from the same machine you are on/using, use '_localhost_'.  
  * First start [MySQL](http://dev.mysql.com/doc/refman/5.7/en/tutorial.html "MySQL tutorial") in terminal at the command prompt:

       <code>mysql -u _user_ -p</code>

  * _User_ is the default admin user name that you created during initialization _(probably 'root')_, and the <code>'-p'</code> will ask you for your password after you hit 'enter'. After correctly entering the password you are in the [MySQL](https://dev.mysql.com/doc/refman/5.7/en/mysql-shell.html "MySQL shell user guide")/[MariaDB](https://mariadb.com/kb/en/mariadb/mariadb-vs-mysql-features/ "MariaDB vs. MySQL features") shell ('mysql>' or 'MariaDB>').  Next create your __sliMpd__ user,password, database, and select your hostname _(omit the **'** from the front and end of names):_  
```php
      MariaDB> CREATE USER 'slimpduser'@'localhost' IDENTIFIED BY 'mypassword';
      MariaDB> CREATE DATABASE 'slimpddb';
      MariaDB> GRANT ALL PRIVILEGES ON 'slimpddb'.* TO 'slimpduser'@'localhost';
      MariaDB> FLUSH PRIVILEGES;
      MariaDB> quit
```  
* Create database tables and begin the import of your music from your [Mpd-database](https://github.com/killhellokitty/slimpd/wiki/Configuration#mpd):

    <code>php '*/slimpd/slimpd' hard-reset</code>

#####CREATE [SPHINX](http://sphinxsearch.com/ "Sphinxsearch.com") DATABASE
* Add sphinx-configuration to:  
  <code>'/etc/sphinx/sphinx.conf'</code> based on <code>'/slimpd/config/sphinx.example.conf'</code>
* Update sphinx-index
  * The first time after setting up sphinx you must run:  
  <code>'sudo indexer slimpdmain slimpdsuggest'</code>
  * For all future sphinx updates run:  
  <code>'sudo /slimpd/scripts/sphinx-rotate.sh'</code>

#####SYSTEMCHECK
* After completing setup, run <code>systemcheck</code>.  Either type in sliMpd's web-address and at <code>\*/index.php/\*</code>,change it to <code>\*/index.php/systemcheck</code>, or simply press the 'Gear Icon' on the sliMpd web-page. 
* Scroll down the page and check for 'Success' or 'Error' messages.  This is how to debug your installation.
  * __Filesystem:__ make certain it says 'Success' for every subheading. All 'Error' messages under this heading must be fixed!  

    * <sub><code>READ-PERMISSION TO ACCESS MPD'S MUSIC-DIRECTORY</code> - Your [MPD music-directory](https://github.com/othmar52/slimpd/wiki/Configuration/#mpd ""config_local.ini [mpd]") and its children must be _read_ accessible to your __webserver-user__.</sub>  
    * <sub><code>WRITE-PERMISSION FOR CACHE-DIRECTORY</code> - Your __webserver-user__ must have _write_ permission to the <code>'/slimpd/cache/'</code> directory.</sub>  
    * <sub><code>WRITE-PERMISSION FOR EMBEDDED-DIRECTORY</code> - Your __webserver-user__ must have _write_ permission to the <code>'/slimpd/embedded/'</code> directory.</sub>  
    * <sub><code>WRITE-PERMISSION FOR PEAKFILES-DIRECTORY</code> - Your __webserver-user__ must have _write_ permission to the <code>'/slimpd/peakfiles/'</code> directory.</sub>  

  * __Database:__ [MySQL](#configure-mysql "configure MySQL")-database, make certain it says 'Success' for every subheading. All 'Error' messages under this heading must be fixed!  

    * <sub><code>CONNECTION</code> - You must be able to successfully connect to the MySQL-database created for sliMpd at <code>[http://localhost](http://127.0.0.1 "localhost|http://127.0.0.1")</code>, by having the correct _dbusername_, _dbpassword_, and _dbdatabase_ information added to your <code>['/slimpd/config/config_local.ini'](https://github.com/othmar52/slimpd/wiki/Configuration/#database "config_local.ini [database]").</code></sub>
    * <sub><code>PERMISSIONS OF DATABASE-USER</code> - [MySQL](#configure-mysql "configure MySQL") [database](https://github.com/killhellokitty/slimpd/wiki/Configuration#database "config_local.ini database") _user_ has permission to create databases. </sub>
    * <sub><code>SCHEMA</code> - [MySQL](#configure-mysql "configure MySQL") database tables created correctly via running the <code>php '*/slimpd/[slimpd](https://github.com/othmar52/slimpd/blob/master/slimpd "creat database and import")' hard-reset</code> script.</sub>
    * <sub><code>DATABASE CONTENT</code> - Confirmation of [Mpd-database](https://github.com/killhellokitty/slimpd/wiki/Configuration#mpd "Mpd database") import into the [MySQL](#configure-mysql "configure MySQL") database.  Listing the number of imported Tracks, Albums, Artists, Genres, and Labels.</sub>  

  * __MPD:__ make certain it says 'Success' for every subheading. All 'Error' messages under this heading must be fixed!
    * <sub><code>CONNECTION</code></sub>
    * <sub><code>READ ACCESS TO DATABASE FILE</code></sub>
  * __[Sphinx:](http://sphinxsearch.com/ "Sphinxsearch.com")__ <sup>1</sup> &crarr; make certain it says 'Success' for every subheading. All 'Error' messages under this heading must be fixed!
    * <sub><code>CONNECTION</code></sub>
    * <sub><code>SCHEMA</code></sub>
    * <sub><code>INDEXED DATA</code></sub>
  * __Waveform:__ The 'Success' or 'Error' messages are for the codecs installed. Only the codecs required for your music collection are necessary to have installed.  The 'Show More' buttons, when pressed give detailed information for the creation of the test music file 'Fingerprint' with result comparison. It also provides details for the executed command used to create the test music file 'Waveform' and states whether the test failed or succeeded. These may prove helpful to debug should a codec you have installed not show as successfully creating the 'Fingerprint' and 'Waveform'.
    * <sub><code>MP3 EXTRACT FINGERPRINT</code> and <code>MP3 EXTRACT PEAKS FOR WAVEFORM</code> These are the only exception.  They must be successfully installed with a green 'Check'!</sub>
    * <sub><code>FLAC EXTRACT FINGERPRINT</code> and <code>FLAC EXTRACT PEAKS FOR WAVEFORM</code></sub>
    * <sub><code>WAV EXTRACT FINGERPRINT</code> and <code>WAV EXTRACT PEAKS FOR WAVEFORM</code></sub>
    * <sub><code>M4A EXTRACT FINGERPRINT</code> and <code>M4A EXTRACT PEAKS FOR WAVEFORM</code></sub>
    * <sub><code>AIF EXTRACT FINGERPRINT</code> and <code>AIF EXTRACT PEAKS FOR WAVEFORM</code></sub>
    * <sub><code>AAC EXTRACT FINGERPRINT</code> and <code>AAC EXTRACT PEAKS FOR WAVEFORM</code></sub>
    * <sub><code>OGG EXTRACT FINGERPRINT</code> and <code>OGG EXTRACT PEAKS FOR WAVEFORM</code></sub>
    * <sub><code>WMA EXTRACT FINGERPRINT</code> and <code>WMA EXTRACT PEAKS FOR WAVEFORM</code></sub>
    * <sub><code>AC3 EXTRACT FINGERPRINT</code> and <code>AC3 EXTRACT PEAKS FOR WAVEFORM</code></sub>
  * __Enviroment:__ Currently unimplemented.
    * <sub><code>check if php-pdo is enabled</code> Unimplemented</sub>
    * <sub><code>check locale settings to avoid errors caused by special chars</code> Unimplemented</sub>
  * __Xwax:__ Currently unimpliimented.
    * <sub><code>check connection</code> Unimplemented</sub>




<sup> 1. Sphinx will be optional in the future</sup>