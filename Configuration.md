> [Wiki](Home) ▸ **Configuration**

Welcome to the slimpd wiki!

##CONFIGURATION

* [Overview of config_local.ini](#overview-of-config_localini)
* [To begin configuring sliMpd](#to-begin-configuring-slimpd)
* [Default settings list](#default-settings-list)
  * <sub>[\[config\]](#config)</sub>
  * <sub>[\[database\]](#database)</sub>
  * <sub>[\[mpd\]](#mpd)</sub>
  * <sub>[\[filebrowser-hotlinks\]](#filebrowser-hotlinks)</sub>
  * <sub>[\[images\]](#images)</sub>
* [visual graphs for images](#visual-graphs-for-images)
    * <sub>[read_embedded](#read_embedded)</sub>
    * <sub>[look_current_directory](#look_current_directory)</sub>
    * <sub>[look_cover_directory](#look_cover_directory)</sub>
    * <sub>[look_parent_directory](#look_parent_directory)</sub>
    * <sub>[look_silbling_directory](#look_silbling_directory)</sub>


<h3 id="overview-of-config_localini">Overview of config_local.ini</h3>

The configuration files include all of the <code>.ini</code> files located within the <code>['/slimpd/core/config/'](https://github.com/othmar52/slimpd/tree/master/core/config "config directory")</code> directory.  Do not directly change any of the <code>.ini</code> files, except for the _gitignored_ <code>'/slimpd/core/config/config_local.ini'</code> that will be created. 

The last config file to be loaded by sliMpd is <code>'/slimpd/core/config/config_local.ini'</code>.  This means the content of this file will override any __"default"__ configuration.  
 * For example, lets grab this piece of code from the <code>['/slimpd/core/config/artists.ini'](https://github.com/othmar52/slimpd/blob/master/core/config/artists.ini "artists.ini")</code> file:
```php
[artist-glue]
1 = ","
2 = "+"
3 = "&amp;"
```
 * And override it in the <code>'/slimpd/core/config/config_local.ini'</code> with this:
```php
[artist-glue]
1 = "xxx"
2 = "-"
3 = "&amp;"
```
As you can see, it is possible to add and, or override any of the other <code>.ini</code> files within the <code>['/slimpd/core/config/'](https://github.com/othmar52/slimpd/tree/master/core/config "config directory")</code> directory.  Even if the code is not present within the sample file <code>['/slimpd/core/config/config_local.sample.ini'](https://github.com/othmar52/slimpd/blob/master/core/config/config_local.sample.ini "sample config_local.ini")</code>.  However, the __"default"__ configuration should suffice for most situations.  The only nessasary changes will be made within the <code>'/slimpd/core/config/config_local.ini'</code> file itself.  

***

<h3 id="to-begin-configuring-slimpd">To begin configuring sliMpd</h3>
* Copy the <code>['/slimpd/core/config/config_local.sample.ini'](https://github.com/othmar52/slimpd/blob/master/core/config/config_local.sample.ini "sample config_local.ini")</code> to <code>'/slimpd/core/config/config_local.ini'</code>.

***

<h3 id="default-settings-list">Default settings list</h3>  
Here is a list of all the settings and the options available as __"default"__ within the <code>'/slimpd/core/config/config_local.ini'</code>:

***

<h4 id="config">[config]</h4>

| Property | Type | Default Value | Description |
| -------- | :--: | ------------- | ----------- |
| **cli-verbosity** | Number | `1` | If `1`, sliMpd will keep a minimal log of its errors and warnings. |
| **absRefPrefix** | String | `/index.php/` | __Default__ selected setting without <code>[mod_rewrite](http://www.slimframework.com/docs/start/web-servers.html "Slimframework.com")</code> running sliMpd at http://localhost |
| **absFilePrefix** | String | `/` | __Default__ selected setting without <code>[mod_rewrite](http://www.slimframework.com/docs/start/web-servers.html "Slimframework.com")</code> running sliMpd at http://localhost |
| | | |
| **absRefPrefix** | String | `/` | __Disabled__ setting with <code>[mod_rewrite](http://www.slimframework.com/docs/start/web-servers.html "Slimframework.com")</code> running sliMpd at http://localhost |
| **absFilePrefix** | String | `/` | __Disabled__ setting with <code>[mod_rewrite](http://www.slimframework.com/docs/start/web-servers.html "Slimframework.com")</code> running sliMpd at http://localhost |
| | | |
| **absRefPrefix** | String | `/slimpd/index.php/` | __Disabled__ setting without <code>[mod_rewrite](http://www.slimframework.com/docs/start/web-servers.html "Slimframework.com")</code> running slimpd in a subdirectory like http://localhost/slimpd |
| **absFilePrefix** | String | `/slimpd/` | __Disabled__ setting without <code>[mod_rewrite](http://www.slimframework.com/docs/start/web-servers.html "Slimframework.com")</code> running slimpd in a subdirectory like http://localhost/slimpd |

***

<h4 id="database">[[[database]|MySQL-MariaDB-Database-Creation]]</h4>  

| Property | Type | Default Value | Description |
| -------- | :--: | ------------- | ----------- |
| **dbusername** | String | <code>'_user_'</code> | MySQL database user name created for sliMpd's MySQL database. |
| **dbpassword** | String | <code>'_password_'</code> | SliMpd's MySQL database user password _(currently, clear text only)_. |
| **dbdatabase** | String | <code>'_database_'</code> | SliMpd's MySQL database name. |

***

<h4 id="mpd">[mpd]</h4>

| Property | Type | Default Value | Description |
| -------- | :--: | ------------- | ----------- |
| **host** | String | <code>127.0.0.1</code> | __Default__ MPD host web address. |
| **port** | String | <code>6600</code> | __Default__ port for MPD. |
| **dbfile** | String | <code>'_/var/lib/mpd/database_'</code> | Enter the location of your MPD database file. |
| | | |
| **musicdir** | String | <code>'_/my/Music/directory/_'</code> | Insert the same path to your music directory as defined in your mpd.conf file _('/etc/mpd.conf')_.! |
| **alternative_musicdir** | String | <code>'_/my/other/Music/directory/_'</code> | __Disabled__ by default.  Insert the path to an additional or alternative music directory. |

***

<h4 id="filebrowser-hotlinks">[filebrowser-hotlinks]</h4>

| Property | Type | Default Value | Description |
| -------- | :--: | ------------- | ----------- |
| **1** | String | <code>music/Electro</code> | __Disabled__ listings for additional directories within the root of the filebrowser. |
| **2** | String | <code>"music/Drum & Bass"</code> | __Disabled__ listings for additional directories within the root of the filebrowser. |
| **X** | String | <code>'_music/someStyle_'</code> | __Disabled__ listings for additional directories within the root of the filebrowser _(3 - anyNumber)_. |

***

<h4 id="images">[images]</h4> 
Images will be added to the entire 'album directory'.
The following are 4 seperate and combineable options for adding images to albums.  Also see the visual interpretation bellow under the [image] visual graphs header.

| Property | Type | Default Value | Description |
| -------- | :--: | :-----------: | ----------- |
| **read_embedded** | Boolean | `1` | The import script extracts images which are embedded within the individual music file tags. <p><sub> __NOTE:__ activating this option slows the initial import process if your music files are embedded with images.</sub></p> |
| **look_current_directory** | Boolean | `1` | Import all images from the album directory _(directly in '/music/artist/someAlbum')_. |
| **look_cover_directory** | Boolean | `1` | Import images from 'artwork directories' within the artist album directory _(ie. '/music/artist/someAlbum/CoverArt')_.  See: <code>['/slimpd/core/config/config.ini'](https://github.com/othmar52/slimpd/blob/master/core/config/config.ini "common_artwork_dir_names")</code>.  <p><sub> __NOTE:__ if you add more <code>'common_artwork_dir_names'</code> to your <code>'/slimpd/core/config/config_local.ini'</code>, the names must be lowecase and in the form of a single word.</sub></p>  |
| **look_parent_directory** | Boolean | `1` | Each album will have images from its parent directory added to it _(ie. '/music/PARENT/someAlbum')_.  <p><sub> __NOTE:__ this option is only applied if all other activated image importing options fail to find any images.</sub></p> | 
| **look_silbling_directory** | Boolean | `1` | Imports images within sibling directories inside the same 'album directory' _(common in albums with multiple CD disk folders)_.  See: <code>['/slimpd/core/config/config.ini'](https://github.com/othmar52/slimpd/blob/master/core/config/config.ini "common_artwork_dir_names")</code>.  <p><sub> __NOTE:__ if you add more <code>'common_artwork_dir_names'</code> to your <code>'/slimpd/core/config/config_local.ini'</code>, the names must be lowecase and in the form of a single word.</sub></p> |

***

<h3 id="visual-graphs-for-images">visual graphs for images</h3>

<h5 id="read_embedded">read_embedded</h5>  
```
/music/artist/someAlbum
├── Track 01 without embedded images.mp3
├── Track 02 with embedded images.mp3       *
├── Track 03 without embedded images.mp3
└── Imagefile1.png
```
***

<h5 id="look_current_directory">look_current_directory</h5>  
```
/music/artist/someAlbum
├── Track 01.flac
├── Track 02.flac
├── Track 03.flac
├── Imagefile1.jpg  *
└── Imagefile2.png  *
```
***

<h5 id="look_cover_directory">look_cover_directory</h5>  
```
/music/artist/someAlbum
├── CoverArt
│   ├── front.jpg     *
│   └── back.jpg      *
├── Track 01.flac
├── Track 01.flac
└── Imagefile 1.png
```
***

<h5 id="look_parent_directory">look_parent_directory</h5>  
```
/music/PARENT
├── My awesome album 1
│   ├── Track 01.flac
│   └── Track 02.flac
├── My awesome album 2
│   ├── Track 01.flac
│   └── Track 02.flac
└── Imagefile 1.png        *
```
***

<h5 id="look_silbling_directory">look_silbling_directory</h5>  
```
/music/artist/someAlbum
├── Covers
│   ├── front.jpg     *
│   └── back.jpg      *
├── Disc 1
│   ├── Track 101.flac
│   └── Track 102.flac
└── Disc 2
    ├── Track 201.flac
    └── Track 202.flac
```
***

<p align="right"><a href="#top"><strong>Return To Top</strong></a></p>
