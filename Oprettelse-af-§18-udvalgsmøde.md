Agenda

# Tilføjelse af rettigheder til at oprette møder manuelt

For at oprette møder manuelt skal brugeren have følgende rolle:

- Administrator++ (rettigheder til al konfiguration og alle settings)

Dette kan gøres ved at åbne bruger redigering, f.eks https://svendborg.dagsorden.eu/user/9/simple_edit og vælge rollen:
![](https://raw.githubusercontent.com/OS2dagsorden/os2dagsorden-2.0/master/images/OS2Dagsorden%20External%20committee%20meetings/right_granting.png)

brugeren ny_test_bruger har nu rollen.

# Tilføjelse af rettigheder til at oprette møder manuelt for eksterne udvalg
Hvis et udvalg er af typen "External", så skal en bruger desuden tilføjes til udvalgets "admin liste"

Dette kan gøres på udvalgets redigeringsside, f.eks https://svendborg.dagsorden.eu/taxonomy/term/16/edit:

![](https://raw.githubusercontent.com/OS2dagsorden/os2dagsorden-2.0/master/images/OS2Dagsorden%20External%20committee%20meetings/committee_admin_adding.png)

# Adding / editing the meeting
# Oprettelse/redigering af møder
Efter rettigheder er blevet givet, kan møder oprettes på følgende URL:
https://svendborg.dagsorden.eu/agenda/meeting
eller ved at følge hovedmenuen: Indstillinger -> Manuel oprettelse af møder

![](https://raw.githubusercontent.com/OS2dagsorden/os2dagsorden-2.0/master/images/OS2Dagsorden%20External%20committee%20meetings/manual_meeting_creation.png)

## Forklaring af felter:
* Title - Mødets titel
* Status - Mødets type, f.eks Dagsorden/Referat
* Mødets farve kode - Bruges ikke mere
* Start dato - Mødets startdato 
* Slut dato - Mødets slutdato
* Lokation - Mødets fysiske lokation (med reference til Location taksonomi)
* Udvalg - Mødets udvalg (reference til Committee taksonomi)
* Beskrivelse (Åben) - Åben version af mødets dokument, er tilgængelig for alle der har adgang til at se mødet 
* Beskrivelse (Lukket) - Lukket version af mødets dokument, tilgængelig for brugere der har adgang til "lukket møde" indhold 
* Interne deltagere - Normale deltagere
* Eksterne deltagere - Deltagere der, når mødet gemmes, automatisk får rollen "os2dagsorden limited" hvilket kun giver adgang til det møde de er deltager på 
* Usynlig - (Kombineret med andre deltagere, både interne og eksterne) Brugere her vil ikke være synlig i deltagerlisten

## Adding meeting content
In order to add the meeting content click on 'Gem og tilføj punkter' below the meeting form:

![](https://raw.githubusercontent.com/OS2dagsorden/os2dagsorden-2.0/master/images/OS2Dagsorden%20External%20committee%20meetings/bp_creation.png)

In order to add bullet point attachment click on 'Gem og tilføj bilag' below the bullet point form:

![](https://raw.githubusercontent.com/OS2dagsorden/os2dagsorden-2.0/master/images/OS2Dagsorden%20External%20committee%20meetings/bpa_creation.png)

add text or attachment file. **NB!** You can only either text or attachment visible at a time.

Follow the buttons the get back to the meeting and save it.

# How to make sure the meeting content is deleted after 14 days so that only the meeting metadata is visible
If the meeting is created for the committee that is "External", then the agenda is only visible to those that are participants of the meeting, or committee admins.

At the same time, the agenda **is not** visible to the internal/external participants if the days before meeting start is higher than the value in settings, https://svendborg.dagsorden.eu/admin/config/os2dagsorden/settings:

![](https://raw.githubusercontent.com/OS2dagsorden/os2dagsorden-2.0/master/images/OS2Dagsorden%20External%20committee%20meetings/external_committee_timeperiod_settings.png)

This means that the meeting content will only become available from 13th day before meeting start date.

There is no automatic deletion of the content of a meeting, however that can be achieved in a manual way, by clicking 'Anonymiser' on the top of the meeting overview page.

![](https://raw.githubusercontent.com/OS2dagsorden/os2dagsorden-2.0/master/images/OS2Dagsorden%20External%20committee%20meetings/anonymize_function.png)

# How to test that all is "secure and can not be accessed by others"

## Meeting for external committee, in 30 days from today
* Use committee admin (ny_test_bruger uid: 9) to create a meeting of external committee, that is 30 days from today
* Add participant
* Add some content

![](https://raw.githubusercontent.com/OS2dagsorden/os2dagsorden-2.0/master/images/OS2Dagsorden%20External%20committee%20meetings/meeting_external_30d.png)

* meeting created: https://svendborg.dagsorden.eu/meeting/5783
* **Participant** skifter(uid: 81), can only see meeting's metadata (no content)
* **Non-participant** kim (uid: 82), can only see meeting's metadata (no content) 

## Meeting for external committee, in 10 days from today
* Use committee admin (ny_test_bruger uid: 9) to create a meeting of external committee, that is 10 days from today
* Add participant
* Add some content

![](https://raw.githubusercontent.com/OS2dagsorden/os2dagsorden-2.0/master/images/OS2Dagsorden%20External%20committee%20meetings/meeting_external_10d.png)

* meeting created: https://svendborg.dagsorden.eu/meeting/5788
* **Participant** skifter(uid: 81), can see meeting's content
* **Non-participant** kim (uid: 82), can only see meeting's metadata (no content) 

## Meeting for external committee, in 5 days from today, anonymised
* Use committee admin (ny_test_bruger uid: 9) to create a meeting of external committee, that is 5 days from today:
* Add participant
* Add some content

![](https://raw.githubusercontent.com/OS2dagsorden/os2dagsorden-2.0/master/images/OS2Dagsorden%20External%20committee%20meetings/meeting_external_5d.png)

* meeting created: https://svendborg.dagsorden.eu/meeting/5791
* **Participant** skifter(uid: 81), can see meeting's content
* **Non-participant** kim (uid: 82), can only see meeting's metadata (no content) 
* Click Anonymiser
* **Participant** skifter(uid: 81), can only see meeting's metadata (content removed) 
* **Non-participant** kim (uid: 82), can only see meeting's metadata (content removed) 