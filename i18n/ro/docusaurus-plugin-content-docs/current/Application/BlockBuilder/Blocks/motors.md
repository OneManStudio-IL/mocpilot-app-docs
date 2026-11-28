---
id: Motors
title: Motoare
---

import useBaseUrl from '@docusaurus/useBaseUrl';

# Motoare {#motors}

Blocurile pentru motoare pornesc, opresc și poziționează motoarele conectate la porturile hubului și reglează felul în care se mișcă. Categoria apare când un hub din profil are porturi pentru motoare. În fiecare bloc alegi hubul și unul sau mai multe porturi.

Unele blocuri au nevoie de un motor cu senzor de rotație încorporat (encoder), cum sunt motoarele unghiulare Technic, și de un hub care îl poate controla. Aceste blocuri sunt marcate „motoare cu encoder”. Ele nu sunt disponibile pentru huburile SBrick, SBrick Plus, BuWizz 2, WeDo 2.0 și Mould King. Technic Move Hub funcționează și cu aceste blocuri (motoarele lui sunt porturile `A`, `B` și `C`) și are în plus propriile blocuri de profil de mașină: vezi [Technic Move Hub](#technic-move-hub) la sfârșitul acestei pagini.

## Acționarea motoarelor {#running-motors}

:::info Viteza implicită: 75 %
Fiecare port are o viteză pe care o folosesc blocurile fără câmp propriu de viteză (**pornește motorul**, **rulează … pentru**, **mergi … la poziție**). Ea este **75 %** până când **setează viteza la** o schimbă, ca în aplicațiile LEGO® SPIKE™ și Robot Inventor. **Oprește motorul** nu o resetează: după `setează viteza la 60` → `pornește motorul` → `oprește motorul`, următorul **pornește motorul** merge din nou la 60 %. Câmpurile de viteză ale blocurilor au și ele valoarea 75 când tragi blocurile.

Acest lucru se aplică tuturor huburilor pe care le controlează MOCPilot: BuWizz 2, BuWizz 3, huburile LEGO Powered Up (Technic Hub, City Hub, BOOST Move Hub, Technic Move Hub), WeDo 2.0, SPIKE / Robot Inventor, SBrick și Mould King 4.0 / 6.0. Programele pe care hubul Robot Inventor sau SPIKE le rulează singur dintr-un slot folosesc tot 75 %.
:::

:::info Oprire implicită: frână
Până când **setează motorul la … la oprire** o schimbă, un motor se oprește cu **frână**, ca în aplicațiile LEGO® SPIKE™ și Robot Inventor: la sfârșitul blocurilor **rulează … pentru** și **mergi … la poziție** și cu **oprește motorul**. Acest lucru se aplică motoarelor cu encoder de pe huburile LEGO Powered Up, huburilor Robot Inventor și SPIKE și hubului SBrick. Motoarele simple fără encoder, cum sunt motoarele de tren, se opresc ca înainte. Alege **menține poziția** sau **rulare liberă** cu **setează motorul la … la oprire**.

Pe huburile LEGO Powered Up (Technic Hub, City Hub, BOOST Move Hub), blocurile de motor așteaptă până când hubul raportează că mișcarea s-a terminat, ca pe hubul Robot Inventor, astfel încât următorul bloc să nu taie finalul mișcării.
:::

### `setează viteza la …` (Avansat) {#block_hubs_all_motors_port_set_motor_speed}
<img src={useBaseUrl('/img/blocks/block_hubs_all_motors_port_set_motor_speed.svg?v=20261128')} alt="block_hubs_all_motors_port_set_motor_speed.svg" />
Setează viteza (de la −100 la 100 %) pe care o folosesc **pornește motorul** și **rulează … pentru** pe aceste porturi. Blocul nu pornește singur motorul. Fără el viteza este 75 %, iar o oprire nu o resetează.

### `pornește motorul …` (Începător) {#block_hubs_all_motors_port_start_motor}
<img src={useBaseUrl('/img/blocks/block_hubs_all_motors_port_start_motor.svg')} alt="block_hubs_all_motors_port_start_motor.svg" />
Pornește motorul în sensul selectat, cu viteza setată de **setează viteza la** (75 % dacă nu a fost setată).

- Sens: în sens orar sau în sens antiorar

### `pornește motorul la … % viteză` (Începător) {#block_hubs_all_motors_port_start_motor_at_speed}
<img src={useBaseUrl('/img/blocks/block_hubs_all_motors_port_start_motor_at_speed.svg?v=20261128')} alt="block_hubs_all_motors_port_start_motor_at_speed.svg" />
Pornește motorul cu viteza dată, de la −100 la 100 %. O viteză negativă îl rotește în sens invers.

- Utilizare tipică: condusul cu un joystick sau un slider: pune valoarea comenzii în câmpul vitezei.

### `oprește motorul` (Începător) {#block_hubs_all_motors_port_stop_motor}
<img src={useBaseUrl('/img/blocks/block_hubs_all_motors_port_stop_motor.svg')} alt="block_hubs_all_motors_port_stop_motor.svg" />
Oprește motorul. Viteza setată de **setează viteza la** rămâne: următorul **pornește motorul** merge din nou cu ea.

### `rulează … pentru …` (Avansat) {#block_hubs_all_motors_port_run_for}
<img src={useBaseUrl('/img/blocks/block_hubs_all_motors_port_run_for.svg')} alt="block_hubs_all_motors_port_run_for.svg" />
Rotește motorul în sensul selectat un număr de rotații, grade sau secunde.

- Sens: în sens orar sau în sens antiorar
- Unități: `rotații`, `grade`, `secunde`
- Doar motoare cu encoder.

### `rulează pentru … la … % viteză` (Avansat) {#block_hubs_all_motors_port_run_for_at_speed}
<img src={useBaseUrl('/img/blocks/block_hubs_all_motors_port_run_for_at_speed.svg?v=20261128')} alt="block_hubs_all_motors_port_run_for_at_speed.svg" />
Rotește motorul un număr de rotații, grade sau secunde, cu viteza dată.

- Unități: `rotații`, `grade`, `secunde`
- Doar motoare cu encoder.

## Poziție {#position}

### `mergi … la poziție …` (Avansat) {#block_hubs_all_motors_port_go_to_position}
<img src={useBaseUrl('/img/blocks/block_hubs_all_motors_port_go_to_position.svg')} alt="block_hubs_all_motors_port_go_to_position.svg" />
Rotește motorul într-o poziție absolută (marcajul de zero propriu al motorului).

- Traseu: `cea mai scurtă cale`, `în sens orar`, `în sens antiorar`
- Doar motoare cu encoder.

### `mergi la poziție relativă … la … % viteză` (Începător) {#block_hubs_all_motors_port_go_to_relative_position}
<img src={useBaseUrl('/img/blocks/block_hubs_all_motors_port_go_to_relative_position.svg?v=20261128')} alt="block_hubs_all_motors_port_go_to_relative_position.svg" />
Rotește motorul într-o poziție, în grade, măsurată de la punctul setat cu **setează poziția relativă**.

- Utilizare tipică: virarea cu un servo, unde valoarea joystickului dă unghiul.
- Doar motoare cu encoder; pe BuWizz 3 folosește blocul de mai jos.

### `mergi la poziție relativă …` (BuWizz 3) (Începător) {#block_hubs_buwizz3_motors_port_go_to_relative_position}
<img src={useBaseUrl('/img/blocks/block_hubs_buwizz3_motors_port_go_to_relative_position.svg')} alt="block_hubs_buwizz3_motors_port_go_to_relative_position.svg" />
Versiunea pentru BuWizz 3 a blocului de mai sus, fără intrarea pentru viteză.

- Huburi: BuWizz 3, cu motoare cu encoder.

### `setează poziția relativă …` (Începător) {#block_hubs_all_motors_port_set_relative_position}
<img src={useBaseUrl('/img/blocks/block_hubs_all_motors_port_set_relative_position.svg')} alt="block_hubs_all_motors_port_set_relative_position.svg" />
Declară că poziția curentă a motorului are valoarea dată. Pozițiile relative se măsoară de la ea.

- Doar motoare cu encoder.

### `calibrare cremalieră … centru … grade …` (Începător) {#block_hubs_all_motors_port_calibrate_steering_rack}
<img src={useBaseUrl('/img/blocks/block_hubs_all_motors_port_calibrate_steering_rack.svg')} alt="block_hubs_all_motors_port_calibrate_steering_rack.svg" />
Găsește centrul și cursa unei cremaliere de direcție.

- Motorul rotește cremaliera până la ambele capete, măsoară cât de departe poate merge și pune rezultatul în cele două variabile pe care le pui în câmpuri: poziția centrului și intervalul în grade (de la centru până la un capăt). Cremaliera se oprește la mijloc, iar acel punct devine poziția relativă 0: virează cu **mergi la poziție relativă** `interval × joystick / 100`.
- Direcția trebuie să aibă opritoare mecanice ferme la ambele capete (capătul cremalierei sau al angrenajului).
- Doar motoare cu encoder.

## Setările motorului {#motor-settings}

### `setează motorul la … la oprire` (Guru) {#block_hubs_all_motors_port_set_motor_to_at_stop}
<img src={useBaseUrl('/img/blocks/block_hubs_all_motors_port_set_motor_to_at_stop.svg')} alt="block_hubs_all_motors_port_set_motor_to_at_stop.svg" />
Alege ce face motorul când se oprește.

- `frână`: se oprește rapid. Aceasta este valoarea implicită până când acest bloc o schimbă.
- `menține poziția`: își menține activ poziția (util pentru direcție).
- `rulare liberă`: se oprește liber, din inerție.
- Doar motoare cu encoder.

### `activați detectarea blocajului …` (Guru) {#block_hubs_all_motors_port_set_motors_stall_detection}
<img src={useBaseUrl('/img/blocks/block_hubs_all_motors_port_set_motors_stall_detection.svg')} alt="block_hubs_all_motors_port_set_motors_stall_detection.svg" />
Activează sau dezactivează detectarea blocării. Când este activată, un motor care se blochează renunță în loc să continue să împingă, așa că un bloc care așteaptă motorul se poate termina.

- Huburi: [MINDSTORMS Robot Inventor](/docs/Application/Hubs/RobotInventorHub) (blocul poartă pictograma hubului).

### `setează accelerația la …` (Guru) {#block_hubs_all_motors_port_set_acceleration}
<img src={useBaseUrl('/img/blocks/block_hubs_all_motors_port_set_acceleration.svg')} alt="block_hubs_all_motors_port_set_acceleration.svg" />
Alege cât de repede accelerează motorul.

- Opțiuni: `implicit`, `rapid`, `echilibrat`, `lin`, `încet`, `foarte încet`
- Doar motoare cu encoder.

### `setează decelerarea la …` (Guru) {#block_hubs_all_motors_port_set_deceleration}
<img src={useBaseUrl('/img/blocks/block_hubs_all_motors_port_set_deceleration.svg')} alt="block_hubs_all_motors_port_set_deceleration.svg" />
Alege cât de repede încetinește motorul.

- Opțiuni: `implicit`, `rapid`, `echilibrat`, `lin`, `încet`, `foarte încet`
- Doar motoare cu encoder.

## Valorile motorului {#motor-values}

### `poziție` (Începător) {#block_hubs_all_motors_port_position}
<img src={useBaseUrl('/img/blocks/block_hubs_all_motors_port_position.svg')} alt="block_hubs_all_motors_port_position.svg" />
Returnează poziția absolută a motorului.

- Doar motoare cu encoder.

### `poziție relativă` (Începător) {#block_hubs_all_motors_port_relative_position}
<img src={useBaseUrl('/img/blocks/block_hubs_all_motors_port_relative_position.svg')} alt="block_hubs_all_motors_port_relative_position.svg" />
Returnează poziția relativă a motorului, în grade.

- Doar motoare cu encoder.

### `viteză` (Începător) {#block_hubs_all_motors_port_speed}
<img src={useBaseUrl('/img/blocks/block_hubs_all_motors_port_speed.svg')} alt="block_hubs_all_motors_port_speed.svg" />
Returnează viteza curentă a motorului.

- Cu un motor cu encoder (pe Technic Hub, City Hub, BOOST Move Hub, Technic Move Hub, SPIKE / Robot Inventor, porturile 1–4 ale BuWizz 3) blocul returnează viteza măsurată.
- Huburile fără senzor de viteză (BuWizz 2, porturile 5–6 ale BuWizz 3, WeDo 2.0, SBrick, Mould King) returnează viteza cu care merge portul: viteza după o pornire și 0 după o oprire. **Setează viteza la** singur nu o schimbă până la următoarea pornire (pe SBrick un port care merge preia imediat noua viteză).

### `putere` (Avansat) {#block_hubs_all_motors_port_power}
<img src={useBaseUrl('/img/blocks/block_hubs_all_motors_port_power.svg')} alt="block_hubs_all_motors_port_power.svg" />
Returnează puterea curentă a motorului.

- Huburi: [MINDSTORMS Robot Inventor](/docs/Application/Hubs/RobotInventorHub) (blocul poartă pictograma hubului).

## Robot Inventor {#robot-inventor-motors}

Aceste blocuri vin din aplicația Robot Inventor și funcționează doar cu [huburile MINDSTORMS Robot Inventor și SPIKE Prime](/docs/Application/Hubs/RobotInventorHub). Ele poartă pictograma hubului. Ca să conduci un robot cu două roți, vezi blocurile de [Mișcare](/docs/Application/BlockBuilder/Blocks/Movement).

### `pornește motorul la … % putere` (Avansat) {#block_ri_motor_start_power}
<img src={useBaseUrl('/img/blocks/block_ri_motor_start_power.svg')} alt="block_ri_motor_start_power.svg" />
Pornește motoarele de pe porturile selectate cu puterea dată, de la −100 la 100 % (implicit 75 %). Spre deosebire de **pornește motorul la … % viteză**, motorul nu menține o viteză reglată: sub sarcină încetinește, ca un motor fără encoder.

### `a fost întrerupt motorul?` (Guru) {#block_ri_motor_was_interrupted}
<img src={useBaseUrl('/img/blocks/block_ri_motor_was_interrupted.svg')} alt="block_ri_motor_was_interrupted.svg" />
`true` dacă ultima comandă a motorului de pe acest port nu s-a terminat pentru că un alt bloc de motor pe același port a întrerupt-o.

## Technic Move Hub {#technic-move-hub}

Technic Move Hub (din mașinile LEGO® Technic cu telecomandă) poate fi programat în două moduri:

- **Blocurile pentru porturi** (blocurile de motor de mai sus). Cele trei motoare încorporate ale hubului sunt porturi: `A` și `B` sunt motoarele de tracțiune, `C` este motorul de direcție. Sunt motoare cu encoder, așa că pe ele funcționează toate blocurile de motor de mai sus, cu excepția **activați detectarea blocajului** și **putere**. La modelele de mașini LEGO, `A` se rotește invers față de `B` pentru mersul înainte, iar direcția de pe `C` are opritoare: rulează o dată **calibrare cremalieră** pe `C`, apoi virează cu **mergi la poziție relativă** pe `C` (0 este centrul). Cele șase lumini ale hubului sunt porturile `1`–`6` ale [blocurilor de lumină](/docs/Application/BlockBuilder/Blocks/Light), iar blocurile de [înclinare, accelerație și orientare](/docs/Application/BlockBuilder/Blocks/Sensors#hub-tilt-and-orientation) funcționează ca pe Technic Hub.
- **Blocurile de profil de mașină** (mai jos): tracțiune, direcție, frână, impuls de putere, lumini și mod de alimentare, prin configurația de mașină încărcată în hub. Consultă [Configurațiile Technic Move Hub](/docs/Application/Hubs/TechnicMoveHubConfigurations).

:::caution O singură metodă pe hub
Blocurile de profil și blocurile pentru porturi comandă aceleași motoare și lumini: câștigă ultima comandă, iar un bloc de profil preia înapoi motoarele și luminile. Verificarea programului din editorul de blocuri avertizează despre asta pe fiecare bloc de port al acelui hub: „… este controlat atât de blocurile profilului său de mașină, cât și de blocuri de porturi”.
:::

### `porni motoarele la … % viteză` (Începător) {#block_hubs_technicmove_motors_start_motors_at_speed}
<img src={useBaseUrl('/img/blocks/block_hubs_technicmove_motors_start_motors_at_speed.svg?v=20261128')} alt="block_hubs_technicmove_motors_start_motors_at_speed.svg" />
Pornește motoarele de tracțiune cu viteza dată.

### `impuls de putere` (Începător) {#block_hubs_technicmove_motors_power_pulse}
<img src={useBaseUrl('/img/blocks/block_hubs_technicmove_motors_power_pulse.svg')} alt="block_hubs_technicmove_motors_power_pulse.svg" />
Trimite un impuls de putere către motoarele de tracțiune.

- Utilizare tipică: un scurt boost înaintea blocurilor următoare.

### `oprește motoarele` (Începător) {#block_hubs_technicmove_motors_stop_motors}
<img src={useBaseUrl('/img/blocks/block_hubs_technicmove_motors_stop_motors.svg')} alt="block_hubs_technicmove_motors_stop_motors.svg" />
Oprește motoarele de tracțiune.

### `setează frâna motoarelor …` (Începător) {#block_hubs_technicmove_motors_brake}
<img src={useBaseUrl('/img/blocks/block_hubs_technicmove_motors_brake.svg')} alt="block_hubs_technicmove_motors_brake.svg" />
Activează sau dezactivează frâna motoarelor de tracțiune.

- Opțiuni: `oprit`, `pornit`

### `setați axul direcției la …` (Începător) {#block_hubs_technicmove_motors_set_steering_rack_to}
<img src={useBaseUrl('/img/blocks/block_hubs_technicmove_motors_set_steering_rack_to.svg')} alt="block_hubs_technicmove_motors_set_steering_rack_to.svg" />
Rotește direcția în poziția dată.

### `calibrează axul direcției` (Începător) {#block_hubs_technicmove_motors_calibrate_steering_rack}
<img src={useBaseUrl('/img/blocks/block_hubs_technicmove_motors_calibrate_steering_rack.svg')} alt="block_hubs_technicmove_motors_calibrate_steering_rack.svg" />
Calibrează direcția cu algoritmul propriu al hubului, care găsește automat intervalul de virare.

- Direcția trebuie să aibă opritoare mecanice ferme (de exemplu, capetele cremalierei de direcție).
