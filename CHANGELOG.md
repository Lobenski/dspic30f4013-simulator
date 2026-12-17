# Changelog

Simulator dsPIC30F4013 na EasyPIC v7. Najnovija verzija je na vrhu.
Panel "Novosti" u simulatoru čita prvi naslov ispod i poredi ga sa
`SIM_VERSION` u index.html. Kad izdaš novu verziju, dodaj novi naslov
`## GGGG.MM.DD` na vrh i istu vrijednost upiši u `SIM_VERSION`.

## 2026.12.17
- **Touch panel na GLCD-u**: klik ili prevlačenje mišem po ekranu. DRIVEA je RC13, DRIVEB je RC14, X se čita na AN8, Y na AN9. Ispod ekrana su prekidač SW11 (5 do 8), opcija "Y obrnut" i kalibracija.
- **Čuvanje stanja**: prozori, komponente, žice, svi prekidači, DIP, džamperi, potenciometri i kod se sami čuvaju u pregledaču.
- **Izvoz i uvoz** cijelog stanja u JSON fajl, i dugme "Pocetno stanje".
- **Kursor više ne treperi**: u prozorima je obična strelica, a prikaz se upisuje samo kad se nešto promijeni.
- **Brža simulacija**: oko 2 puta brže, a stranica ne zastaje kad simulacija ne stiže stvarno vrijeme.
- **AD konvertor** više ne preskače konverzije kad je korak simulacije duži od jedne konverzije.
- **Panel "Novosti"** sa ovim changelogom i datumom zadnje izmjene na GitHub-u.

## Ranije
- Starije izmjene nisu upisane.
