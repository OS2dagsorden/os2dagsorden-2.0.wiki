#Installation af os2dagsorden-2.0
Igennem hele denne guide vil vi bruge dagsorden.eu som installationsnavn, installationssti og installations URL.
Når du ser dette navn skal du derfor erstatte det med navnet på din egen løsning.

## Installations profil
For at starte installationen skal du tilgå URL'en dagsorden.eu/install.php
1. Vælg profil
* Vælg OS2DagsordenBasic installation
* Næste skærm
2. Vælg sprog
* Sprog - English
* Næste skærm
3. Herefter starter der en automatisk proces
* Verify requirements...
* Set up database...
* Install profile...
* Næste skærm
4. Konfigurer side, her bruges engelske felttitler
* Site name: OS2Dagsorden
* Site e-mail address: noreply@bellcom.dk
* Username: ******
* E-mail address: drupal@bellcom.dk
* Password: ******
* Default country: Denmark
* Default time zone: Timezone: Europe/Copenhagen
* Check for updates automatically: Ja
* Receive e-mail notifications: Ja
* Næste skærm
5. Revert alle features
* Næste skærm
6. OS2Dagsorden
* Vælg ESDH plugin: Acadre
* Konfigurer os2dagsorden nu? : Nej
* Næste skærm
7. Du er nu færdig med basis installationen

