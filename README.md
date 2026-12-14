# Simulator dsPIC30F4013 na ploči EasyPIC v7

Simulator mikrokontrolera **dsPIC30F4013** na razvojnoj ploči **EasyPIC v7**,
za vježbanje kad ploča nije pri ruci. Piše se C, pokrene se, i vidi se šta
rade diode, tasteri, displej i signali na pinovima.

Sve stoji u **jednom HTML fajlu**. Nema instalacije, nema servera, nema
zavisnosti — otvoriš `index.html` u pregledaču i radi, i offline.

## Šta ume

- **Interpreter C-a** — podskup jezika dovoljan za laboratorijske programe:
  funkcije, petlje, nizovi, strukture registara (`LATBbits.LATB4` i slično),
  prekidne rutine preko `__attribute__((__interrupt__))`
- **Model kontrolera** — portovi A–F sa tačnim pinovima 40-pinskog kućišta,
  tajmeri 1–5 sa predskalerima i prekidima, 12-bitni AD konvertor sa
  skeniranjem kanala, UART1 i UART2, Output Compare u PWM režimu,
  preko sto registara koje možeš pregledati dok program radi
- **Ploča** — diode i tasteri po portovima, tro-položajni DIP prekidači za
  pull-up i pull-down, džamperi J17 po portu, prekidači SW1 i SW2 za izbor
  serijskih pinova, potenciometri za analogne ulaze, grafički displej 128×64
  sa KS0108 kontrolerom, RS-232 terminal
- **Osciloskop** — dvije sonde koje se žicom prevuku na bilo koji pin,
  mjerenje frekvencije, periode i faktora ispune, pomjerljivi markeri
- **Povezivanje komponenti** — LED, zujalica, servo, PIR, MQ-3, foto-otpornik,
  potenciometar i taster se dodaju i povezuju žicama od pina do pina
- **Platno** — svi prozori se pomjeraju, sklapaju i zumiraju

## Kako se koristi

Otvori `index.html`. Izaberi primjer iz padajuće liste, pritisni **Učitaj kod**
pa **Start**. Ili napiši svoj kod u editoru.

Za signal na osciloskopu: prevuci žicu od pada **CH1** do željenog pina.

## Primjeri

Deset primjera, od treptanja diode do grafičkog displeja: tasteri sa
uklanjanjem odskakanja, tajmer sa prekidom, UART na 9600 Bd, AD konverzija na
tri kanala, hardverski PWM, servo SG90, pravougaone povorke za osciloskop i
crtanje po GLCD-u.

## Ograničenja

Ovo je nastavni alat, ne zamjena za pravi hardver ni za MPLAB simulator.

- C je podskup: **nema pokazivača ni rada sa stringovima**, nema `switch`,
  nema `#include` tuđih biblioteka
- Vrijeme se mjeri u instrukcijskim ciklusima, bez pipeline efekata i
  bez čekanja na memoriju
- Modelovano je ono što se koristi na vježbama; ostali moduli (SPI, I²C, CAN,
  QEI, DCI) nisu
- Ploča je funkcionalna rekonstrukcija, ne kopija šeme

## Pravne napomene

Projekat je **nezvaničan** i nije povezan sa kompanijama MikroElektronika
ni Microchip Technology. Imena *EasyPIC* i *dsPIC* su žigovi svojih vlasnika
i ovdje se koriste samo da se kaže šta simulator oponaša.

Sav kod u repozitoriju, uključujući primjere, pisan je za ovaj projekat.
Nema nastavnog materijala ni dokumentacije proizvođača.

## Licenca

MIT — vidi `LICENSE`.
