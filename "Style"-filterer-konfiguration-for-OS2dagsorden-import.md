Under mødeimport bliver følgende ændringer lavet i HTML

1. `<img>` tags bliver fjernet, hvis filen ikke er på serveren
2. Alle `<a name=Acadre>` tags bliver fjernet
3. Alle tomme `<p></p>` tags bliver erstattet med `<br/>` 
4. Alle tomme `<span>` og `<a>` tags bliver fjernet (ved f.eks Acadre import)
5. Alle `<p>` og `<span>` som ikke indeholder andet end et "non-breaking space" (`&nbsp;`) bliver erstattet med `<br/>` 
6. Alle `<font>`, `<i>` og `<u>` fjernes (Selve tagget bliver fjernet, mens selve indholdet bliver beholdt)

Der kan desuden sættes specifikke indstillinger for styling/formatering af HTML.

* `<img>` Bruges til at definere et billede i HTML
* `<a name=Acadre>` Bliver i den her sammenhæng brugt som et link da `<a>`tags betyder "Anchor" eller på almindelig dansk et "link"
* `<p></p>` Bruges til at definere at noget tekst er en "paragraph" eller en sætning, derfor ser man i nogen tilfælde at tomme `<p></p>` tags bruges til at lave mellemrum, da det bliver vist som en tom linje.
* `<span>` Bruges til at kunne lave ændringer på specifikke dele af tekst, f.eks inden i et andet tag
* `<font>`, `<i>` og `<u>` Bruges til at ændre på tekstens stil, dvs. om noget er kursivt, understreget eller bruger en helt anden skrifttype


## Brugerdefinerede indstillinger for styling/formatering af HTML under møde import

Gå til indstillingerne i sektionen "OS2dagsorden Setup" og vælg 'OS2dagsorden Settings' og find feltet "******General meeting import settings******". 
Her kan der laves specifikke indstillinger

![General meeting import settings](https://github.com/OS2dagsorden/os2dagsorden-2.0/blob/master/images/OS2Dagsorden%20style%20filters/os2dagsorden-2.0_style_filters.png)

### Fjernelse af tags fra HTML

Hvis du skal fjerne specifikke tags fra HTML under importen, skal de skrives i feltet "Stripped HTML tags lists”, som set på billedet.

![Striped HTML tags](https://github.com/OS2dagsorden/os2dagsorden-2.0/blob/master/images/OS2Dagsorden%20style%20filters/os2dagsorden-2.0_style_filters_striped_tags.png)

### Fjernelse af style attributten fra HTML tag 
Hvis der skal fjernes noget inline styling fra HTML tags (attributten "style" i selve tagget), skal disse indtastes i feltet "Filtered HTML tags lists”.

![Filter HTML tags](https://github.com/OS2dagsorden/os2dagsorden-2.0/blob/master/images/OS2Dagsorden%20style%20filters/os2dagsorden-2.0_style_filters_filtered_tags.png)

### Erstatning af flere `&nbsp;` tags i HTML
Hvis der er flere `&nbsp;` tags, som skal erstattes med et andet tag, skal dette tag sættes ind i feltet “Replace multiple `&nbsp;` tags with”. Eksempelvis vil nedenstående `<p> example&nbsp;&nbsp;&nbsp;&nbspformat</p>` blive erstattet med `<p> example&nbsp;format</p>`

![Multiple spaces](https://github.com/OS2dagsorden/os2dagsorden-2.0/blob/master/images/OS2Dagsorden%20style%20filters/os2dagsorden-2.0_style_multipy_spaces.png)

### Begrænsning af linktekst længde 
Hvis der skal sættes en øvre grænse for, hvor langt en linktekst må være, skal der specificeres et maksimalt antal tegn, der må være i et link (a href). Alle tegn over denne grænse bliver erstattet med "..."
![Multiple spaces](https://github.com/OS2dagsorden/os2dagsorden-2.0/blob/master/images/OS2Dagsorden%20style%20filters/os2dagsorden-2.0_link_limit.png)


