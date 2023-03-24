<div lang="nb">

## Forklaring
Formatet på alle testene er slik: en overskrift med test stringen som skal leses. Så en liste med akseptable måter det kan leses opp på skrevet kun med ord og staving skrevet fonetisk ingen symboler. De beste lesningene kommer først, eventuelle varianter som fungerer til nød kommer til sist i listen prefikset med "OK".
Hvis det er to helt likeværdige lesninger er de skrevet på samme linje adskilt med vertikal strek, elementer som som kan droppes er i parentes. Noen ikke standard ord som f.eks. fonetisk lesning av forkortelser er skrevet mellom skråstreker, primært bruker jeg bare norsk rettskrivning med kolon for å antyde lang vokal eller lang konsonant.
Alle andre måter å lese det på som er _vesentlig_ annerledes enn eksemplene i listen bør regnes som en bug.

(Ord som er ønskelig å leses som ett ord er skevet som ett ord eller med bindestrek for å gjøre det mer leslig.)


Etter listen kan det være eksempler av dårlige lesninger som jeg har funnet i TalkBack (forkortet TB) og VoiceOver (forkortet VO) skrevet som blokksitat. Med eventuelle kommentarer nedenfor hvert blokksitat.



## Valuta

### 5 kr

 - fem kroner

TB:

> fem norske kroner

"kr" er en forkortelse for kroner som brukes bla. Norge, Danmark og Sverige. Denne lesningen ville vært helt korrekt for "NOK".


### kr 5,50

 - fem kroner og femti øre
 - kroner fem (komma) femti
 
TB:

> kå err fem og-en-halv

Den etter min mening litt gammelmodige skrivemåten med kr før beløpet bør helst leses som om kroner kommer etter beløpet siden det er slik alle normalt uttaler det på norsk.  Det er også ok å lese "kroner" før beløpet, men da _må_ det leses som et desimaltall; med eller uten uttalt komma; å uttale det som "kroner fem og femti øre" høres veldig merkelig ut.

### 1 564,90 kr

 - (ett)tusen fem-hundre-og-sekstifire kroner og nitti øre
 - (ett)tusen fem-hundre-og-sekstifire komma nitti kroner
 - OK: (ett)tusen fem-hundre-og-sekstifire komma ni null kroner

I 1000 og 100 bør enten uttales med "ett" foran eller med ekstra trykk og lengde på ordet tusen slik at det er utvetydig.

TB: 

> ett-tusen fem-hundre-og-sekstifire **norske** kroner og nitti øre


### 12,50 NOK

 - tolv norske kroner og femti øre
 - tolv komma femti norske kroner
 - OK: tolv komma femti enn o kå | tolv komma femti /no:k/

Hvis NOK leses som et ord (altså ikke staves eller lest som "norske kroner"), må den ha lang o. Hvis det leses som /nok/ eller /nåk/ kan det forveksles med ordet "nok" og høres veldig rart ut.


### 12,50 NOK

 - tolv norske kroner og femti øre
 - tolv komma femti norske kroner
 - OK: tolv komma femti /no:k/
 - OK: tolv komma femti enn o kå

### 16,20 SEK

 - seisten svenske kroner og tjue øre | seksten svenske kroner og tyve øre
 - seisten komma tjue /se:k/
 - seisten komma tjue ess e kå

VO: 
> seisten komma tjue *sekunder*

Virker ikke som om VO bryr seg om upper eller lower case og ser derfor ikke forskjell på SEK (svenske kroner) og sek (sekunder).

### $100

 - hundre dollar
 - OK: dollar hundre

TB:

> ett hundre amerikanske dollar

Igjen dollar brukes i flere land enn USA, dette ville vært en god lesning av "USD 100" eller "100 USD"

### 100$

 - hundre dollar

### $2.50

 - to dollar (og) femti sent
 - to (komma) femti dollar
 - OK: dollar to (komma) femti

> dollar **ti på tre**

