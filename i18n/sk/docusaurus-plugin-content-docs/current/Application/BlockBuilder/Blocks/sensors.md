---
id: Sensors
title: Senzory
---

import useBaseUrl from '@docusaurus/useBaseUrl';

# Senzory {#sensors}

Bloky senzorov čítajú stav vášho telefónu alebo tabletu, časovač programu, huby a senzory k nim pripojené. Ich hodnoty používajte v podmienkach, udalostiach a výpočtoch.

Na tejto stránke:

- [Stav hubu](#hub-state): batéria, napätie, teplota, prúd a režim výkonu
- [Tlačidlá, náklon a orientácia hubu](#hub-tilt-and-orientation)
- [Senzory na portoch](#sensors-on-ports): ľubovoľné zariadenie, farebný senzor Technic, senzor vzdialenosti Technic, senzor farby a vzdialenosti BOOST, senzory WeDo 2.0
- [Hub Robot Inventor](#robot-inventor-sensors): senzor sily, gestá, orientácia, vybočenie, náklon a klonenie, naklonenie, rádio medzi hubmi
- [Toto zariadenie](#this-device): telefón, tablet alebo počítač, na ktorom beží MOCPilot
- [Časovač](#timer)

## Stav hubu {#hub-state}

Tieto bloky neexistujú pre huby Mould King, ktoré nehlásia žiadne údaje.

### `… % batérie` (Začiatočník) {#block_hubs_all_sensors_battery_level}
<img src={useBaseUrl('/img/blocks/block_hubs_all_sensors_battery_level.svg')} alt="block_hubs_all_sensors_battery_level.svg" />
Vráti úroveň batérie hubu v percentách.

### `… napätie batérie (V)` (Pokročilý) {#block_hubs_all_sensors_battery_voltage}
<img src={useBaseUrl('/img/blocks/block_hubs_all_sensors_battery_voltage.svg')} alt="block_hubs_all_sensors_battery_voltage.svg" />
Vráti napätie batérie hubu vo voltoch.

- Huby: Technic Hub, Technic Move Hub, BOOST Move Hub, BuWizz 2, BuWizz 3, SBrick, SBrick Plus, Robot Inventor.
- Typické hodnoty: Technic Move Hub má jeden nabíjateľný článok, asi 4,2 V po úplnom nabití a 3,3–3,5 V po vybití; BOOST Move Hub beží na 6 batérií AAA, asi 9 V, keď sú nové.
- Vráti `NaN`, keď hub nie je pripojený.

### `… teplota (C°)` (Pokročilý) {#block_hubs_all_sensors_board_temp}
<img src={useBaseUrl('/img/blocks/block_hubs_all_sensors_board_temp.svg')} alt="block_hubs_all_sensors_board_temp.svg" />
Vráti teplotu elektroniky hubu v stupňoch Celzia.

- Huby: Technic Hub, BuWizz 2, BuWizz 3, SBrick, SBrick Plus.

### `… prúd (mA)` (Guru) {#block_hubs_all_sensors_hub_current}
<img src={useBaseUrl('/img/blocks/block_hubs_all_sensors_hub_current.svg')} alt="block_hubs_all_sensors_hub_current.svg" />
Vráti celkový prúd, ktorý hub odoberá, v miliampéroch.

- Huby: Technic Hub, BOOST Move Hub.
- Typické použitie: zastaviť chápadlo alebo navijak, keď rastie záťaž.

### `získať … výstupné napätie (V)` (Guru) {#block_hubs_buwizz_sensors_get_output_voltage}
<img src={useBaseUrl('/img/blocks/block_hubs_buwizz_sensors_get_output_voltage.svg')} alt="block_hubs_buwizz_sensors_get_output_voltage.svg" />
Vráti napätie, ktoré hub práve dodáva do svojich portov, vo voltoch.

- Bez záťaže závisí od režimu výkonu: asi 6,3 V v režime Pomaly, 7,7 V v režime Normálny, 9,15 V v režime Rýchlo a 10,5 V v režime Ludicrous.

- Huby: BuWizz 2.

### `… prúd (A)` (Guru) {#block_hubs_buwizz_sensors_port_get_current}
<img src={useBaseUrl('/img/blocks/block_hubs_buwizz_sensors_port_get_current.svg')} alt="block_hubs_buwizz_sensors_port_get_current.svg" />
Vráti prúd odoberaný na vybranom porte v ampéroch.

- Huby: BuWizz 2, BuWizz 3.

### `nastaviť režim napájania …` (Technic Move Hub) (Začiatočník) {#block_hubs_technicmove_sensors_set_power_mode}
<img src={useBaseUrl('/img/blocks/block_hubs_technicmove_sensors_set_power_mode.svg')} alt="block_hubs_technicmove_sensors_set_power_mode.svg" />
Nastaví režim výkonu Technic Move Hubu.

- Režimy: `normálny`, `boost`
- Huby: Technic Move Hub.

## Tlačidlá, náklon a orientácia hubu {#hub-tilt-and-orientation}

Blok tlačidla uvádza huby, s ktorými funguje. Bloky náklonu a orientácie fungujú na BuWizz 2, BuWizz 3, BOOST Move Hub, Technic Hub, Technic Move Hub a Robot Inventor. Na Technic Move Hube sa počítajú z jeho akcelerometra pre hub namontovaný tlačidlom nadol, ako v modeloch áut LEGO; nemá uhol `vybočenie` ani blok **nastaviť … orientácia náklonu na …**.

### `je … … tlačidlo …` (Začiatočník) {#block_hubs_all_sensors_button_pressed}
<img src={useBaseUrl('/img/blocks/block_hubs_all_sensors_button_pressed.svg?v=20261128')} alt="block_hubs_all_sensors_button_pressed.svg" />
Vráti `true`, keď je vybrané tlačidlo hubu vo vybranom stave.

- Stavy: `stlačené`, `uvoľnené`
- Huby: huby LEGO Powered Up, WeDo 2.0 a Robot Inventor. Zoznam tlačidiel závisí od hubu: `zelené` na huboch LEGO®; diaľkový ovládač LEGO® Powered Up má navyše `A +`, `A červené`, `A −`, `B +`, `B červené` a `B −`.

### `… … uhol` (Začiatočník) {#block_hubs_all_sensors_tilt}
<img src={useBaseUrl('/img/blocks/block_hubs_all_sensors_tilt.svg')} alt="block_hubs_all_sensors_tilt.svg" />
Vráti uhol náklonu hubu.

- Uhly: `klonenie`, `náklon`, `vybočenie`
- `vybočenie` je k dispozícii iba na Technic Hube a Robot Inventor.

### `… … akcelerometer (m/s²)` (Guru) {#block_hubs_all_sensors_accelerometer}
<img src={useBaseUrl('/img/blocks/block_hubs_all_sensors_accelerometer.svg')} alt="block_hubs_all_sensors_accelerometer.svg" />
Vráti surový údaj akcelerometra hubu v jednej osi.

- Osi: `x`, `y`, `z`

### `… … zrýchlenie (m/s²)` (Guru) {#block_hubs_all_sensors_acceleration}
<img src={useBaseUrl('/img/blocks/block_hubs_all_sensors_acceleration.svg')} alt="block_hubs_all_sensors_acceleration.svg" />
Vráti zrýchlenie hubu v jednej osi.

- Osi: `x`, `y`, `z`

### `… … rýchlosť otáčania (°/s)` (Guru) {#block_hubs_all_sensors_gyro}
<img src={useBaseUrl('/img/blocks/block_hubs_all_sensors_gyro.svg')} alt="block_hubs_all_sensors_gyro.svg" />
Vráti, ako rýchlo sa hub otáča okolo jednej osi, v stupňoch za sekundu (z gyroskopu hubu).

- Osi: `x`, `y`, `z`. `z` je otáčanie na mieste (kladná hodnota = doľava, keď hub leží naplocho); `x` a `y` sú náklon a klonenie.
- Huby: Technic Hub, Technic Move Hub, Robot Inventor, SPIKE Prime.
- Typické použitie: udržať vozidlo v priamom smere, zistiť, že sa model točí alebo prevracia.

### `získať … orientácia …` (Začiatočník) {#block_hubs_sensors_get_orientation}
<img src={useBaseUrl('/img/blocks/block_hubs_sensors_get_orientation.svg')} alt="block_hubs_sensors_get_orientation.svg" />
Vráti, ktorá strana hubu je otočená nahor.

- Výstup: `text` alebo `index`
- Hodnoty: `Vpredu`, `Hore`, `Vpravo`, `Zadná strana`, `Dole`, `Vľavo`

### `… orientácia …` (Začiatočník) {#block_hubs_all_sensors_is_orientation_up}
<img src={useBaseUrl('/img/blocks/block_hubs_all_sensors_is_orientation_up.svg')} alt="block_hubs_all_sensors_is_orientation_up.svg" />
Vráti `true`, keď je vybraná strana hubu otočená nahor.

- Možnosti: `Vpredu`, `Hore`, `Vpravo`, `Zadná strana`, `Dole`, `Vľavo`

### `nastaviť … orientácia náklonu na …` (Pokročilý) {#block_hubs_sensors_set_tilt_orientation}
<img src={useBaseUrl('/img/blocks/block_hubs_sensors_set_tilt_orientation.svg')} alt="block_hubs_sensors_set_tilt_orientation.svg" />
Povie hubu, ako je v modeli namontovaný, aby sa náklon a orientácia merali od tejto polohy.

- Možnosti: `Vpredu`, `Hore`, `Vpravo`, `Zadná strana`, `Dole`, `Vľavo`
- Nie je k dispozícii pre Technic Move Hub.

## Senzory na portoch {#sensors-on-ports}

Nižšie uvedené bloky senzorov Technic a BOOST fungujú na City Hube, Technic Hube, BOOST Move Hube a hube MINDSTORMS Robot Inventor (nie SBrick, BuWizz, WeDo 2.0 ani Mould King).

### Ľubovoľné zariadenie na porte {#any-port-device}

#### `… typ zariadenia` (Začiatočník) {#block_hubs_all_motors_port_device_type}
<img src={useBaseUrl('/img/blocks/block_hubs_all_motors_port_device_type.svg')} alt="block_hubs_all_motors_port_device_type.svg" />
Vráti typ zariadenia pripojeného k vybranému portu.

- Huby: všetky huby s portami okrem SBrick, SBrick Plus, BuWizz 2 a Technic Move Hubu.
- Typické použitie: overiť, čo je pripojené, pred spustením blokov pre konkrétne zariadenie.

### Farebný senzor Technic {#technic-color-sensor}

#### Senzor Technic: `nastaviť režim na …` (Pokročilý) {#block_hubs_all_sensors_port_technic_sensor_set_mode}
<img src={useBaseUrl('/img/blocks/block_hubs_all_sensors_port_technic_sensor_set_mode.svg')} alt="block_hubs_all_sensors_port_technic_sensor_set_mode.svg" />
Prepne farebný senzor Technic do vybraného režimu.

- Režimy: `predvolený`, `okolie`
- Zmena režimu môže váš program ovplyvniť nečakaným spôsobom: v režime `okolie` senzor nedokáže čítať farby ani odrazené svetlo.

#### Senzor Technic: `farba …` (Začiatočník) {#block_hubs_all_sensors_port_technic_sensor_color}
<img src={useBaseUrl('/img/blocks/block_hubs_all_sensors_port_technic_sensor_color.svg')} alt="block_hubs_all_sensors_port_technic_sensor_color.svg" />
Vráti farbu, ktorú vidí farebný senzor Technic.

- Výstup: `hodnota` (číslo) alebo `reťazec` (názov farby)

#### Senzor Technic: `je farba …` (Začiatočník) {#block_hubs_all_sensors_port_technic_sensor_when_color_is}
<img src={useBaseUrl('/img/blocks/block_hubs_all_sensors_port_technic_sensor_when_color_is.svg')} alt="block_hubs_all_sensors_port_technic_sensor_when_color_is.svg" />
Vráti `true`, keď farebný senzor Technic vidí vybranú farbu.

#### Senzor Technic: `odrazené svetlo (%)` (Začiatočník) {#block_hubs_all_sensors_port_technic_sensor_reflected_light}
<img src={useBaseUrl('/img/blocks/block_hubs_all_sensors_port_technic_sensor_reflected_light.svg')} alt="block_hubs_all_sensors_port_technic_sensor_reflected_light.svg" />
Vráti, koľko svetla povrch odráža späť do farebného senzora Technic, v percentách.

#### Senzor Technic: `odrazené svetlo …` (Začiatočník) {#block_hubs_all_sensors_port_technic_sensor_when_reflected_light_is}
<img src={useBaseUrl('/img/blocks/block_hubs_all_sensors_port_technic_sensor_when_reflected_light_is.svg')} alt="block_hubs_all_sensors_port_technic_sensor_when_reflected_light_is.svg" />
Vráti `true`, keď odrazené svetlo zodpovedá zvolenému porovnaniu s hodnotou.

- Porovnanie: `<`, `=`, `>`

#### Senzor Technic: `okolité svetlo (%)` (Začiatočník) {#block_hubs_all_sensors_port_technic_sensor_ambient_light}
<img src={useBaseUrl('/img/blocks/block_hubs_all_sensors_port_technic_sensor_ambient_light.svg')} alt="block_hubs_all_sensors_port_technic_sensor_ambient_light.svg" />
Vráti jas okolitého svetla v percentách.

#### Senzor Technic: `okolité svetlo …` (Začiatočník) {#block_hubs_all_sensors_port_technic_sensor_when_ambient_light_is}
<img src={useBaseUrl('/img/blocks/block_hubs_all_sensors_port_technic_sensor_when_ambient_light_is.svg')} alt="block_hubs_all_sensors_port_technic_sensor_when_ambient_light_is.svg" />
Vráti `true`, keď okolité svetlo zodpovedá zvolenému porovnaniu s hodnotou.

- Porovnanie: `<`, `=`, `>`

#### Senzor Technic: `surová hodnota …` (Začiatočník) {#block_hubs_all_sensors_port_technic_sensor_raw_color}
<img src={useBaseUrl('/img/blocks/block_hubs_all_sensors_port_technic_sensor_raw_color.svg')} alt="block_hubs_all_sensors_port_technic_sensor_raw_color.svg" />
Vráti jednu surovú hodnotu farby, ktorú senzor vidí.

- Hodnoty: `červená`, `zelená`, `modrá`, `odtieň (°)` (0–359), `sýtosť (%)`, `jas (%)`
- Senzory: farebný senzor Technic a senzor farby a vzdialenosti BOOST. Na Technic Hube dodáva odtieň a sýtosť samotný senzor a jas sa počíta z červenej, zelenej a modrej.
- Typické použitie: podľa odtieňa rozlíšiť farby, ktoré blok **farba …** nepozná, alebo podobné odtiene.

### Senzor vzdialenosti Technic {#technic-distance-sensor}

#### Senzor Technic: `vzdialenosť …` (Začiatočník) {#block_hubs_all_sensors_port_technic_sensor_distance}
<img src={useBaseUrl('/img/blocks/block_hubs_all_sensors_port_technic_sensor_distance.svg')} alt="block_hubs_all_sensors_port_technic_sensor_distance.svg" />
Vráti vzdialenosť nameranú senzorom vzdialenosti Technic.

- Jednotky: `mm`, `cm`, `palce`, `%`

#### Senzor Technic: `je bližšie ako / ďalej ako / presne na …` (Začiatočník) {#block_hubs_all_sensors_port_technic_sensor_when_distance_is}
<img src={useBaseUrl('/img/blocks/block_hubs_all_sensors_port_technic_sensor_when_distance_is.svg')} alt="block_hubs_all_sensors_port_technic_sensor_when_distance_is.svg" />
Vráti `true`, keď vzdialenosť nameraná senzorom vzdialenosti Technic splní podmienku.

- Porovnanie: `bližšie ako`, `ďalej ako`, `presne na`
- Jednotky: `mm`, `cm`, `palce`, `%`

### Senzor farby a vzdialenosti BOOST {#boost-color-and-distance-sensor}

#### Senzor BOOST: `farba …` (Začiatočník) {#block_hubs_all_sensors_port_boost_sensor_color}
<img src={useBaseUrl('/img/blocks/block_hubs_all_sensors_port_boost_sensor_color.svg')} alt="block_hubs_all_sensors_port_boost_sensor_color.svg" />
Vráti farbu, ktorú vidí senzor farby a vzdialenosti BOOST.

- Výstup: `hodnota` (číslo) alebo `reťazec` (názov farby)

#### Senzor BOOST: `je farba …` (Začiatočník) {#block_hubs_all_sensors_port_boost_sensor_is_color}
<img src={useBaseUrl('/img/blocks/block_hubs_all_sensors_port_boost_sensor_is_color.svg')} alt="block_hubs_all_sensors_port_boost_sensor_is_color.svg" />
Vráti `true`, keď senzor BOOST vidí vybranú farbu.

#### Senzor BOOST: `vzdialenosť …` (Začiatočník) {#block_hubs_all_sensors_port_boost_sensor_distance}
<img src={useBaseUrl('/img/blocks/block_hubs_all_sensors_port_boost_sensor_distance.svg')} alt="block_hubs_all_sensors_port_boost_sensor_distance.svg" />
Vráti vzdialenosť nameranú senzorom farby a vzdialenosti BOOST.

- Jednotky: `%`, `cm`, `palce`

#### Senzor BOOST: `je bližšie ako / ďalej ako / presne na …` (Začiatočník) {#block_hubs_all_sensors_port_boost_sensor_when_distance}
<img src={useBaseUrl('/img/blocks/block_hubs_all_sensors_port_boost_sensor_when_distance.svg')} alt="block_hubs_all_sensors_port_boost_sensor_when_distance.svg" />
Vráti `true`, keď vzdialenosť nameraná senzorom BOOST splní podmienku.

- Porovnanie: `bližšie ako`, `ďalej ako`, `presne na`
- Jednotky: `%`, `cm`, `palce`

#### Senzor BOOST: `odrazené svetlo (%)` (Začiatočník) {#block_hubs_all_sensors_port_boost_sensor_reflected_light}
<img src={useBaseUrl('/img/blocks/block_hubs_all_sensors_port_boost_sensor_reflected_light.svg')} alt="block_hubs_all_sensors_port_boost_sensor_reflected_light.svg" />
Vráti, koľko svetla povrch odráža späť do senzora BOOST, v percentách, v krokoch po 1 %.

- Pre surovú farbu tohto senzora (červená, zelená, modrá, odtieň, sýtosť, jas) použite blok Senzor Technic: **surová hodnota …**, ktorý funguje aj s ním.

#### Senzor BOOST: `odrazené svetlo …` (Začiatočník) {#block_hubs_all_sensors_port_boost_sensor_when_reflected_light_is}
<img src={useBaseUrl('/img/blocks/block_hubs_all_sensors_port_boost_sensor_when_reflected_light_is.svg')} alt="block_hubs_all_sensors_port_boost_sensor_when_reflected_light_is.svg" />
Vráti `true`, keď odrazené svetlo zodpovedá zvolenému porovnaniu s hodnotou.

- Porovnanie: `<`, `=`, `>`

### Senzory WeDo 2.0 {#wedo-2-sensors}

Senzor pohybu a senzor náklonu WeDo 2.0 na hube WeDo 2.0.

#### Senzor WeDo 2.0: `vzdialenosť …` (Začiatočník) {#block_hubs_all_sensors_port_wedo2_sensor_distance}
<img src={useBaseUrl('/img/blocks/block_hubs_all_sensors_port_wedo2_sensor_distance.svg')} alt="block_hubs_all_sensors_port_wedo2_sensor_distance.svg" />
Vráti vzdialenosť nameranú senzorom pohybu WeDo 2.0.

- Jednotky: `%`, `cm`, `palce`
- Huby: WeDo 2.0.

#### Senzor WeDo 2.0: `je bližšie ako / ďalej ako / presne na …` (Začiatočník) {#block_hubs_all_sensors_port_wedo2_sensor_when_distance}
<img src={useBaseUrl('/img/blocks/block_hubs_all_sensors_port_wedo2_sensor_when_distance.svg')} alt="block_hubs_all_sensors_port_wedo2_sensor_when_distance.svg" />
Vráti `true`, keď vzdialenosť nameraná senzorom pohybu WeDo 2.0 splní podmienku.

- Porovnanie: `bližšie ako`, `ďalej ako`, `presne na`
- Jednotky: `%`, `cm`, `palce`
- Huby: WeDo 2.0.

#### Senzor WeDo 2.0: `uhol …` / `smer ako …` (Začiatočník) {#block_hubs_all_sensors_port_wedo2_tilt}
<img src={useBaseUrl('/img/blocks/block_hubs_all_sensors_port_wedo2_tilt.svg')} alt="block_hubs_all_sensors_port_wedo2_tilt.svg" />
Vráti údaje zo senzora náklonu WeDo 2.0: uhol náklonu alebo smer, ktorým je naklonený.

- Uhly: `klonenie`, `náklon`
- Výstup smeru: `text` alebo `číslo`; smery: `neutrálny`, `dopredu`, `dozadu`, `vľavo`, `vpravo`, `neznámy`
- Huby: WeDo 2.0.

## Hub Robot Inventor {#robot-inventor-sensors}

Tieto bloky pochádzajú z aplikácie Robot Inventor a fungujú iba s [hubmi MINDSTORMS Robot Inventor a SPIKE Prime](/docs/Application/Hubs/RobotInventorHub). Nesú ikonu hubu. Ich udalosti (keď hubom zatrasiete, nakloníte ho a podobne) nájdete na stránke [Udalosti](/docs/Application/BlockBuilder/Blocks/Events#robot-inventor-events).

### Senzor sily {#robot-inventor-force-sensor}

#### `je … stlačené / silno stlačený / uvoľnené ?` (Začiatočník) {#block_ri_force_is_pressed}

<img src={useBaseUrl('/img/blocks/block_ri_force_is_pressed.svg')} alt="block_ri_force_is_pressed.svg" />

Skontroluje senzor sily na vybranom porte. `silno stlačený` znamená stlačenie silou väčšou ako 5 newtonov.

#### `… tlak v % / newtonoch` (Začiatočník) {#block_ri_force_value}

<img src={useBaseUrl('/img/blocks/block_ri_force_value.svg')} alt="block_ri_force_value.svg" />

Vráti, ako silno je senzor sily stlačený: v percentách (0–100) alebo v newtonoch (0–10).

### Pohyb hubu {#robot-inventor-motion}

#### `je hub … ?` (Pokročilý) {#block_ri_is_gesture}

<img src={useBaseUrl('/img/blocks/block_ri_is_gesture.svg')} alt="block_ri_is_gesture.svg" />

`true`, ak s hubom práve niekto takto pohol: `poklepaný`, `dvakrát poklepaný`, `zatrasený` (predvolené) alebo `padá`. Gesto sa počíta raz: keď ho niektorý blok prečíta, zmizne.

#### `gesto` (Guru) {#block_ri_gesture}

<img src={useBaseUrl('/img/blocks/block_ri_gesture.svg')} alt="block_ri_gesture.svg" />

Vráti posledné gesto ako text: `tapped`, `doubletapped`, `shake` alebo `freefall`, prípadne prázdnu hodnotu, ak žiadne nebolo.

#### `je … hore?` (Začiatočník) {#block_ri_is_orientation}

<img src={useBaseUrl('/img/blocks/block_ri_is_orientation.svg')} alt="block_ri_is_orientation.svg" />

`true`, ak je táto strana hubu otočená nahor: `predná strana` (svetelná matica), `horná strana`, `pravá strana`, `zadná strana`, `spodná strana` alebo `ľavá strana`.

#### `orientácia` (Guru) {#block_ri_orientation}

<img src={useBaseUrl('/img/blocks/block_ri_orientation.svg')} alt="block_ri_orientation.svg" />

Vráti stranu, ktorá je hore, ako text: `front`, `up`, `rightside`, `back`, `down` alebo `leftside`.

#### `… uhol` (Začiatočník) {#block_ri_angle}

<img src={useBaseUrl('/img/blocks/block_ri_angle.svg')} alt="block_ri_angle.svg" />

Vráti uhol hubu v stupňoch okolo jednej osi: `vybočenie` (otáčanie doľava a doprava ako kompas), `náklon` (predok hore a dole) alebo `rotácia` (klonenie: nakláňanie do strán).

- Typické použitie: viesť robota rovno alebo ho otočiť presne o 90°: vynulujte vybočenie a potom zatáčajte, kým nedosiahne požadovaný uhol.

#### `nastaviť uhol vybočenia na 0` (Začiatočník) {#block_ri_reset_yaw}

<img src={useBaseUrl('/img/blocks/block_ri_reset_yaw.svg')} alt="block_ri_reset_yaw.svg" />

Urobí z aktuálneho smeru hubu novú nulu uhla vybočenia. Blok počká 0,1 s, aby sa ďalšie meranie už počítalo od nej.

#### `uhlová rýchlosť …` (Guru) {#block_ri_angular_velocity}

<img src={useBaseUrl('/img/blocks/block_ri_angular_velocity.svg')} alt="block_ri_angular_velocity.svg" />

Vráti, ako rýchlo sa hub otáča okolo osi `x`, `y` alebo `z` (gyroskop), v stupňoch za sekundu.

#### `zrýchlenie …` (Guru) {#block_ri_acceleration}

<img src={useBaseUrl('/img/blocks/block_ri_acceleration.svg')} alt="block_ri_acceleration.svg" />

Vráti zrýchlenie hubu pozdĺž osi `x`, `y` alebo `z` tak, ako ho hub hlási.

#### `je hub naklonený … ?` (Pokročilý) {#block_ri_is_tilted}

<img src={useBaseUrl('/img/blocks/block_ri_is_tilted.svg')} alt="block_ri_is_tilted.svg" />

`true`, ak je hub naklonený týmto smerom: nahor (v aplikácii `hore`), nadol (`dole`), `doľava`, `doprava` alebo `akýkoľvek` (predvolené). Hub sa považuje za naklonený približne od 12° od vodorovnej polohy; keď je naklonený oboma smermi, rozhoduje väčší náklon.

### Rádio medzi hubmi {#robot-inventor-radio}

Huby Robot Inventor si môžu bezdrôtovo posielať krátke signály, bez MOCPilotu ako sprostredkovateľa. Signál má názov a hodnotu. Rádio má iba firmvér Robot Inventor: hub SPIKE Prime (firmvér SPIKE Legacy aj SPIKE App 3) ho nemá.

#### `vyslať signál hubu … s …` (Guru) {#block_ri_radio_transmit}

<img src={useBaseUrl('/img/blocks/block_ri_radio_transmit.svg')} alt="block_ri_radio_transmit.svg" />

Pošle z tohto hubu hubom v okolí signál so zadaným názvom (predvolene `signal`) a hodnotou (`1`).

#### `prijatý signál … hodnota` (Guru) {#block_ri_radio_value}

<img src={useBaseUrl('/img/blocks/block_ri_radio_value.svg')} alt="block_ri_radio_value.svg" />

Vráti poslednú hodnotu, ktorú tento hub prijal pre signál s týmto názvom, alebo 0, ak zatiaľ žiadna neprišla. Ak chcete reagovať hneď, ako signál príde, použite [keď hub prijme signál](/docs/Application/BlockBuilder/Blocks/Events#block_ri_when_radio).

## Toto zariadenie {#this-device}

Tieto bloky čítajú telefón, tablet alebo počítač, na ktorom beží MOCPilot.

### `zariadenie % batérie` (Začiatočník) {#block_sensors_device_battery_level}
<img src={useBaseUrl('/img/blocks/block_sensors_device_battery_level.svg')} alt="block_sensors_device_battery_level.svg" />
Vráti úroveň batérie zariadenia v percentách.

### `zariadenie … uhol` (Pokročilý) {#block_sensors_device_tilt_sensor_data}
<img src={useBaseUrl('/img/blocks/block_sensors_device_tilt_sensor_data.svg')} alt="block_sensors_device_tilt_sensor_data.svg" />
Vráti uhol náklonu zariadenia.

- Uhly: `klonenie`, `náklon`, `vybočenie`
- Typické použitie: riadiť model nakláňaním telefónu.

### `zariadenie … akcelerometer (m/s²)` (Guru) {#block_sensors_device_accelerometer_sensor_data}
<img src={useBaseUrl('/img/blocks/block_sensors_device_accelerometer_sensor_data.svg')} alt="block_sensors_device_accelerometer_sensor_data.svg" />
Vráti surový údaj akcelerometra zariadenia v jednej osi, v m/s².

- Osi: `x`, `y`, `z`

### `zariadenie … zrýchlenie (m/s²)` (Guru) {#block_sensors_device_acceleration_sensor_data}
<img src={useBaseUrl('/img/blocks/block_sensors_device_acceleration_sensor_data.svg')} alt="block_sensors_device_acceleration_sensor_data.svg" />
Vráti zrýchlenie zariadenia v jednej osi, v m/s².

- Osi: `x`, `y`, `z`

## Časovač {#timer}

### `časovač` (Pokročilý) {#block_sensors_timer_value_float}
<img src={useBaseUrl('/img/blocks/block_sensors_timer_value_float.svg')} alt="block_sensors_timer_value_float.svg" />
Vráti čas od spustenia programu alebo od posledného bloku **resetovať časovač** v sekundách.

### `resetovať časovač` (Pokročilý) {#block_sensors_timer_reset}
<img src={useBaseUrl('/img/blocks/block_sensors_timer_reset.svg')} alt="block_sensors_timer_reset.svg" />
Vynuluje časovač.
