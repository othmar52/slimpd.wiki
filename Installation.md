## Requirements
* MPD
* PHP
* MySQL
* Webserver (apache,nginx,...)

### Optional
* lame (for displaying waveforms)
* sphinx 

# Setup
* create a virtualHost which points to your filesystem
* create a MySQL database and insert config/database.sql
* rename config/config_local.sample.ini to config/config_local.ini and check values 
* run 
    php ./cli-update.php

