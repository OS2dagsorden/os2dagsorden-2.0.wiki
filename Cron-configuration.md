For cron configuration something like this command should be added into crontab

`/usr/local/bin/drush –r [absolute  path to public_html folder] -l [site url] cron &>/dev/nul`l    

For example  this command


`0,15,30,45 * * * * /usr/local/bin/drush -r /var/www/os2dagsorden.dk/public_html -l os2dagsorden.dk cron &>/dev/null`  
  
means that Drupal cron will be run every 15 min for os2dagsorden.dk installation