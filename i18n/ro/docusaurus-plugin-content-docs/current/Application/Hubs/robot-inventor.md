---
id: RobotInventorHub
title: Hubul MINDSTORMS Robot Inventor
description: "Conectează hubul LEGO MINDSTORMS Robot Inventor (51515) sau SPIKE Prime prin Bluetooth sau USB, inclusiv cu firmware-ul SPIKE App 3, folosește-i blocurile și repune hubul în funcțiune dacă nu mai merge."
---

import Screenshot from '@site/src/components/Screenshot';

# Hubul MINDSTORMS Robot Inventor

Hubul setului LEGO® MINDSTORMS® Robot Inventor (51515) este **LEGO® Technic™ Large Hub** (88016): șase porturi A–F, o matrice de lumini 5×5, un difuzor, un giroscop și un accelerometru. MOCPilot îl controlează cu aceleași blocuri ca aplicația Robot Inventor, plus tot ce adaugă MOCPilot: tabloul de bord, gamepadul și celelalte huburi din profil.

**Hubul SPIKE™ Prime** (45601) este același hardware, cu firmware-ul LEGO® Education. MOCPilot acceptă ambele firmware-uri SPIKE: firmware-ul actual **SPIKE App 3**, prin Bluetooth Low Energy pe orice dispozitiv, inclusiv pe iPhone și iPad (vezi [Firmware-ul SPIKE App 3](#spike-app-3)), și firmware-ul mai vechi **SPIKE Legacy**. Vezi [Firmware](#firmware).

## Ce poate face {#features}

- **Blocuri logice**: toate blocurile aplicației Robot Inventor, vezi [Blocurile Robot Inventor](#blocks).
- **Legături rapide**: motoare, senzori, [matricea de lumini](/docs/Application/Links/Blocks/OutputBlocks#hub-matrix) și [luminile senzorului de distanță](/docs/Application/Links/Blocks/OutputBlocks#op-sensorlights).
- **Monitorul hubului**: bateria, orientarea, înclinarea și dispozitivele de pe porturi, vezi [Monitorul hubului](/docs/Application/Hubs/ConnectingHubs#hub-monitor).

Un program din blocuri poate rula în două feluri: prin **streaming**, când MOCPilot îl rulează și trimite comenzi hubului (ține dispozitivul conectat), sau prin **descărcare**, când MOCPilot îl scrie într-unul dintre sloturile de program ale hubului și hubul îl rulează singur. Vezi [Rularea programului pe hub](#download).

## Conectarea hubului {#connect}

Adaugă hubul ca de obicei ([Adăugarea și conectarea unui hub](/docs/Application/Hubs/ConnectingHubs)) și alege **Lego® Large Hub** (sau **LEGO® SPIKE™ Prime Hub** pentru firmware-ul SPIKE Legacy; pentru firmware-ul SPIKE App 3, vezi [Firmware-ul SPIKE App 3](#spike-app-3)). Pe un computer, pagina de conectare are sus un selector **Bluetooth / USB**. MOCPilot ține minte alegerea ta pentru acest model de hub.

### Prin Bluetooth {#bluetooth}

Hubul folosește Bluetooth clasic, nu Bluetooth Low Energy: funcționează pe Android, Mac și Windows, dar nu pe iPhone și iPad.

1. Pornește hubul.
2. Asociază-l în setările Bluetooth ale dispozitivului ca pe un dispozitiv Bluetooth obișnuit (pe Windows: **Setări → Bluetooth și dispozitive → Adăugare dispozitiv**). Apasă butonul Bluetooth al hubului ca să poată fi găsit.
3. În MOCPilot, atinge **Scanează**.

### Cu un cablu USB {#usb}

Pe Windows și Mac poți conecta hubul și cu cablul său USB. Nu trebuie să instalezi niciun driver LEGO.

1. Conectează hubul la computer cu un cablu USB și pornește hubul.
2. Atinge **Conectează**.

Dacă MOCPilot spune **Niciun hub pe USB**, verifică cablul (unele cabluri doar încarcă) și dacă hubul este pornit.

<Screenshot name="robot-inventor-connect" alt="Conectarea unui hub Robot Inventor: selectorul Bluetooth / USB" width={900} />

### Închide mai întâi aplicația LEGO {#close-lego-app}

Hubul acceptă o singură conexiune. Dacă aplicația MINDSTORMS sau SPIKE este deschisă și ține hubul, MOCPilot spune **Hubul este ocupat: o altă aplicație îl folosește (LEGO MINDSTORMS sau SPIKE). Închide aplicația și încearcă din nou.** Închide aplicația LEGO și conectează-te din nou.

## Blocurile Robot Inventor {#blocks}

Când profilul are un hub Robot Inventor sau SPIKE Prime, paleta Blocuri logice primește blocurile aplicației Robot Inventor. Blocurile pe care doar acest hub le poate rula poartă o **pictogramă a hubului** alb-negru.

| Categorie | Blocuri Robot Inventor |
|---|---|
| [Mișcare](/docs/Application/BlockBuilder/Blocks/Movement) (categorie nouă) | motoarele de mișcare, viteză, distanța pe rotație, deplasare, virare, condus tip tanc, accelerație, oprire, „a fost întreruptă mișcarea?” |
| [Motoare](/docs/Application/BlockBuilder/Blocks/Motors#robot-inventor-motors) | pornire cu putere, „a fost întrerupt motorul?”, plus puterea motorului și detectarea blocării |
| [Lumină](/docs/Application/BlockBuilder/Blocks/Light#robot-inventor-light) | imagine pentru câteva secunde, animații cu editor de cadre, luminozitatea pixelilor, plus luminile senzorului de distanță |
| [Sunete](/docs/Application/BlockBuilder/Blocks/Sounds#robot-inventor-sounds) | bipuri, sunetele de robot ale hubului, volum, efecte sonore, muzică: note, tobe, pauze, instrument, tempo |
| [Senzori](/docs/Application/BlockBuilder/Blocks/Sensors#robot-inventor-sensors) | senzorul de forță, gesturi, orientare, unghiurile de girație / înclinare / rotire, resetarea girației, viteză unghiulară, accelerație, înclinare, radio între huburi |
| [Evenimente](/docs/Application/BlockBuilder/Blocks/Events#robot-inventor-events) | când hubul este scuturat sau atins, stă pe o parte, este înclinat, când senzorul de forță este apăsat, când sosește un semnal radio |

Blocurile de control, operatorii, variabilele, listele și Blocurile mele din aplicația Robot Inventor sunt aceleași cu [blocurile de bază](/docs/Application/BlockBuilder/Blocks/BlocksIntroducing) ale MOCPilot. Blocurile acoperite deja de blocurile generale pentru huburi (viteza și poziția motorului, senzorii de culoare și de distanță, matricea de lumini, butonul hubului, cronometrul) se află în categoriile lor obișnuite.

Hubul SPIKE Prime nu are sunete de robot sau alte fișiere de sunet și nici radio între huburi, așa că blocurile **redă sunetul** și **pornește sunetul** și blocurile radio sunt doar pentru firmware-ul Robot Inventor. Cu firmware-ul SPIKE Legacy, cele două [motoare de mișcare](/docs/Application/BlockBuilder/Blocks/Movement) trebuie să fie de același tip.

## Rularea programului pe hub {#download}

Ca aplicația Robot Inventor, MOCPilot poate scrie un program din Blocuri logice într-unul dintre cele 20 de sloturi de program ale hubului (0–19). Hubul îl rulează apoi fără aplicație: poți deconecta telefonul sau computerul și poți porni programul din nou mai târziu cu butoanele hubului.

### Butonul și cardul slotului {#slot-card}

Când un hub Robot Inventor sau SPIKE Prime este conectat la un profil Blocuri logice, în colțul din dreapta jos al editorului, lângă zoom, apare un buton. El arată numărul slotului selectat pe o mică matrice 5×5 sau un semn de streaming. Atinge-l ca să deschizi cardul:

- hubul cu slotul selectat; **‹** și **›** aleg slotul 0–19;
- **Descărcare / Streaming**: cum funcționează **Rulează** pentru acest hub;
- butonul de **descărcare** (⤓): scrie programul în slot fără să-l pornească;
- o linie de stare: progresul, *Slotul 3: programul este pe hub* sau ce nu a mers.

Când sunt conectate mai multe huburi Robot Inventor sau SPIKE Prime, cardul are și un buton pentru hub: atinge-l ca să alegi ce hub primește programul. MOCPilot ține minte modul și slotul pe acest dispozitiv.

<Screenshot name="robot-inventor-slot-card" alt="Cardul slotului: hubul, săgețile slotului, comutatorul Descărcare / Streaming și butonul de descărcare" width={500} />

### Descărcare {#download-mode}

În modul **Descărcare**, **Rulează** transformă programul din blocuri într-un program pentru hub, îl scrie în slotul selectat și îl pornește pe hub. Scrierea durează câteva secunde; apoi programul rulează singur pe hub.

- Ca să-l pornești din nou mai târziu fără aplicație, alege slotul cu butoanele stâng și drept ale hubului și apasă butonul central.
- **Butonul central** al hubului oprește programul.
- Ca să revii la rularea programelor din MOCPilot, comută cardul pe **Streaming**.

### Ce poate rula pe hub {#download-blocks}

Majoritatea blocurilor pot ajunge pe hub:

- evenimente: pornirea programului, mesaje, condiții, cronometrul, butoanele hubului, senzori, gesturi, orientare, înclinare și semnale radio;
- control, operatori, variabile, liste și Blocurile mele;
- toate blocurile Robot Inventor, precum și blocurile pentru motoare, lumină și senzori ale acestui hub.

Unele blocuri au nevoie de aplicație și nu pot rula doar pe hub: blocurile tabloului de bord și ale gamepadului, blocurile altor huburi, evenimentul **butonului central** (pe hub, acest buton oprește programul), evenimentele de baterie și de conexiune, temperatura și calibrarea cremalierei. Dacă programul conține vreunul dintre ele, nu se scrie nimic: cardul spune **Aceste blocuri nu pot rula pe hub fără aplicație** și le enumeră. Elimină aceste blocuri sau folosește **Streaming**.

Dacă scrierea eșuează, linia de stare spune de ce, de exemplu **Spațiu insuficient pe hub** sau **Hubul nu a răspuns**. Încearcă din nou sau repornește hubul dacă eroarea se repetă.

## Firmware-ul SPIKE App 3 {#spike-app-3}

SPIKE App 3 este firmware-ul pe care îl instalează aplicația actuală LEGO® Education SPIKE™. MOCPilot îl acceptă ca tip separat de hub, **LEGO® SPIKE™ Prime Hub (SPIKE App 3)**: hubul SPIKE Prime (45601), precum și hubul Robot Inventor (51515), după ce aplicația SPIKE a instalat pe el acest firmware.

- **Conexiune**: Bluetooth Low Energy pe orice dispozitiv, inclusiv pe iPhone și iPad. Nu trebuie să asociezi hubul în setările Bluetooth: pornește-l și atinge **Scanează** în MOCPilot. Acest firmware nu se conectează prin cablu USB.
- **Slotul de streaming.** Firmware-ul nu are un mod de streaming propriu, așa că MOCPilot scrie un mic program receptor într-unul dintre sloturile de program ale hubului (0–19) și îl pornește. Când adaugi hubul, MOCPilot te întreabă ce slot să folosească (propune slotul 19). Ce era în acel slot se șterge. Poți schimba slotul mai târziu în [cardul slotului](#slot-card) din editor (**Streaming**): receptorul se mută în noul slot.
- **Descărcarea** funcționează așa cum este descris în [Rularea programului pe hub](#download): alege un slot cu săgețile (nu slotul de streaming) și atinge **Rulează** sau butonul de descărcare ca să scrii programul fără să-l pornești. Programul rămâne pe hub. Hubul are nevoie de aproximativ 2 secunde ca să pornească un program descărcat. Când comuți cardul înapoi pe **Streaming**, receptorul pornește din nou.
- **Butoanele hubului.** Cât timp hubul este conectat, poți porni programele din sloturile lui cu propriile lui butoane. MOCPilot păstrează conexiunea și preia din nou hubul (pornește din nou receptorul) când atingi **Rulează** în **Streaming**. Butonul central aparține firmware-ului: oprește programul care rulează.
- **Blocuri**: blocurile generale pentru motoare și puterea motorului, mișcarea (perechi de motoare), matricea de lumini 5×5 (imagini, animații, text, pixeli, orientare), bipuri și note, volumul, senzorii de culoare, de distanță și de forță, luminile senzorului de distanță, butoanele stâng și drept ale hubului, gesturile, orientarea, înclinarea, accelerația, giroscopul, bateria și lumina butonului central, precum și celelalte [blocuri Robot Inventor](#blocks), cu excepția celor de mai jos. Legăturile rapide și monitorul hubului funcționează ca la hubul Robot Inventor.
- **Nu sunt disponibile** cu acest firmware: sunetele de robot și celelalte fișiere de sunet ale aplicației Robot Inventor, radioul între huburi, detectarea blocării motorului și redenumirea hubului.

## Firmware {#firmware}

MOCPilot funcționează cu firmware-ul LEGO propriu al hubului și nu îl înlocuiește:

- **Hubul Robot Inventor**: firmware-ul aplicației MINDSTORMS Robot Inventor. Ultima versiune este firmware-ul 1.5.6 cu software-ul de hub 3.2.36.
- **Hubul SPIKE Prime**: firmware-ul **SPIKE App 3** al aplicației SPIKE actuale (adaugă hubul ca **LEGO® SPIKE™ Prime Hub (SPIKE App 3)**, vezi [Firmware-ul SPIKE App 3](#spike-app-3)) sau firmware-ul mai vechi **SPIKE Legacy** al aplicației SPIKE 2 (adaugă-l ca **LEGO® SPIKE™ Prime Hub**). Un hub Robot Inventor cu firmware-ul SPIKE App 3 se adaugă tot ca **LEGO® SPIKE™ Prime Hub (SPIKE App 3)**.

Când hubul este gata, afișează pe matricea de lumini numărul unui slot de program.

## Dacă hubul nu pornește {#restore}

Dacă hubul nu pornește, rămâne stins sau nu afișează numărul unui slot, repune-l mai întâi în funcțiune cu aplicația oficială. Aceiași pași readuc un hub de pe firmware-ul SPIKE App 3 pe firmware-ul Robot Inventor sau SPIKE Legacy:

1. Deschide aplicația MINDSTORMS Robot Inventor (aplicația SPIKE Legacy pentru un hub SPIKE Prime) și conectează hubul cu cablul USB.
2. Pornește actualizarea hubului (**Update hub firmware**). Ea rescrie firmware-ul, software-ul hubului și sunetele de robot și durează în jur de 6 minute. Nu deconecta hubul cât timp rulează.
3. Închide aplicația LEGO și conectează hubul în MOCPilot.

### Modul de recuperare (DFU) {#dfu}

Doar dacă aplicația oficială nu vede deloc hubul, poți scrie firmware-ul prin modul de recuperare al hubului (DFU). Acest lucru este pentru utilizatori experimentați:

1. Oprește hubul și deconectează-l. Ține apăsat **butonul Bluetooth** și conectează cablul USB; ține-l apăsat până când lumina butonului clipește roșu, verde și albastru. Acum computerul vede „LEGO Technic Large Hub in DFU Mode”.
2. Pe Windows, instalează o singură dată driverul WinUSB pentru acest dispozitiv, de exemplu cu Zadig. Mac și Linux nu au nevoie de driver.
3. Scrie imaginea de firmware a aplicației Robot Inventor (1.5.6) cu `dfu-util` la adresa `0x08008000`. Hubul repornește singur când termină. Nu-l deconecta în timpul scrierii.
4. Apoi rulează **Update hub firmware** în aplicația Robot Inventor (vezi mai sus) ca să refaci software-ul hubului și sunetele.

DFU scrie doar firmware-ul. Bootloaderul de recuperare în sine nu poate fi suprascris, așa că poți încerca oricând din nou.
