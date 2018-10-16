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

## Tilføjelse af indhold på møder
For at tilføje indhold til møder skal der trykkes på'Gem og tilføj punkter' under mødeformularen:

![](https://raw.githubusercontent.com/OS2dagsorden/os2dagsorden-2.0/master/images/OS2Dagsorden%20External%20committee%20meetings/bp_creation.png)

For at tilføje punkter og bilag skal der klikkes på 'Gem og tilføj bilag' under punkt formularen:
![](https://raw.githubusercontent.com/OS2dagsorden/os2dagsorden-2.0/master/images/OS2Dagsorden%20External%20committee%20meetings/bpa_creation.png)

Tilføj tekst eller tilføj en fil. **NB!** Der kan kun ses enten tekst eller bilag på et givent tidspunkt, ikke begge dele.
Follow the buttons the get back to the meeting and save it.

# Sådan sikres det at mødeindhold slettes efter 14 dage så det kun er mødets metadata der vises.
Hvis et møde er oprettet for et udvalg som er "Eksternt" vil mødet kun være synligt for de deltagere som er del af mødet eller er udvalgsadministratorer.

På samme tid vil mødet **ikke** være synlige for hverken interne/eksterne deltagere hvis dage før mødestart er højere end værdien sat i indstillingerne sat f.eks her: https://svendborg.dagsorden.eu/admin/config/os2dagsorden/settings:

![](https://raw.githubusercontent.com/OS2dagsorden/os2dagsorden-2.0/master/images/OS2Dagsorden%20External%20committee%20meetings/external_committee_timeperiod_settings.png)

Dette billede betyder at mødets indhold kun vil blive synligt fra den 13 dag inden mødets startdato.
Der er ikke nogen form for automatiseret sletning af manuelt tilføjet indhold, det kan gøres ved at trykke på "Anonymiser" i toppen af mødets oversigtsside.

![](https://raw.githubusercontent.com/OS2dagsorden/os2dagsorden-2.0/master/images/OS2Dagsorden%20External%20committee%20meetings/anonymize_function.png)

# Hvordan det testes at alt indhold er sikkert, og ikke kan tilgås af uvedkommende
## Møde i eksternt udvalg om 30 dage fra nu
* Brug udvalgsadmin (ny_test_bruger uid: 9) til at oprette et møde i det eksterne udvalg, som ligger 30 dage fra dags dato.
* Tilføj deltager
* Tilføj indhold

![](https://raw.githubusercontent.com/OS2dagsorden/os2dagsorden-2.0/master/images/OS2Dagsorden%20External%20committee%20meetings/meeting_external_30d.png)

* Møde oprettet: https://svendborg.dagsorden.eu/meeting/5783
* **Deltager** skifter(uid: 81), kan kun se mødets metadata (intet indhold)
* **Ikke-deltager** kim (uid: 82), kan kun se mødets metadata (intet indhold)

## Møde for eksternt udvalg, 10 dage fra dags dato 
* Brug udvalgsadmin (ny_test_bruger uid: 9) til at oprette et møde i det eksterne udvalg, som ligger 10 dage fra dags dato.
* Tilføj deltager
* Tilføj indhold

![](https://raw.githubusercontent.com/OS2dagsorden/os2dagsorden-2.0/master/images/OS2Dagsorden%20External%20committee%20meetings/meeting_external_10d.png)

* Møde oprettet: https://svendborg.dagsorden.eu/meeting/5788
* **Deltager** skifter(uid: 81), kan se mødets indhold
* **Ikke-deltager** kim (uid: 82), kan kun se mødets metadata (intet indhold)

## Møde for eksternt udvalg, 5 dage fra dags dato som er anonymiseret
* Brug udvalgsadmin (ny_test_bruger uid: 9) til at oprette et møde i det eksterne udvalg, som ligger 5 dage fra dags dato.
* Tilføj deltager
* Tilføj indhold

![](https://raw.githubusercontent.com/OS2dagsorden/os2dagsorden-2.0/master/images/OS2Dagsorden%20External%20committee%20meetings/meeting_external_5d.png)

* Møde oprettet: https://svendborg.dagsorden.eu/meeting/5791
* **Deltager** skifter(uid: 81), kan se mødets indhold
* **Ikke-deltager** kim (uid: 82), kan kun se mødets metadata (intet indhold)
* Klik på Anonymiser
* **Deltager** skifter(uid: 81), kan kun se mødets metadata (indhold fjernet)
* **Ikke-deltager** kim (uid: 82), kan kun se mødets metadata (indhold fjernet)