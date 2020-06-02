Welcome to the asterisk-viewer wiki!

( you don't have to install, just copy and change asterisk-cdr-viewer.conf & config.inc.php )
Install: 

# cd /var/www

# tar -xzvf asterisk-cdr-viewer.tgz OR svn checkout http://asterisk-cdr-viewer.googlecode.com/svn/trunk/asterisk-cdr-viewer
( download from source or you can change the http to this git )

# cp asterisk-cdr-viewer/contrib/httpd/asterisk-cdr-viewer.conf /etc/httpd/conf.d/
( you can change alias name in this file )

# service httpd restart
( restart apache )

change settings in /var/www/asterisk-cdr-viewer/include/config.inc.php
( change user password and db )

open browser with url http://your_ip/acdr/
( if you are not change the alias in asterisk-cdr-vieswer.conf )

Recording interface
To display the links to the recorded files:
change the following settings in configuration file ( config.inc.php ):
$system_monitor_dir = '/var/spool/asterisk/monitor'; - is the directory where call recordings are stored
$system_audio_format = 'wav'; - audio file format
Use like this command to start recording ( in asterisk dialplan ): [macro-monitor] exten => s,1,Set(MONITOR_FILE=/var/spool/asterisk/monitor/${UNIQUEID}) exten => s,n,MixMonitor(${MONITOR_FILE}.wav,b)
if you use a different file format, see more examples in functions.inc.php ( function formatFiles)

Original link: https://code.google.com/archive/p/asterisk-cdr-viewer/wikis/ReadMe.wiki