Dette er en ganske merkelig lesning, pussig nok leser den her dollar tegnet bare som "dollar" som er riktig, men så mistolker den 2.50 som et klokkeslett istedenfor valuta. Det er jo bra at den forstår det litt nonstandard klokkeslett formatet med punktum, men når det kommer etter et dollar tegn burde jo konteksten ganske tydelig antyde at det ikke er et klokkeslett. 

### $2,50

 - to dollar (og) femti sent
 - to (komma) femti dollar
 - OK: dollar to (komma) femti

### USD 2,30 og USD 2.30 
 - to amerikanske dollar (og) tretti sent
 - to (komma) tretti amerikanske dollar
 - OK: to (komma) tretti u ess de 

### 2.30 USD og 2,30 USD

 - to amerikanske dollar (og) tretti sent
 - to (komma) tretti amerikanske dollar
 - OK: to (komma) tretti u ess de 
 - OK: u ess de to (komma) tretti 


## ISO 8601 datoformat

### 2020-01-01

 - første januar tjue tjue
 - første januar to tusen og tjue
 - første i første tjue tjue
 - OK: to tusen og tjue null-en null-en

TB:

> to-null to-null-nul en-null-en

Det er ikke bare skuffende at bokmålsmotoren ikke forstår ISO 8601 datoformatet og ikke leser det som en dato, men at den også fullstendig ignorerer bindestrekene og leser siffer for siffer "gruppert" (anntydet gruppering med tonefall og rytme) helt vilkårlig så det egentlig høres ut som om den leser dette "20 200 101" som om det er en kode eller telefonnumer. 

### 2020-12-24

 - tjuefjerde desember tjue tjue
 - tjuefjerde desember to tusen og tjue
 - tjuefjerde i tolvte tjue tjue
 - OK: to tusen og tjue tolv tjuefire

TB: leser også dette som et telefonnummer med 

### 2023-03-24T09:00   

(isodato og tid uten tidssone, skal antas å være lokal tid)

Samme dato som ovenfor pluss:
 - klokka null ni (nullnull) (lokal tid)
 - klokka ni (om morgenen) (lokal tid)


### 2023-03-24T09:00:12+00:00

(isodato og tid med 0 offset fra UTC. Bør leses som UTC eller zulu-tid)

Samme dato og tid som ovenfor pluss:
 - u te se | universell tid
 - zulutid
 - OK: ge em te | greenich mean time

### 2023-03-24T09:00:12Z

### 20230324T090012Z

(Ingen bruker disse superkompakte formatene i praksis, så jeg bryr meg ikke om denne leses opp som en slags kode)

## RFC 3339 og lignende pseudo-ISO-format

Dette er i praksis slik de fleste skriver datoer med klokkeslett i mer ISO-aktig format:

### 2023-03-24 09:00

### 2023-03-24 kl. 09:00

## Klokkeslett og dato, vanlig norsk skrivemåte

### den 5. juni 2014

 - den femte juni tjue fjorten
 - den femte juni to-tusen (og) fjorten

### 5. juni 2014

 - femte juni tjue fjorten
 - femte juni to-tusen (og) fjorten

### 5.6.2014 | 05.06.2014

 - femte juni tjue fjorten
 - femte i sjette tjue fjorten
 - femte juni to-tusen (og) fjorten
 - femte i sjette to-tusen (og) fjorten


### 5.6.14 | 05.06.14

Selv om disse to er eksempler på ok norsk skrivemåte i følge språkrådet, så bryr jeg meg ikke om den leser dette opps kun som tall, siden dette uansett er en tvetydig skrivemåte.
Det ville vært morsomt om noen skjermlesere gjetter at det er 1914 siden det tross alt var mest på 1900 tallet vi fortsatt drev å prøvde å spare papir eller lagringsplass på å droppe århundre.


### den 5. juni 2014 kl. 02:00

### i morgen kl. 15:45

### kl. 22:23

### mandag 02:00

### onsdag 03:20

</div>