## Importering af oversættelser
### Hen oversættelsesfil til din computer
1. Tilgå github.com/os2dagsorden/os2dagsorden-2.0 find og download da.po filen:
![Language po file](https://github.com/os2dagsorden/os2dagsorden-2.0/blob/master/images/os2dagsorden-2.0_po.png)
Gem filen til lokal mappe

2. I "Regional and language" sektionen tilgå "Translate interface"
![Import translation file](https://github.com/os2dagsorden/os2dagsorden-2.0/blob/master/images/os2dagsorden-2.0_po_import.png)

* I "Import" fanen skal du bruge "Browse" knappen til at finde den da.po du hentede i det foregående trin
* Import into: Danish (Dansk)
* Du skal vælge følgende mode: Strings in the uploaded file replace existing ones, new ones are added. The plural format is updated.

## OS2Dagsorden * > PDF opsætning
Vær opmærksom på at **os2web_pdf_converter** script (https://github.com/bellcom/os2web_pdf_converter) ligger i /var/www/dagsorden.eu/cron mappen på serveren. 

Vær sikker op at du har de følgende teknologier installeret på serveren du bruger når du kører dette script.

#### mapitool (Convert .msg to .eml)

     sudo apt-get install rubygems

#### Install ruby gem

     gem install ruby-msg

#### munpack (Bruges til at kunne pakke .eml files ud) 

     sudo apt-get install mpack

#### soffice (Bruges til at konvertere Libre office til PDF) 

     sudo apt-get install libreoffice

#### ImageMagick (Konverter multisidede .tiff files til PDF) 

     sudo apt-get install imagemagick

#### UnoConv (Konverterer dokumenter fra OpenOffice til PDF) 

     sudo apt-get install unoconv

For at planlægge, tilføj følgende kommandoer til crontabben.

    php /var/www/dagsorden.eu/cron/os2web_pdf_converter.cron.php /var/www/dagsorden.eu/public_html/sites/default/files/os2convert /var/www/dagsorden.eu/public_html 

> Argumenter:
> 1. Sti til de filer som skal konverteres. Denne sti skal enten være en relativ sti eller en absolut sti.
> 2. Stien til din Drupal instans. Når der bruges en valid Drupal sti vil løsningen automatisk forsøge at opdatere den tilsvarende filentitet i Drupal med den nye .pdf URI. Hvis der gives en Drupal sti bliver Drupal bootstrappet med databaseadgang.
> 3. Custom StreamWrapper. acadre:// Bruges til at undgå media browsers plus problemer.

Tilgå konfigurationen i sektionen "OS2Dagsorden Setup" vælg "OS2dagsorden Settings"
![PDF converter settings](https://github.com/os2dagsorden/os2dagsorden-2.0/blob/master/images/pdfconverter_settings.jpg)

Find feltet "* > PDF CONVERTING CONFIGURATION".

**Type of files to be converted when importing**: En kommasepareret liste over filtyper der skal konverteres 

**Directory to send the files for converting**: Sti til den mappe hvor filerne som skal konverteres ligger, vær sikker på at den mappe findes, hvis ikke skal den oprettes.

_Note: public:// is the alias. Check its value on the configuration page in the "Media" section - File system "Public file system path"._

Please note that the above mentioned script only takes care about the actual file converting and nothing else. To let Drupal know about the converted files we are using extra drupal module os2web_converter_manager, which has a typical Drupal cron to facilitate its needs.

## OS2Dagsorden pdf2htmlEX setup
Go to http://dagsorden.eu/admin/reports/status to search for the "OS2Dagsorden pdf2htmlEX" Error messages.

Error messages are: "Path for HTML files to be rendered is missing" and "Update pdf2htmlex version up to 0.6 or higher"

First of all we need to tell to OS2Dagsorden that we have already pdf2htmlEX installed. In a terminal use command to get the installation path:

     which pdf2htmlEX

you will get answer similar to this:

    /usr/local/bin/pdf2htmlEX


If no answer received, it means that pdf2htmlEX is not installed. It's installaltion is well documented and support multiple platforms.
​

Optionally you can provide a custom path to where to save the rendered HTML. If the path is omitted, HTML are generated in the same place as the original files. Example: 

    /var/www/dagsorden.eu/public_html/sites/default/files/os2convert

Provided path needs to exist and be writtable.

Go to the Configuration In the section "OS2dagsorden Setup" select OS2dagsorden Settings

![Configuration](https://github.com/os2dagsorden/os2dagsorden-2.0/blob/master/images/os2dagsorden-2.0_pdf.png)

Navigate down to the "PDF > HTML Converter settings".
* Path to pdf2htmlEX: /usr/local/bin/pdf2htmlEX
* Path for HTML files to be rendered(optional).

_Note: public:// is the alias. Check its value on the configuration page in the "Media" section - File system "Public file system path"_

Also you need to set Private file system path: 

    sites/default/files/private

Temporary directory: 

    /var/www/dagsorden.eu/tmp
 
##Disabling default People view
Navigate to Structure views page
![Disable the default people view](https://github.com/os2dagsorden/os2dagsorden-2.0/blob/master/images/os2dagsorden-2.0_po_view1.png)

Search for "Administration: Users" view and disable it.

After that run in the terminal "drush cc all" command to clear a cache.

## Meeting import
There are three type of meetings. They are Acadre, eDoc and SBSYS (and agenda management) that are supported

#### Let`s start working with Acadre.
Now we have Acadre activated, eDoc and SBSYS deactivated (screenshot taken from Modules->OS2WEB - ESDH section):
![Acadre 1](https://github.com/os2dagsorden/os2dagsorden-2.0/blob/master/images/screen_shot_2017-06-22_at_20.30.50.png)

To setup meeting import from XML file go to OS2 Web setup. In Meeting import section set
Path to Acadre publish folder: public://acadre/ (which means: public_html/sites/default/files/acadre)

Approved committees: 57

![Acadre 2](https://github.com/os2dagsorden/os2dagsorden-2.0/blob/master/images/screen_shot_2017-06-22_at_20.53.07.png)

Copy example meeting from your local repository to 

    public://acadre (from profiles/os2dagsorden/modules/os2web_acadre_esdh/example/ to sites/default/files/acadre/

Note: committees IDs you can find in the XML files located in the 

    /var/www/dagsorden.eu/public_html/sites/default/files/acadre/ 

folder. Try to find: "...<field sysid="57"/>..." in the file committeed ID is 57.
* Save configuration.

Next go to configutation OS2 Web setup ESDH status tab. Press "Run import" button.
![Import](https://github.com/os2dagsorden/os2dagsorden-2.0/blob/master/images/os2dagsorden-2.0_os2web_import.png)
* Confirm running in the next screen.

Check if new content added in http://dagsorden.eu/admin/content

#### Let`s start working with eDoc.
Now we need to set Acadre deactivated, eDoc activated.

Go to the modules configurating page in section OS2Web - ESDH  unset "OS2Web Acadre ESDH meeting reimport" and activate "OS2Web eDoc ESDH System"
![Edoc 1](https://github.com/os2dagsorden/os2dagsorden-2.0/blob/master/images/os2dagsorden-2.0_os2web_edoc11.png)

The save configuration.

Copy files from your local repository to public://edoc

To setup  meeting import from XML file go to OS2 Web setup. In "Meeting import" section set
Path to eDoc publish folder: public://edoc

In "Approved committees" paste committees name approved for publishing (comma separated list).
Note: committees names you can find in the XML files located in the

     /var/www/dagsorden.eu/public_html/sites/default/files/edoc/04-04-2013 13.30.00/Dagsorden/21-03-2013 17.30.37/

(I think the correct path is /var/www/dagsorden.eu/public_html/sites/default/files/edoc/04-04-2013 13.30.00/eDocAgendaPublishing.xml)

(And I think the correct Committee is "Sunheads- og Forebyggelsesudvalget")

folder. Try to find: "... <Committee>Internationalt Udvalg</Committee> ..." string in the file. Name is Internationalt Udvalg.
![edoc 2](https://github.com/os2dagsorden/os2dagsorden-2.0/blob/master/images/os2dagsorden-2.0_os2web_edoc12.png)
_Note: some kind of eDoc committees need to use "Source of bullet content" set to Use PDF._
![Edoc 3](https://github.com/os2dagsorden/os2dagsorden-2.0/blob/master/images/os2dagsorden-2.0_os2web_edoc13.png)
Save configuration.


Next go to configutation OS2 Web setup ESDH status tab. Press "Run import" button.

After import complete, run "drush cron" command in terminal to generate HTML files from pdf files.

## OS2Dagsorden settings 
Go to the Configuration In the section "OS2dagsorden Setup" select OS2dagsorden Settings

**Body text size**: body text font size in px
**Titles text size**: titles font size in px
**Clear cache after import settings**:  active/deactivate clear cahce after importing meetings
**Cron job frequencies settings**: frequencies for acadre import and pdf to html conversion cron jobs
**Help-button texts** – various help texts

#### Frontpage layout settings set
![Frontpage](https://github.com/os2dagsorden/os2dagsorden-2.0/blob/master/images/frontpage.png)

**Collapse/expand menu**:  decides whether a side menu expanded/collapsed.
**Collapse/expand menu touch devices**: decides whether a side menu expanded/collapsed for touch devices (tabels, phone etc).
**Hide side menu on those pages (touch)**: List the pages where the side menu will be hidden by default
**Show/Hide search block title**: decides whether a search block title show/hide.

#### Latest 8 meetings/upcoming meetings settings set
Switch between all/my committees meetings: decides whether the front page view will show 8 latest meeting from all committees or only from user committees

Checkboxes which decides:

* whether a meeting title is visible on latest 8 meetings/upcoming meetings view.
* whether a meeting committee is visible on latest 8 meetings/upcoming meetings view.
* whether a meeting location is visible on latest 8 meetings/upcoming meetings view.
* whether a closed indicator will be shown next to meeting if meeting has at least one bullet that is closed

**Meeting title length**: specify how many characters the "møde column" should crop the text at.

**Meeting location length**:  specify how many characters the location column should crop the text at.

#### General meeting import settings set
**Participants delimeter sign**:  sign with which the participants of the meeting will be separated.

**Send notification of committees**: Comma-separated list of committees changing status of which should send an email notification.

**Meeting notification email text** : the email body, which would be send to users interested in meeting publishing

**Meeting should be not older than**: If meeting is not older than the set amount of day, notification is sent. Otherwise notification process is skipped

**Add prefix to Bilag/Sag bullet point attachments**: decides whether the will be added a prefix to Bilag or Case bullet point attachment on import.

**Political committees**: Comma-separated list of committees meetings of which should be tagged as POLITICAL during the import.

**Organisational committees**: Comma-separated list of committees meetings of which should be tagged as ORGANISATIONAL during the import.

**Filtered HTML tags lists**: Comma-separated list of html tags that want to filter out

**Striped HTML tags lists**: Comma-separated list of html tags that want to strip.

**Replace multiple &nbsp; tags with**: Tag what should be put into the document instead of multiple &nbsp; tags

**Link (a href) limit**:  Specify a max limit in chars, which a link can have. If the link has more than specified, then link text is trimmed and ... is added.

#### Meeting search view settings set
Checkboxes which decides:

* whether a meeting committee is visible on meeting search view.
* whether a meeting location is visible on meeting search view.
* whether a meeting status is visible on meeting search view.
* whether the additional agenda meeting (tillaæegsdagsorden) will be included into the search results, when keyword is empty. If keyword is not empty additional agenda meeting will be included disregarding of this setting.
* whether a closed indicator will be shown next to meeting if meeting has at least one bullet that is closed
** Search start date**: sets the default search start date for meeting search

**Search end date**:  sets the default search end date for meeting search

#### Meeting in unpublished state notification

Sets up subject and  text  of notification  emails which sends when meetings are imported as unpublished

#### Meeting view calendar settings

Decides whether a committee short name will used instead of meeting name in the calendar view

#### Meeting view layout 
**Expand all bullets on agenda page load**:  decides whether all bullet points will be expanded on page load

**Expand all attachments on bullet point open**:  decides whether all attachments will be expanded on bullet point open

**Expand Bilag/ Sag**: decides whether a certain type of bullet point attachment will be expanded (activated) when functionality "Expand whole bullet point" is executed.

**Massive expand/collapse button**: decides whether massive expand/collapse button will be shown on meeting views.

Checkboxes which decides:

* whether all bilags grouped under Bilag bullet point
* whether all Cases/Sager grouped under Cases bullet point
* whether case nr will be shown next to the bullet title
* Meeting view settings
* Checkboxes which decides:

* whether a meeting committee is visible on meeting view.
* whether a meeting end date is visible on meeting view.
* whether a meeting type field is visible on meeting view.
* whether a samlet dokument link is visible on meeting view.
* whether a list of cancelled participants is visible on meeting view
* whether a print button is visible on each bullet point on meeting view.
* whether a send to friend button is visible on each bullet point on meeting view.
* whether a comments field is visible on meeting view.
* whether a closed bullet point content will shown the same way as open bullet point - directly on the meeting view.
* whether a bullet point attachment converted from PDF to HTML is going to be shown in the application. Can be useful to disable display if users are known to used old browser versions (>IE8).
* whether in some places a short version (abbreviation) of the meeting will be used instead of the full title
* whether bullet point "Afgøres i" will be shown

**Sager group title**: Title for  group of Cases/Sager

**Group closed bullet points as a separate block**: decides whether closed bullet points will be grouped separately as a additional block called "Lukket dagsorden", or put inline together the rest of the bullet points.

**List of committees which agenda is completely hidden to those without the rights**: Comma-separated list of committees ID which agenda and the summary (samlet dokument) is hidden to those without the rights

**Choose the page orientation of the generated PDF**: decides whether meetimg committee and date will be shown in bullet point title in PDF

### Political/organizational category settings
**Show meeting categories**: decides whether a meeting title in the calendar view will be prefixed with the meeting category ([P]olitical/[O]rganization)

**Default value for user meeting category**:  Set default value for user meeting category.

### Sidepane menu layout
This decides committee will update the meeting link in Budget menu link in the side panel

### Speaker paper settings
Sharing speaker papers: decides whether speaker paper can be shared

Speaker paper sharing notification email subject and body:  The email template, which would be send to user with which the speaker paper has been shared

## Terminology settings
Translations for buttons, block etc.

## Quick quide pdf file
Upload user guide file

## GIT-flow 
Repository https://github.com/os2dagsorden/os2dagsorden-2.0

For each Sprint is created separate branch. Commites for all tasks in this sprint goes into this branch. After approvement branch merged into master

HOTFIXes go directly into master branch