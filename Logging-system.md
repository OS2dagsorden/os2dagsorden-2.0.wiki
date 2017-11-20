Monolog logging system is used for log events and errors on OS2dagsorden. 

For configuration go **/admin/config/development/monolog**.

![](https://github.com/OS2dagsorden/os2dagsorden-2.0/blob/master/images/Logging%20system/monolog%20logging.JPG)

There are 2 Logging Channels:
* Os2dagsorden Watchdog Logging  - channel that watchdog messages are routed through.
* Send to friend - Channel for handling bullet point sharing - "Send til ven"

Each channel has one of  4 logging profile. 

![](https://github.com/OS2dagsorden/os2dagsorden-2.0/blob/master/images/Logging%20system/monolog%20logging_1.JPG)

For **Os2dagsorden Watchdog Logging** channel usually used _Os2dagsorden logging production_ profile  and for Send to friend channel - _Os2web send to friend_ profile.

Os2dagsorden logging production profile   save all error messages with severity level above than “Critical” into log file  and send notification email to administrator. Administrator email address and  path to the log file andcan be configured   **/admin/config/development/monolog/profile/os2dagsorden_logging_production/handler/native_mail_handler/edit**  (Native mail handler)

![](https://github.com/OS2dagsorden/os2dagsorden-2.0/blob/master/images/Logging%20system/monolog%20logging_4.JPG)

 **/admin/config/development/monolog/profile/os2dagsorden_logging_production/handler/rotating_file_handler/edit** (Rotating File Handler)

![](https://github.com/OS2dagsorden/os2dagsorden-2.0/blob/master/images/Logging%20system/monolog%20logging_2.JPG)

Send to friend channel save info about all bullet points which were sent in database table and in the log file on the server. Path to log file can be configured here 

**/admin/config/development/monolog/profile/os2web_send_to_friend/handler/rotating_file_handler/edit**
 
Send to friend log report can be find  **/admin/reports/send_to_friend_log**
