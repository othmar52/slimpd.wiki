## Requirements
* MPD
* PHP
* MySQL
* Webserver (apache,nginx,...)
  * read-access to MPD-databasefile (currently only plaintext-support [#2](../issues/2))
  * read-access to filesystem configured in `mpd.conf:music_directory`


### Optional
* lame (for displaying waveforms)
* python2.X (for displaying waveforms)
* sphinx 

# Setup
* create a virtualHost which points to your filesystem
* create a MySQL database based on `config/database.sql`
* copy `config/config_local.sample.ini` to `config/config_local.ini` and check values
* make sure those 3 directories has write-permissions for webserver:
  * `./cache`
  * `./embedded`
  * `./peakfiles`
* run 
    `php ./cli-update.php`

