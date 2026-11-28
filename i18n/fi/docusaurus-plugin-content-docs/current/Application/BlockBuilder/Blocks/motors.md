---
id: Motors
title: Moottorit
---

import useBaseUrl from '@docusaurus/useBaseUrl';

# Moottorit {#motors}

Moottorilohkot käynnistävät, pysäyttävät ja asemoivat hubin portteihin kytkettyjä moottoreita ja säätävät niiden liikettä. Luokka näkyy, kun jossakin profiilin hubissa on moottoriportteja. Jokaisessa lohkossa valitaan hubi ja yksi tai useampi portti.

Jotkin lohkot tarvitsevat moottorin, jossa on sisäänrakennettu kiertoanturi (kulma-anturi), kuten Technic-kulmamoottorit, sekä hubin, joka osaa ohjata sitä. Nämä lohkot on merkitty ”kulma-anturilliset moottorit”. Ne eivät ole käytettävissä SBrick-, SBrick Plus-, BuWizz 2-, WeDo 2.0- eikä Mould King -hubeissa. Technic Move Hub toimii myös näiden lohkojen kanssa (sen moottorit ovat portit `A`, `B` ja `C`), ja sillä on lisäksi omat autoprofiilin lohkot: katso [Technic Move Hub](#technic-move-hub) tämän sivun lopussa.

## Moottorien käyttäminen {#running-motors}

:::info Oletusnopeus: 75 %
Jokaisella portilla on nopeus, jota käyttävät lohkot, joilla ei ole omaa nopeussyötettä (**käynnistä moottori**, **aja … ajaksi**, **mene … asemaan**). Se on **75 %**, kunnes **aseta nopeus** -lohko muuttaa sitä, kuten LEGO® SPIKE™- ja Robot Inventor -sovelluksissa. Lohko **pysäytä moottori** ei nollaa sitä: kun on ajettu `aseta nopeus 60` → `käynnistä moottori` → `pysäytä moottori`, seuraava **käynnistä moottori** käy taas 60 %:n nopeudella. Lohkojen nopeussyötteet ovat myös 75, kun ne vedetään paikalleen.

Tämä koskee kaikkia hubeja, joita MOCPilot ohjaa: BuWizz 2, BuWizz 3, LEGO Powered Up -hubit (Technic Hub, City Hub, BOOST Move Hub, Technic Move Hub), WeDo 2.0, SPIKE / Robot Inventor, SBrick ja Mould King 4.0 / 6.0. Myös ohjelmat, joita Robot Inventor- tai SPIKE-hubi ajaa itsenäisesti ohjelmapaikasta, käyttävät 75 %:n nopeutta.
:::

:::info Oletuspysäytys: jarru
Kunnes **aseta moottori … pysähdyksissä** -lohko muuttaa sitä, moottori pysähtyy tavalla **jarru**, kuten LEGO® SPIKE™- ja Robot Inventor -sovelluksissa: lohkojen **aja … ajaksi** ja **mene … asemaan** lopussa sekä lohkolla **pysäytä moottori**. Tämä koskee LEGO Powered Up -hubien kulma-anturillisia moottoreita, Robot Inventor- ja SPIKE-hubeja sekä SBrick-hubia. Yksinkertaiset moottorit ilman kulma-anturia, kuten junamoottorit, pysähtyvät kuten ennenkin. Valitse **pidä asento** tai **vapaa rullaus** lohkolla **aseta moottori … pysähdyksissä**.

LEGO Powered Up -hubeissa (Technic Hub, City Hub, BOOST Move Hub) moottorilohkot odottavat, kunnes hubi ilmoittaa liikkeen valmistuneen, kuten Robot Inventor -hubissa, jotta seuraava lohko ei katkaise liikkeen loppua.
:::

### `aseta nopeus …` (Edistynyt) {#block_hubs_all_motors_port_set_motor_speed}
<img src={useBaseUrl('/img/blocks/block_hubs_all_motors_port_set_motor_speed.svg?v=20261128')} alt="block_hubs_all_motors_port_set_motor_speed.svg" />
Asettaa nopeuden (−100…100 %), jota **käynnistä moottori** ja **aja … ajaksi** käyttävät näissä porteissa. Tämä lohko ei itse käynnistä moottoria. Ilman sitä nopeus on 75 %, eikä pysäytys nollaa sitä.

### `käynnistä moottori …` (Aloittelija) {#block_hubs_all_motors_port_start_motor}
<img src={useBaseUrl('/img/blocks/block_hubs_all_motors_port_start_motor.svg')} alt="block_hubs_all_motors_port_start_motor.svg" />
Käynnistää moottorin valittuun suuntaan **aseta nopeus** -lohkolla asetetulla nopeudella (75 %, jos sitä ei ole asetettu).

- Suunta: myötäpäivään tai vastapäivään

### `käynnistä moottori … % nopeus` (Aloittelija) {#block_hubs_all_motors_port_start_motor_at_speed}
<img src={useBaseUrl('/img/blocks/block_hubs_all_motors_port_start_motor_at_speed.svg?v=20261128')} alt="block_hubs_all_motors_port_start_motor_at_speed.svg" />
Käynnistää moottorin annetulla nopeudella −100…100 %. Negatiivinen nopeus pyörittää sitä toiseen suuntaan.

- Tyypillinen käyttö: ajaminen ohjainsauvalla tai liukusäätimellä: aseta ohjaimen arvo nopeuden paikkaan.

### `pysäytä moottori` (Aloittelija) {#block_hubs_all_motors_port_stop_motor}
<img src={useBaseUrl('/img/blocks/block_hubs_all_motors_port_stop_motor.svg')} alt="block_hubs_all_motors_port_stop_motor.svg" />
Pysäyttää moottorin. Nopeus, joka on asetettu **aseta nopeus** -lohkolla, säilyy: seuraava **käynnistä moottori** käy taas sillä nopeudella.

### `aja … ajaksi …` (Edistynyt) {#block_hubs_all_motors_port_run_for}
<img src={useBaseUrl('/img/blocks/block_hubs_all_motors_port_run_for.svg')} alt="block_hubs_all_motors_port_run_for.svg" />
Pyörittää moottoria valittuun suuntaan tietyn määrän kierroksia, asteita tai sekunteja.

- Suunta: myötäpäivään tai vastapäivään
- Yksiköt: `kierrokset`, `astetta`, `sekunnit`
- Vain kulma-anturilliset moottorit.

### `aja ajan … … % nopeus` (Edistynyt) {#block_hubs_all_motors_port_run_for_at_speed}
<img src={useBaseUrl('/img/blocks/block_hubs_all_motors_port_run_for_at_speed.svg?v=20261128')} alt="block_hubs_all_motors_port_run_for_at_speed.svg" />
Pyörittää moottoria tietyn määrän kierroksia, asteita tai sekunteja annetulla nopeudella.

- Yksiköt: `kierrokset`, `astetta`, `sekunnit`
- Vain kulma-anturilliset moottorit.

## Asento {#position}

### `mene … asemaan …` (Edistynyt) {#block_hubs_all_motors_port_go_to_position}
<img src={useBaseUrl('/img/blocks/block_hubs_all_motors_port_go_to_position.svg')} alt="block_hubs_all_motors_port_go_to_position.svg" />
Kääntää moottorin absoluuttiseen asentoon (moottorin oman nollamerkin suhteen).

- Reitti: `lyhin reitti`, `myötäpäivään`, `vastapäivään`
- Vain kulma-anturilliset moottorit.

### `mene suhteelliseen asentoon … … % nopeus` (Aloittelija) {#block_hubs_all_motors_port_go_to_relative_position}
<img src={useBaseUrl('/img/blocks/block_hubs_all_motors_port_go_to_relative_position.svg?v=20261128')} alt="block_hubs_all_motors_port_go_to_relative_position.svg" />
Kääntää moottorin asentoon, joka lasketaan asteina **aseta suhteellinen sijainti** -lohkolla asetetusta kohdasta.

- Tyypillinen käyttö: servo-ohjaus, jossa ohjainsauvan arvo antaa kulman.
- Vain kulma-anturilliset moottorit; BuWizz 3:lla käytä alla olevaa lohkoa.

### `mene suhteelliseen asentoon …` (BuWizz 3) (Aloittelija) {#block_hubs_buwizz3_motors_port_go_to_relative_position}
<img src={useBaseUrl('/img/blocks/block_hubs_buwizz3_motors_port_go_to_relative_position.svg')} alt="block_hubs_buwizz3_motors_port_go_to_relative_position.svg" />
Yllä olevan lohkon BuWizz 3 -versio ilman nopeussyötettä.

- Hubit: BuWizz 3 kulma-anturillisilla moottoreilla.

### `aseta suhteellinen sijainti …` (Aloittelija) {#block_hubs_all_motors_port_set_relative_position}
<img src={useBaseUrl('/img/blocks/block_hubs_all_motors_port_set_relative_position.svg')} alt="block_hubs_all_motors_port_set_relative_position.svg" />
Määrittää moottorin nykyisen asennon annetuksi arvoksi. Suhteelliset asennot lasketaan siitä.

- Vain kulma-anturilliset moottorit.

### `kalibroi hammasratas … keskusta … astetta …` (Aloittelija) {#block_hubs_all_motors_port_calibrate_steering_rack}
<img src={useBaseUrl('/img/blocks/block_hubs_all_motors_port_calibrate_steering_rack.svg')} alt="block_hubs_all_motors_port_calibrate_steering_rack.svg" />
Etsii ohjaustangon keskikohdan ja liikeradan.

- Moottori kääntää tangon molempiin päihin, mittaa, kuinka pitkälle se pääsee, ja tallentaa tuloksen kahteen paikkoihin asettamaasi muuttujaan: keskiasentoon ja liikealueeseen asteina (keskeltä toiseen päähän). Tanko pysähtyy keskelle, ja siitä kohdasta tulee suhteellinen asento 0: ohjaa lohkolla **mene suhteelliseen asentoon** `alue × ohjainsauva / 100`.
- Ohjauksessa täytyy olla kiinteät mekaaniset rajoittimet molemmissa päissä (tangon tai välityksen pää).
- Vain kulma-anturilliset moottorit.

## Moottorin asetukset {#motor-settings}

### `aseta moottori … pysähdyksissä` (Guru) {#block_hubs_all_motors_port_set_motor_to_at_stop}
<img src={useBaseUrl('/img/blocks/block_hubs_all_motors_port_set_motor_to_at_stop.svg')} alt="block_hubs_all_motors_port_set_motor_to_at_stop.svg" />
Valitsee, mitä moottori tekee pysähtyessään.

- `jarru`: pysähtyy nopeasti. Tämä on oletus, kunnes tämä lohko muuttaa sitä.
- `pidä asento`: pitää aktiivisesti asentonsa (hyödyllinen ohjauksessa).
- `vapaa rullaus`: pyörii vapaasti pysähdyksiin.
- Vain kulma-anturilliset moottorit.

### `ota käyttöön jumiutumisen tunnistus …` (Guru) {#block_hubs_all_motors_port_set_motors_stall_detection}
<img src={useBaseUrl('/img/blocks/block_hubs_all_motors_port_set_motors_stall_detection.svg')} alt="block_hubs_all_motors_port_set_motors_stall_detection.svg" />
Kytkee jumiutumisen tunnistuksen päälle tai pois. Kun se on päällä, jumiin juuttunut moottori luovuttaa eikä jatka työntämistä, joten moottoria odottava lohko voi päättyä.

- Hubit: [MINDSTORMS Robot Inventor](/docs/Application/Hubs/RobotInventorHub) (lohkossa on hubikuvake).

### `aseta kiihtyvyys …` (Guru) {#block_hubs_all_motors_port_set_acceleration}
<img src={useBaseUrl('/img/blocks/block_hubs_all_motors_port_set_acceleration.svg')} alt="block_hubs_all_motors_port_set_acceleration.svg" />
Valitsee, kuinka nopeasti moottori kiihtyy.

- Vaihtoehdot: `oletus`, `nopea`, `tasapainoinen`, `pehmeä`, `hidas`, `erittäin hidas`
- Vain kulma-anturilliset moottorit.

### `aseta hidastuvuus …` (Guru) {#block_hubs_all_motors_port_set_deceleration}
<img src={useBaseUrl('/img/blocks/block_hubs_all_motors_port_set_deceleration.svg')} alt="block_hubs_all_motors_port_set_deceleration.svg" />
Valitsee, kuinka nopeasti moottori hidastuu.

- Vaihtoehdot: `oletus`, `nopea`, `tasapainoinen`, `pehmeä`, `hidas`, `erittäin hidas`
- Vain kulma-anturilliset moottorit.

## Moottorin arvot {#motor-values}

### `sijainti` (Aloittelija) {#block_hubs_all_motors_port_position}
<img src={useBaseUrl('/img/blocks/block_hubs_all_motors_port_position.svg')} alt="block_hubs_all_motors_port_position.svg" />
Palauttaa moottorin absoluuttisen asennon.

- Vain kulma-anturilliset moottorit.

### `suhteellinen sijainti` (Aloittelija) {#block_hubs_all_motors_port_relative_position}
<img src={useBaseUrl('/img/blocks/block_hubs_all_motors_port_relative_position.svg')} alt="block_hubs_all_motors_port_relative_position.svg" />
Palauttaa moottorin suhteellisen asennon asteina.

- Vain kulma-anturilliset moottorit.

### `nopeus` (Aloittelija) {#block_hubs_all_motors_port_speed}
<img src={useBaseUrl('/img/blocks/block_hubs_all_motors_port_speed.svg')} alt="block_hubs_all_motors_port_speed.svg" />
Palauttaa moottorin nykyisen nopeuden.

- Kulma-anturillisella moottorilla (Technic Hub, City Hub, BOOST Move Hub, Technic Move Hub, SPIKE / Robot Inventor, BuWizz 3:n portit 1–4) lohko palauttaa mitatun nopeuden.
- Hubit, joissa ei ole nopeusanturia (BuWizz 2, BuWizz 3:n portit 5–6, WeDo 2.0, SBrick, Mould King), palauttavat nopeuden, jolla portti käy: käynnistyksen jälkeen sen nopeuden ja pysäytyksen jälkeen 0. Pelkkä **aseta nopeus** ei muuta sitä ennen seuraavaa käynnistystä (SBrickissä käynnissä oleva portti ottaa uuden nopeuden heti käyttöön).

### `teho` (Edistynyt) {#block_hubs_all_motors_port_power}
<img src={useBaseUrl('/img/blocks/block_hubs_all_motors_port_power.svg')} alt="block_hubs_all_motors_port_power.svg" />
Palauttaa moottorin nykyisen tehon.

- Hubit: [MINDSTORMS Robot Inventor](/docs/Application/Hubs/RobotInventorHub) (lohkossa on hubikuvake).

## Robot Inventor {#robot-inventor-motors}

Nämä lohkot tulevat Robot Inventor -sovelluksesta ja toimivat vain [MINDSTORMS Robot Inventor- ja SPIKE Prime -hubien](/docs/Application/Hubs/RobotInventorHub) kanssa. Niissä on hubikuvake. Kaksipyöräisen robotin ajamiseen katso [Liike](/docs/Application/BlockBuilder/Blocks/Movement)-lohkot.

### `käynnistä moottori … % teho` (Edistynyt) {#block_ri_motor_start_power}
<img src={useBaseUrl('/img/blocks/block_ri_motor_start_power.svg')} alt="block_ri_motor_start_power.svg" />
Käynnistää valittujen porttien moottorit annetulla teholla väliltä −100–100 % (oletus 75 %). Toisin kuin **käynnistä moottori … % nopeus**, moottori ei pidä säädettyä nopeutta: kuormitettuna se hidastuu kuin moottori ilman kulma-anturia.

### `keskeytyikö moottori?` (Guru) {#block_ri_motor_was_interrupted}
<img src={useBaseUrl('/img/blocks/block_ri_motor_was_interrupted.svg')} alt="block_ri_motor_was_interrupted.svg" />
`true`, jos tämän portin moottorin viimeisin komento ei päättynyt, koska toinen saman portin moottorilohko keskeytti sen.

## Technic Move Hub {#technic-move-hub}

Technic Move Hubia (LEGO® Technic -kauko-ohjattavissa autoissa) voi ohjelmoida kahdella tavalla:

- **Porttilohkot** (yllä olevat moottorilohkot). Hubin kolme sisäänrakennettua moottoria ovat portteja: `A` ja `B` ovat ajomoottorit, `C` on ohjausmoottori. Ne ovat kulma-anturillisia moottoreita, joten kaikki yllä olevat moottorilohkot toimivat niillä paitsi **ota käyttöön jumiutumisen tunnistus** ja **teho**. LEGO-automalleissa `A` pyörii eteenpäin ajettaessa eri suuntaan kuin `B`, ja `C`:n ohjauksessa on päätyrajoittimet: suorita **kalibroi hammasratas** `C`:lle kerran ja ohjaa sitten lohkolla **mene suhteelliseen asentoon** `C`:ssä (0 on keskikohta). Hubin kuusi valoa ovat [valolohkojen](/docs/Application/BlockBuilder/Blocks/Light) portit `1`–`6`, ja sen [kallistus-, kiihtyvyys- ja suuntalohkot](/docs/Application/BlockBuilder/Blocks/Sensors#hub-tilt-and-orientation) toimivat kuten Technic Hubissa.
- **Autoprofiilin lohkot** (alla): ajo, ohjaus, jarru, tehopulssi, valot ja tehotila hubiin ladatun autokokoonpanon kautta. Katso [Technic Move Hubin kokoonpanot](/docs/Application/Hubs/TechnicMoveHubConfigurations).

:::caution Yksi tapa hubia kohden
Profiililohkot ja porttilohkot ohjaavat samoja moottoreita ja valoja: viimeisin komento voittaa, ja profiililohko ottaa moottorit ja valot takaisin. Lohkoeditorin ohjelmatarkistus varoittaa tästä jokaisessa kyseisen hubin porttilohkossa: ”… ohjataan sekä autoprofiilin palikoilla että porttipalikoilla”.
:::

### `käynnistä moottorit … % nopeus` (Aloittelija) {#block_hubs_technicmove_motors_start_motors_at_speed}
<img src={useBaseUrl('/img/blocks/block_hubs_technicmove_motors_start_motors_at_speed.svg?v=20261128')} alt="block_hubs_technicmove_motors_start_motors_at_speed.svg" />
Käynnistää ajomoottorit annetulla nopeudella.

### `tehopulssi` (Aloittelija) {#block_hubs_technicmove_motors_power_pulse}
<img src={useBaseUrl('/img/blocks/block_hubs_technicmove_motors_power_pulse.svg')} alt="block_hubs_technicmove_motors_power_pulse.svg" />
Lähettää ajomoottoreille tehopulssin.

- Tyypillinen käyttö: lyhyt lisäpotku ennen seuraavia lohkoja.

### `pysäytä moottorit` (Aloittelija) {#block_hubs_technicmove_motors_stop_motors}
<img src={useBaseUrl('/img/blocks/block_hubs_technicmove_motors_stop_motors.svg')} alt="block_hubs_technicmove_motors_stop_motors.svg" />
Pysäyttää ajomoottorit.

### `aseta moottorien jarru …` (Aloittelija) {#block_hubs_technicmove_motors_brake}
<img src={useBaseUrl('/img/blocks/block_hubs_technicmove_motors_brake.svg')} alt="block_hubs_technicmove_motors_brake.svg" />
Kytkee ajomoottorien jarrun päälle tai pois.

- Vaihtoehdot: `pois`, `käytössä`

### `aseta ohjausrata …` (Aloittelija) {#block_hubs_technicmove_motors_set_steering_rack_to}
<img src={useBaseUrl('/img/blocks/block_hubs_technicmove_motors_set_steering_rack_to.svg')} alt="block_hubs_technicmove_motors_set_steering_rack_to.svg" />
Kääntää ohjauksen annettuun asentoon.

### `kalibroi ohjausrata` (Aloittelija) {#block_hubs_technicmove_motors_calibrate_steering_rack}
<img src={useBaseUrl('/img/blocks/block_hubs_technicmove_motors_calibrate_steering_rack.svg')} alt="block_hubs_technicmove_motors_calibrate_steering_rack.svg" />
Kalibroi ohjauksen hubin omalla algoritmilla, joka löytää ohjausalueen automaattisesti.

- Ohjauksessa täytyy olla kiinteät mekaaniset rajoittimet (esimerkiksi ohjaustangon päät).
