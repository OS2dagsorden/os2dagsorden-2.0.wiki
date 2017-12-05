## Indholdsfortegnelse

[Indstillinger for layout på forsiden](#indstillinger-for-layout-på-forsiden)

[Sidste 8/Kommende møder indstillinger](#sidste-8kommende-m%C3%B8der-indstillinger)

[Generelle mødeimport indstillinger](#generelle-m%C3%B8deimport-indstillinger)

[Indstillinger for visning af mødesøgning](#indstillinger-for-visning-af-m%C3%B8des%C3%B8gning)

[Indstillinger for notifikation ved møder publiceret i afpubliceret tilstand](#indstillinger-for-notifikation-ved-m%C3%B8der-publiceret-i-afpubliceret-tilstand)

[Indstillinger for kalendervisning på mødevisningen](#indstillinger-for-kalendervisning-p%C3%A5-m%C3%B8devisningen)

[Indstillinger for layout på Mødevisning](#indstillinger-for-layout-p%C3%A5-m%C3%B8devisning)

[Indstillinger for Politisk/Organisatoriske kategorier](#indstillinger-for-politiskorganisatoriske-kategorier)

[Indstillinger for layout på sidemenu](#indstillinger-for-layout-p%C3%A5-sidemenu)

[Indstillinger for talepapir](#indstillinger-for-talepapir)

[Indstillinger for notifikation omkring delt talepapir](#indstillinger-for-notifikation-omkring-delt-talepapir)

[Indstillinger for terminologi](#indstillinger-for-terminologi)

[Quick guide PDF fil](#quick-guide-pdf-fil)

[]()

Du kan finde indstillinger for OS2dagsorden i sektionen "OS2dagsorden Setup"

## Indstillinger for Body text størrelse 
Her er det muligt at sætte / ændre skriftstørelsen for den almindelige tekst visning. 

> Dette er typisk en setting der laves under installation og derefter forbliver konstant. 
***

## Indstillinger for cache rydning efter import (bør ikke ændres efter installation)
Her har man mulighed for at bestemme om caching skal gendannes efter import af møder. Så alle, med sikkerhed ser det nyeste indhold.

> Dette er typisk en setting der laves under installation og derefter forbliver konstant. 
***

## Indstillinger for cronjob kørsel 
Her er det muligt at bestemme hvor ofte de forskellige imports og konverteringer køres. Det kan være fra hvert 15. minut til 10 timer. 

At sætte jobbet til at køre hvert 5 minut vil ofte ikke ændre noget idet selve serveren kun udfører jobs hvert 15 minut. Dette kan dog ændres på serveren, men kan medføre at flere imports kører i parallel. Hvilket kan give problemer. 

> Dette er typisk en setting der laves under installation og derefter forbliver konstant. 
***

## Indstillinger for PDF konvertering 
Denne setting laves normalt under installationen, men vil man f.eks undgå at excel filer konverteres så skal man fjerne filtyperne for disse. Herefter vil de ikke længere blive konvertere. Har man modsat behovet for at få konverteret Outlook email filer skal man tilføje endelsen "msg". 
![PDF converter settings](https://github.com/OS2dagsorden/OS2dagsorden-2.0/blob/master/images/pdfconverter_settings.jpg)

**Type of files to be converted when importing**: En kommasepareret liste over filtyper der skal konverteres 

**Directory to send the files for converting**: Sti til den mappe hvor filerne som skal konverteres ligger, vær sikker på at den mappe findes, hvis ikke skal den oprettes.

> Dette er typisk en setting der laves under installation og derefter forbliver konstant. 
***

## Indstillinger for forside layout
Denne sektion giver mulighed for at ændre lidt på hvordan side menuen reagerer, hvilke sider den vises på, samt om titlen på søgeblokken vises.
![Frontpage](https://github.com/os2dagsorden/os2dagsorden-2.0/blob/master/images/frontpage.png)

* **Udvid/Klapsammen på menu**:  Bestemmer hvorvidt sidemenuen er foldet ind/ud som standard.
* **Udvid/Fold sammen på touch enheder**: Bestemmer hvorvidt sidemenuen er foldet ind/ud for mobilenheder.
* **Gem følgende sider på touch enheder**: Liste over sider hvor sidemenuen bliver skjult.
* **Vis/skjul titlen på søgeblokken**: Bestemmer hvorvidt søgeblokkens titel bliver vist eller ej.
* ***

## Hjælpe-knap tekster
Her er det muligt at ændre i de hjælpe tekster man kan finde rundt om i OS2dagsorden. Der kan kun bruges almindelig tekst. Ikke HTML, links m.m.
***

## Sidste 8/Kommende møder indstillinger
Skift mellem alle/mine udvalg bestemmer hvorvidt forsiden viser møder fra alle udvalg, eller kun brugerens egne udvalg.

![](https://github.com/OS2dagsorden/os2dagsorden-2.0/blob/master/images/SIDSTE%208%20M%C3%98DER:KOMMENDE%20M%C3%98DER.png)

Tjekbokse hvor man vælger:

* Hvorvidt et mødes titel vises i sidste 8 eller kommende møder visningen.
* Hvorvidt et mødes udvalg er synligt på forsidevisningen.
* Hvorvidt et mødes Lokation er synligt på forsidevisningen.
* Hvorvidt der vises en "Lukket" indikator ud for møder med mindst et lukket punkt.

**Meeting title length**: Bestemmer hvor mange tegn "møde" titlen må have før det bliver beskåret.

**Meeting location length**: Bestemmer hvor mange tegn "lokation" teksten må have før det bliver beskåret.
***

## Generelle mødeimport indstillinger

![](https://github.com/OS2dagsorden/os2dagsorden-2.0/blob/master/images/INDSTILLINGER%20FOR%20M%C3%98DEIMPORT.png)

**Participants delimeter sign**:  Hvilket tegn som bruges til at separere deltagere på mødevisningen. Indsætter man `<BR>` kommer der et linieskift. Indsætter man , bliver medlemmerne adskilt med comma. 

**Send notification of committees**: Kommasepareret liste over udvalg hvor der skal udsendes notifikationer pr. email.

**Meeting notification email text** : Den tekst der der skal sendes til brugere som har valgt at modtage notifikationer. 

**Meeting should be not older than**: Hvis et importeret møde er ældre end dette nummer, **i antal dage**, vil der ikke blive sendt en notifikation ud. 

**Add prefix to Bilag/Sag bullet point attachments**: Bestemmer hvorvidt der skal tilføjes et præfix til bilag eller sags punkter under importen.

**Political committees**: Kommasepareret liste over udvalg der skal markeres som POLITISK under mødeimport. 

**Organisational committees**: Kommasepareret liste over udvalg der skal markeres som ORGANISATORISK under mødeimport. 

**Filtered HTML tags lists**: Kommasepareret liste over HTML tags der skal sorteres fra når mødet vises.

**Striped HTML tags lists**: Kommasepareret liste over HTML tags der skal fjernes helt under import. 

**Replace multiple &nbsp; tags with**: Hvilket tag skal bruges i dokumenter istedet for, hvis der bliver brugt flere &nbsp; tags

**Link (a href) limit**: Bestemmer hvor mange tegn et link må være før der bliver indsat et (...)  
***

## Indstillinger for visning af mødesøgning 

![](https://github.com/OS2dagsorden/os2dagsorden-2.0/blob/master/images/INDSTILLINGER%20FOR%20M%C3%98DES%C3%98GNING.png)

Checkbokse som bestemmer følgende:

* Hvorvidt et mødes udvalg er synligt på mødesøgningen.
* Hvorvidt et mødes lokation er synligt på mødesøgningen.
* Hvorvidt et mødes status er synligt på mødesøgningen.
* Hvorvidt tillægsdagsordener skal inkluderes hvis der ikke søges direkte efter det
* Hvorvidt der skal vises en "lukket" indikator ved mødet, hvis det har mindst et lukket punkt.
** Search start date**: Bestemmer standard start dato for mødesøgningen.

**Search end date**:  Bestemmer standard slut dato for mødesøgningen.
***

## Indstillinger for publicering i kladetilstand (email teksten)

![](https://github.com/OS2dagsorden/os2dagsorden-2.0/blob/master/images/INDSTILLINGER%20FOR%20PUBLICERING%20I%20KLADDETILSTAND.png)

Indstillinger for emne og tekst for den notifikation der sendes ud når der er møder som importeres som afpubliceret.
***

## Indstillinger for kalendervisning på mødevisningen

![](https://github.com/OS2dagsorden/os2dagsorden-2.0/blob/master/images/INDSTILLINGER%20FOR%20KALENDERVISNING.png)

Bestemmer hvorvidt et udvalgs korte navn skal bruges istedet for alment navn i kalendervisningen
***

## Indstillinger for layout på Mødevisning 

![](https://github.com/OS2dagsorden/os2dagsorden-2.0/blob/master/images/M%C3%98DEVISNINGS%20LAYOUT.png)

**Expand all bullets on agenda page load**:  Bestemmer hvorvidt alle punkter skal foldes ud når siden indlæses

**Expand all attachments on bullet point open**:  Bestemmer hvorvidt alle bilag skal foldes ud når et punkt åbnes

**Expand Bilag/ Sag**: Bestemmer hvorvidt bestemte type bilag skal aktiveres når "Expand whole bullet point" er aktivt

**Massive expand/collapse button**: Bestemmer hvorvidt knappen der folder alle punkter ud vises på mødet.

Checkbokse som bestemmer følgende:

* Hvorvidt alle bilag bliver grupperet under et punkt som hedder "Bilag"
* Hvorvidt alle sage bliver grupperet under et punkt som hedder "Sager"
* Hvorvidt sagsnr. bliver vist ved siden af punktitlen
* Checkbokse som bestemmer:

* Hvorvidt et mødes udvalg er synligt på mødevisningen.
* Hvorvidt et mødes slut dato er synligt på mødevisningen.
* Hvorvidt et mødes type felt er synligt på mødevisningen.
* Hvorvidt et mødes samlet dokument er synligt på mødevisningen..
* Hvorvidt liste over deltagere som har meldt fra er synligt på mødevisningen.
* Hvorvidt en print knap er synlig ved hvert punkt på mødevisningen.
* Hvorvidt en send til en ven knap er synlig ved hvert punkt på mødevisningen.
* Hvorvidt et mødes kommentarfelt er synligt på mødevisningen.
* hvorvidt et lukket punkt vises på samme måde som et åbent punkt, direkte i mødevisningen.
* Hvorvidt bilag som bliver konverteret fra PDF til HTML bliver vist i applikationen. Dette er nyttigt til at deaktivere visning hvis der er nogle brugere som har en ældre browserversion. (<IE8)
* Hvorvidt der bruges forkortelser for mødet istedet for fuldt navn på forskellige steder.
* Hvorvidt punktet "Afgøres i" bliver vist.

**Sager group title**: Titel for en gruppe Sager

**Group closed bullet points as a separate block**: Bestemmer hvorvidt lukkede punkter på et møde bliver vist som en samlet gruppe i en blok markeret som "Lukket dagsorden", eller om de skal vises på samme måde som resten af punkterne.
**List of committees which agenda is completely hidden to those without the rights**: Kommasepareret liste over udvalg (Bestemt med ID) hvor dagsorden og samlet dokument er skjult for brugere uden tilladelse til at se dem.

_****Choose the page orientation of the generated PDF**: decides whether meetimg committee and date will be shown in bullet point title in PDF**_
***

## Indstillinger for PDF > HTML konvertering

> Dette er typisk en setting der laves under installation og derefter forbliver konstant. 
***

## Indstillinger for Politisk/Organisatoriske kategorier
![](https://github.com/OS2dagsorden/os2dagsorden-2.0/blob/master/images/INDSTILLINGER%20FOR%20POLITISKE:ORGANISATORISKE%20KATEGORIER.png)

**Show meeting categories**: Bestemmer hvorvidt titler på møder bliver præfixet med en kategori ([P]olitisk/[O]rganisatorisk) 

**Default value for user meeting category**:  Bestemmer standardværdien for mødekategori
***

## Position på sidefane pil
***

## Setting-fil
Download alle indstillinger til backup, eller overflytning fra test til produktion
***

## Indstillinger for layout på sidemenu 
Bestemmer layout for sidemenuen
***

## Indstillinger for talepapir
Bestemmer hvorvidt talepapirer kan deles og giver mulighed for at tilrette den email der udsendes til brugerne. 
***

## Indstillinger for terminologi / taxonomi (oversættelser)
Oversættelse for knapper, blokke osv.
***

## Titles text size 
titles skriftstørrelse px
***

## Quick guide PDF fil
Giver mulighed for at uploade en Quick Guide PDF
***
