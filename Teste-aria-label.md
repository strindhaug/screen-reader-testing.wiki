<div lang="nb">

# Aria-label testing

Det virker som om det er noe rart i TalkBack, i allefall med React at den insisterer på å fokusere på de innerste taggene og leser en og en tagg eller linje i kildekoden (uavhengig av setningsstruktur). Og å ha aria-label på en wrapper rundt dette hjelper ikke siden den bare hopper over dette og leser de indre taggene.

Dette er en test på flere varianter av wrappere med aria-label for å se hvilke som virker i en statisk HTML sammenheng.

https://strindhaug.github.io/screen-reader-testing/

Når jeg tester dette ovenfor virker det sånn jeg forventer, så dette ser ut til å være en React-spesifikk greie; mulig det er noe med hvordan Reacts virtual DOM oppdateringer påvirker TalkBack. Kanskje det er noen attributter som settes som jeg ikke kan se i vanlig nettleser eller i Chrome-debuggeren. 

### Workaround
Har uansett funnet en workaround i mitt eget prosjekt: Framfor å være avhengig av aria-label på et wrapper-element som inneholder flere under-elementer; så legger jeg aria-label på ett av de indre elementene som ikke har andre under-elementer (helst det største elementet så det er lett å treffe når man "føler" seg fram med TalkBack/VoiceOver på mobil) og skjule alle de andre elementene med aria-hidden.

</div>
