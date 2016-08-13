<head>
<link rel=”stylesheet” id=”font-awesome-css” href=”//netdna.bootstrapcdn.com/font-awesome/4.0.3/css/font-awesome.css” type=”text/css” media=”screen”>
</head>
> [Wiki](Home) ▸ **Installation**

<body>
Welcome to the slimpd wiki!

##DEPENDENCIES  
* [__MPD__ music player daemon](https://github.com/othmar52/slimpd/wiki/Configuration/#mpd)  
* [__MySQL/MariaDB__](#configure-mysql)  
* __PHP__  
* __Python2.X__  
* __[Sphinx](http://sphinxsearch.com/ "Sphinxsearch.com")__ <sup>1</sup>&crarr;  
* __Webserver__ _([Apache, Nginx, Lighttpd](https://help.dreamhost.com/hc/en-us/articles/215945987-Web-server-performance-comparison "Web server performance comparison"), ...)_  
  * read-access to MPD-database-file _(plain-text or gzip supported)_  
  * read-access to filesystem configured in <code>'mpd.conf:music_directory'</code>  
  * _optional:_ [enable module mod_rewrite](http://www.slimframework.com/docs/start/web-servers.html "Slimframework.com")   

<h3 id="supported-audio-formats">Supported audio formats</h3>  
<blockquote><sup>MP3, M4A, MP4, AAC, FLAC, WMA, AC3, and, OGG</sup></blockquote>   
* __Lame__ _(for displaying waveforms)_  
    * <sub>_optional:_</sub>  

      * __FAAD2__ _(for displaying waveforms for .m4a, .mp4, and, .aac)_  
      * __Flac__ and __Metaflac__(usually included within the Flac package) _(for displaying waveforms for .flac)_  
      * __Mplayer__ _(for displaying waveforms for .wma and .ac3)_  
      * __Vorbis-Tools__ _(for displaying waveforms for .ogg)_  

***
##SETUP
* Create a virtual-host which points to your filesystem

<h3 id="configure-mysql">Configure MySQL</h3>   
<blockquote><sup>For help: [[MYsQL/MariaDB database creation]]</sup></blockquote>     
* [MySQL](https://dev.mysql.com/doc/refman/5.5/en/data-directory-initialization.html "MySQL initialization") and [MariaDB](https://mariadb.com/kb/en/mariadb/mariadb-vs-mysql-compatibility/ "MariaDB vs. MySQL compatibility") are considered interchangeable although MariaDB is recomended.  
* __Webserver-user__ must have _write_ permission to __[CREATE DATABASE](https://github.com/killhellokitty/slimpd/wiki/Configuration#database "config_local.ini [database]")__.  

###Configure sliMpd  
<blockquote><sup>For help: [[Configuration]]</sup></blockquote>       
* Copy <code>\*/slimpd/config/config_local.sample.ini</code> to <code>*/slimpd/config/config_local.ini</code>   
  and [[check values|Configuration]].  
* Make sure that your web-server has write access to these directories:
```bsh
  */slimpd/cache/
  */slimpd/embedded/
  */slimpd/peakfiles/
```   

###Import music library 
* This will create your [MySQL database](https://github.com/killhellokitty/slimpd/wiki/Configuration#database "config_local.ini [database]") tables and begin the import of your music from your [Mpd-database](https://github.com/killhellokitty/slimpd/wiki/Configuration#mpd):

    <code>$ php '*/slimpd/slimpd' hard-reset</code>

###Create [Sphinx](http://sphinxsearch.com/ "Sphinxsearch.com") database
* Add Sphinx-configuration to: <code>/etc/sphinx/sphinx.conf</code> based on <code>\*/slimpd/config/sphinx.example.conf</code>.  
    <sub>Under most circumstances you can copy <code>*/slimpd/config/sphinx.example.conf</code> to <code>/etc/sphinx/sphinx.conf.</code></sub>
* Update the Sphinx-index.
  * The first time after setting up Sphinx you must run:  

    <code># indexer slimpdmain slimpdsuggest</code>    

  * For all future Sphinx updates run: 
 
    <code># */slimpd/scripts/sphinx-rotate.sh</code>    

###Systemcheck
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


<a href=”#” class=”back-to-top” style=”display: inline;”>
 
<i class=”fa fa-arrow-circle-up”></i>
 
</a>

<script>
 
jQuery(document).ready(function() {
 
var offset = 250;
 
var duration = 300;
 
jQuery(window).scroll(function() {
 
if (jQuery(this).scrollTop() > offset) {
 
jQuery(‘.back-to-top’).fadeIn(duration);
 
} else {
 
jQuery(‘.back-to-top’).fadeOut(duration);
 
}
 
});
 
&nbsp;
 
jQuery(‘.back-to-top’).click(function(event) {
 
event.preventDefault();
 
jQuery(‘html, body’).animate({scrollTop: 0}, duration);
 
return false;
 
})
 
});
 
</script>

<script src=”//ajax.googleapis.com/ajax/libs/jquery/1.11.0/jquery.min.js”></script>
<sup> 1. Sphinx will be optional in the future</sup>
</body>