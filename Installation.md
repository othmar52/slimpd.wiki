## Requirements
* MPD
* PHP
* MySQL
  * MySQL user needs `GRANT PERMISSION`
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
  * run `php ./slimpd hard-reset` to create tables and start the import



NOTE: Sphinx stuff will be optional in future - for now you have to deal with it
* add sphinx-configuration based on `config/sphinx.example.conf`


After importing with `./slimpd` script you have to update your sphinx-index

the very first after setting up the sphinx configuration time you have to run
`sudo indexer slimpdmain slimpdsuggest`

For all future updates use
`sudo ./scripts/sphinx-rotate.sh`


