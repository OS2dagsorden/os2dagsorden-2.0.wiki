Der kan være flere forskellige årsager til manglende møder

**1. Mødets udvalg er ikke blever tilføjet til whitelisten**

Tilgå OS2web indstillinger her: Indstillinger ->OS2Web indstillinger (admin/config/os2web/settings)og tjek om mødets udvalg findes i den kommaseparerede liste som findes i "Godkendte udvalg" feltet.


![](https://github.com/OS2dagsorden/os2dagsorden-2.0/blob/master/images/Os2web_approved_commitees.JPG)

**2. Mødet blev ignoreret under importen**

I denne situation vil der være en linje i logfilen hvor der står følgende:
 [XML_ID: !id] Agenda !meeting_sub_id will NOT be published. 

Derfor kan alle beskeder relateret med et møde findes i logfilen ved at bruge XML_ID

**Hvor kan logfiler findes?**

Vi bruger Monolog logging på OS2Dagsorden. Alle beskeder fra watchdog loggen gemmes i logfiler (En fil pr dag) på serveren. Hver enkelt fil har dato i filnavnet, så hvis det er nødvendigt er de lette at finde.
Stien til logfilerne kan indstilles her:
_/admin/config/development/monolog/profile/watchdog/handler/rotating_file_handler/edit_

![](https://github.com/OS2dagsorden/os2dagsorden-2.0/blob/master/images/watchdog_log_files.JPG)
