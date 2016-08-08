> [Wiki](Home) ▸ **Installation**

Welcome to the slimpd wiki!

###REQUIREMENTS
* __MPD__ music player daemon
* __PHP__
* __MySQL__  
  * user needs:<code>'GRANT PERMISSION'</code>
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

#####CREATE DATABASE
* Create tables and begin import, run:  
  <code>'php /slimpd/slimpd hard-reset'</code>
* Add sphinx-configuration to:  
  <code>'/etc/sphinx/sphinx.conf'</code> based on <code>'/slimpd/config/sphinx.example.conf'</code>
* Update sphinx-index
  * The first time after setting up sphinx you must run:  
  <code>'sudo indexer slimpdmain slimpdsuggest'</code>
  * For all future sphinx updates run:  
  <code>'sudo /slimpd/scripts/sphinx-rotate.sh'</code>

<sup> 1. Sphinx will be optional in the future</sup>