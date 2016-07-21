## Requirements
* MPD
* PHP
* MySQL
* Webserver (apache,nginx,lighttpd,...)
  * read-access to MPD-databasefile (plaintext or gzip supported)
  * read-access to filesystem configured in `mpd.conf:music_directory`
  * **OPTIONAL** [enable module mod_rewrite](http://www.slimframework.com/docs/start/web-servers.html)

### More requirements (will be optional in future)
* lame (for displaying waveforms)
* python2.X (for displaying waveforms)
* [sphinx](http://sphinxsearch.com/)

# Setup
* create a virtualHost which points to your filesystem
* create a MySQL user and database
* copy `config/config_local.sample.ini` to `config/config_local.ini` and check values
* make sure those 3 directories has write-permissions for webserver:
  * `./cache`
  * `./embedded`
  * `./peakfiles`
* setting up database tables
  * if mysql user has grant permissions run `php ./cli-update.php update-db-scheme` to create tables
  * without grant permissions you have to create tables manually based on `config/database.sql`
* run 
    `php ./cli-update.php standard`



NOTE: Sphinx stuff will be optional in future - for now you have to deal with it
* add sphinx-configuration based on `config/sphinx.example.conf`


After importing with cli-update.php you have to update your sphinx-index

the very first time you have to run
`sudo indexer slimpdmain slimpdsuggest`

For all future updates use
`sudo ./scripts/sphinx-rotate.sh`


