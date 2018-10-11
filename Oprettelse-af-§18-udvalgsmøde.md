Agenda

# How to give rights for creating a meeting manually

For creating the meeting for a user must have the following role:

- Administrator++ (rettigheder til al konfiguration og alle settings)

that can be done by opening user edit page, e.g. https://svendborg.dagsorden.eu/user/9/simple_edit and selecting the role:

![](https://raw.githubusercontent.com/OS2dagsorden/os2dagsorden-2.0/master/images/OS2Dagsorden%20External%20committee%20meetings/right_granting.png)

user ny_test_bruger now has the role.

# How to give rights to a committee to create meetings manually
If a specific committee is of type "External", then in order to add a meeting to that committee a user must also be added to committees admin list (in addition to having Administrator++ role).

This can be done on the committee edit page, e.g. https://svendborg.dagsorden.eu/taxonomy/term/16/edit:

![](https://raw.githubusercontent.com/OS2dagsorden/os2dagsorden-2.0/master/images/OS2Dagsorden%20External%20committee%20meetings/committee_admin_adding.png)

# Adding / editing the meeting
After the rights have been given, the meeting can be created using the following URL: https://svendborg.dagsorden.eu/agenda/meeting
or by following the main menu: Indstillinger -> Manuel oprettelse af møder

![](https://raw.githubusercontent.com/OS2dagsorden/os2dagsorden-2.0/master/images/OS2Dagsorden%20External%20committee%20meetings/manual_meeting_creation.png)

## Fields explained:
* Title - title of the meeting
* Status - the type of the meetings agenda
* Mødets farve kode - obsolete, not used anymore
* Start dato - start date of the meeting 
* Slut dato - end date of the meeting
* Lokation - location of the meeting (reference to Location taxonomy)
* Udvalg - committee of the meeting (reference to Committee taxonomy)
* Beskrivelse (Åben) - open version of the agenda document, available to everyone that has access to the meeting
* Beskrivelse (Lukket) - closed version of the agenda document, available to everyone that has access to closed meeting content
* Interne deltagere - normal participants
* Eksterne deltagere - the participants, which on meeting save are automatically getting role os2dagsorden limited (this role ensures that user ONLY has the access to the meetings he is member of)
* Usynlig - (combined with others Internal/External participants). The user is not visible in the meeting participant's list.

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