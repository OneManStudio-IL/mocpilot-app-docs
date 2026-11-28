---
id: Motors
title: Motory
---

import useBaseUrl from '@docusaurus/useBaseUrl';

# Motory {#motors}

Bloky motorov spúšťajú, zastavujú a polohujú motory pripojené k portom hubu a ladia ich pohyb. Kategória sa zobrazí, keď má niektorý hub v profile porty pre motory. V každom bloku vyberáte hub a jeden alebo viac portov.

Niektoré bloky potrebujú motor so vstavaným senzorom otáčania (enkodérom), napríklad uhlové motory Technic, a hub, ktorý ho dokáže riadiť. Tieto bloky sú označené „motory s enkodérom“. Nie sú k dispozícii pre huby SBrick, SBrick Plus, BuWizz 2, WeDo 2.0 a Mould King. Technic Move Hub s týmito blokmi tiež funguje (jeho motory sú porty `A`, `B` a `C`) a má aj vlastné bloky profilu auta: pozrite si [Technic Move Hub](#technic-move-hub) na konci tejto stránky.

## Spúšťanie motorov {#running-motors}

:::info Predvolená rýchlosť: 75 %
Každý port má rýchlosť, ktorú používajú bloky bez vlastného políčka rýchlosti (**spustiť motor**, **spustiť … na**, **ísť … na pozíciu**). Je **75 %**, kým ju blok **nastaviť rýchlosť na** nezmení, rovnako ako v aplikáciách LEGO® SPIKE™ a Robot Inventor. Blok **zastaviť motor** ju neresetuje: po `nastaviť rýchlosť na 60` → `spustiť motor` → `zastaviť motor` beží ďalší **spustiť motor** opäť na 60 %. Políčka rýchlosti v blokoch majú tiež hodnotu 75, keď bloky pretiahnete.

Platí to pre všetky huby, ktoré MOCPilot ovláda: BuWizz 2, BuWizz 3, huby LEGO Powered Up (Technic Hub, City Hub, BOOST Move Hub, Technic Move Hub), WeDo 2.0, SPIKE / Robot Inventor, SBrick a Mould King 4.0 / 6.0. Programy, ktoré hub Robot Inventor alebo SPIKE spúšťa sám zo slotu, tiež používajú 75 %.
:::

:::info Predvolené zastavenie: brzda
Kým to blok **nastaviť motor na … pri zastavení** nezmení, motor zastavuje režimom **brzda**, rovnako ako v aplikáciách LEGO® SPIKE™ a Robot Inventor: na konci blokov **spustiť … na** a **ísť … na pozíciu** a pri bloku **zastaviť motor**. Platí to pre motory s enkodérom na huboch LEGO Powered Up, pre huby Robot Inventor a SPIKE a pre SBrick. Jednoduché motory bez enkodéra, napríklad vlakové motory, zastavujú ako predtým. Režim **držať polohu** alebo **dobeh** zvolíte blokom **nastaviť motor na … pri zastavení**.

Na huboch LEGO Powered Up (Technic Hub, City Hub, BOOST Move Hub) bloky motorov čakajú, kým hub ohlási dokončenie pohybu, rovnako ako na hube Robot Inventor, takže ďalší blok neodreže koniec pohybu.
:::

### `nastaviť rýchlosť na …` (Pokročilý) {#block_hubs_all_motors_port_set_motor_speed}
<img src={useBaseUrl('/img/blocks/block_hubs_all_motors_port_set_motor_speed.svg?v=20261128')} alt="block_hubs_all_motors_port_set_motor_speed.svg" />
Nastaví rýchlosť (od −100 do 100 %), ktorú na týchto portoch používajú bloky **spustiť motor** a **spustiť … na**. Samotný blok motor nespustí. Bez neho je rýchlosť 75 % a zastavenie ju neresetuje.

### `spustiť motor …` (Začiatočník) {#block_hubs_all_motors_port_start_motor}
<img src={useBaseUrl('/img/blocks/block_hubs_all_motors_port_start_motor.svg')} alt="block_hubs_all_motors_port_start_motor.svg" />
Spustí motor vo vybranom smere rýchlosťou nastavenou blokom **nastaviť rýchlosť na** (75 %, ak nebola nastavená).

- Smer: v smere alebo proti smeru hodinových ručičiek

### `spustiť motor na … % rýchlosť` (Začiatočník) {#block_hubs_all_motors_port_start_motor_at_speed}
<img src={useBaseUrl('/img/blocks/block_hubs_all_motors_port_start_motor_at_speed.svg?v=20261128')} alt="block_hubs_all_motors_port_start_motor_at_speed.svg" />
Spustí motor zadanou rýchlosťou od −100 do 100 %. Záporná rýchlosť ho točí opačne.

- Typické použitie: jazda joystickom alebo posuvníkom: hodnotu ovládača vložte do políčka rýchlosti.

### `zastaviť motor` (Začiatočník) {#block_hubs_all_motors_port_stop_motor}
<img src={useBaseUrl('/img/blocks/block_hubs_all_motors_port_stop_motor.svg')} alt="block_hubs_all_motors_port_stop_motor.svg" />
Zastaví motor. Rýchlosť nastavená blokom **nastaviť rýchlosť na** zostáva: ďalší **spustiť motor** ňou opäť pobeží.

### `spustiť … na …` (Pokročilý) {#block_hubs_all_motors_port_run_for}
<img src={useBaseUrl('/img/blocks/block_hubs_all_motors_port_run_for.svg')} alt="block_hubs_all_motors_port_run_for.svg" />
Točí motor vo vybranom smere zadaný počet otáčok, stupňov alebo sekúnd.

- Smer: v smere alebo proti smeru hodinových ručičiek
- Jednotky: `otáčky`, `stupne`, `sekundy`
- Iba motory s enkodérom.

### `spustiť na … na … % rýchlosť` (Pokročilý) {#block_hubs_all_motors_port_run_for_at_speed}
<img src={useBaseUrl('/img/blocks/block_hubs_all_motors_port_run_for_at_speed.svg?v=20261128')} alt="block_hubs_all_motors_port_run_for_at_speed.svg" />
Točí motor zadaný počet otáčok, stupňov alebo sekúnd zadanou rýchlosťou.

- Jednotky: `otáčky`, `stupne`, `sekundy`
- Iba motory s enkodérom.

## Poloha {#position}

### `ísť … na pozíciu …` (Pokročilý) {#block_hubs_all_motors_port_go_to_position}
<img src={useBaseUrl('/img/blocks/block_hubs_all_motors_port_go_to_position.svg')} alt="block_hubs_all_motors_port_go_to_position.svg" />
Natočí motor do absolútnej polohy (vlastnej nulovej značky motora).

- Dráha: `najkratšia cesta`, `v smere hodinových ručičiek`, `proti smeru hodinových ručičiek`
- Iba motory s enkodérom.

### `ísť na relatívnu pozíciu … na … % rýchlosť` (Začiatočník) {#block_hubs_all_motors_port_go_to_relative_position}
<img src={useBaseUrl('/img/blocks/block_hubs_all_motors_port_go_to_relative_position.svg?v=20261128')} alt="block_hubs_all_motors_port_go_to_relative_position.svg" />
Natočí motor do polohy v stupňoch, počítanej od bodu nastaveného blokom **nastaviť relatívnu polohu**.

- Typické použitie: riadenie servom, pri ktorom hodnota joysticku určuje uhol.
- Iba motory s enkodérom; na BuWizz 3 použite blok nižšie.

### `ísť na relatívnu pozíciu …` (BuWizz 3) (Začiatočník) {#block_hubs_buwizz3_motors_port_go_to_relative_position}
<img src={useBaseUrl('/img/blocks/block_hubs_buwizz3_motors_port_go_to_relative_position.svg')} alt="block_hubs_buwizz3_motors_port_go_to_relative_position.svg" />
Verzia predchádzajúceho bloku pre BuWizz 3, bez vstupu rýchlosti.

- Huby: BuWizz 3, s motormi s enkodérom.

### `nastaviť relatívnu polohu …` (Začiatočník) {#block_hubs_all_motors_port_set_relative_position}
<img src={useBaseUrl('/img/blocks/block_hubs_all_motors_port_set_relative_position.svg')} alt="block_hubs_all_motors_port_set_relative_position.svg" />
Vyhlási aktuálnu polohu motora za zadanú hodnotu. Relatívne polohy sa počítajú od nej.

- Iba motory s enkodérom.

### `kalibrovať hrebeň … stred … stupne …` (Začiatočník) {#block_hubs_all_motors_port_calibrate_steering_rack}
<img src={useBaseUrl('/img/blocks/block_hubs_all_motors_port_calibrate_steering_rack.svg')} alt="block_hubs_all_motors_port_calibrate_steering_rack.svg" />
Zistí stred a rozsah pohybu hrebeňa riadenia.

- Motor otočí hrebeň k obom koncom, zmeria, kam až dosiahne, a výsledok uloží do dvoch premenných, ktoré vložíte do políčok: polohu stredu a rozsah v stupňoch (od stredu k jednému koncu). Hrebeň zastaví v strede a tento bod sa stane relatívnou polohou 0: riaďte pomocou **ísť na relatívnu pozíciu** `rozsah × joystick / 100`.
- Riadenie musí mať na oboch koncoch pevné mechanické dorazy (koniec hrebeňa alebo prevodu).
- Iba motory s enkodérom.

## Nastavenia motora {#motor-settings}

### `nastaviť motor na … pri zastavení` (Guru) {#block_hubs_all_motors_port_set_motor_to_at_stop}
<img src={useBaseUrl('/img/blocks/block_hubs_all_motors_port_set_motor_to_at_stop.svg')} alt="block_hubs_all_motors_port_set_motor_to_at_stop.svg" />
Určí, čo motor urobí, keď sa zastaví.

- `brzda`: rýchlo zastaví. Je to predvolené nastavenie, kým ho tento blok nezmení.
- `držať polohu`: aktívne drží svoju polohu (užitočné pri riadení).
- `dobeh`: voľne dobehne.
- Iba motory s enkodérom.

### `zapnúť detekciu zaseknutia …` (Guru) {#block_hubs_all_motors_port_set_motors_stall_detection}
<img src={useBaseUrl('/img/blocks/block_hubs_all_motors_port_set_motors_stall_detection.svg')} alt="block_hubs_all_motors_port_set_motors_stall_detection.svg" />
Zapne alebo vypne detekciu zaseknutia. Keď je zapnutá, zablokovaný motor to vzdá namiesto toho, aby ďalej tlačil, takže blok, ktorý na motor čaká, môže skončiť.

- Huby: [MINDSTORMS Robot Inventor](/docs/Application/Hubs/RobotInventorHub) (blok nesie ikonu hubu).

### `nastaviť zrýchlenie na …` (Guru) {#block_hubs_all_motors_port_set_acceleration}
<img src={useBaseUrl('/img/blocks/block_hubs_all_motors_port_set_acceleration.svg')} alt="block_hubs_all_motors_port_set_acceleration.svg" />
Určí, ako rýchlo motor zrýchľuje.

- Možnosti: `predvolený`, `rýchly`, `vyvážený`, `hladký`, `pomalý`, `veľmi pomalý`
- Iba motory s enkodérom.

### `nastaviť spomalenie na …` (Guru) {#block_hubs_all_motors_port_set_deceleration}
<img src={useBaseUrl('/img/blocks/block_hubs_all_motors_port_set_deceleration.svg')} alt="block_hubs_all_motors_port_set_deceleration.svg" />
Určí, ako rýchlo motor spomaľuje.

- Možnosti: `predvolený`, `rýchly`, `vyvážený`, `hladký`, `pomalý`, `veľmi pomalý`
- Iba motory s enkodérom.

## Hodnoty motora {#motor-values}

### `poloha` (Začiatočník) {#block_hubs_all_motors_port_position}
<img src={useBaseUrl('/img/blocks/block_hubs_all_motors_port_position.svg')} alt="block_hubs_all_motors_port_position.svg" />
Vráti absolútnu polohu motora.

- Iba motory s enkodérom.

### `relatívna poloha` (Začiatočník) {#block_hubs_all_motors_port_relative_position}
<img src={useBaseUrl('/img/blocks/block_hubs_all_motors_port_relative_position.svg')} alt="block_hubs_all_motors_port_relative_position.svg" />
Vráti relatívnu polohu motora v stupňoch.

- Iba motory s enkodérom.

### `rýchlosť` (Začiatočník) {#block_hubs_all_motors_port_speed}
<img src={useBaseUrl('/img/blocks/block_hubs_all_motors_port_speed.svg')} alt="block_hubs_all_motors_port_speed.svg" />
Vráti aktuálnu rýchlosť motora.

- S motorom s enkodérom (na Technic Hub, City Hub, BOOST Move Hub, Technic Move Hub, SPIKE / Robot Inventor, portoch 1–4 BuWizz 3) blok vráti nameranú rýchlosť.
- Huby bez senzora rýchlosti (BuWizz 2, porty 5–6 BuWizz 3, WeDo 2.0, SBrick, Mould King) vracajú rýchlosť, ktorou port beží: rýchlosť po spustení a 0 po zastavení. Samotný blok **nastaviť rýchlosť na** ju nezmení až do ďalšieho spustenia (na SBrick bežiaci port prevezme novú rýchlosť okamžite).

### `výkon` (Pokročilý) {#block_hubs_all_motors_port_power}
<img src={useBaseUrl('/img/blocks/block_hubs_all_motors_port_power.svg')} alt="block_hubs_all_motors_port_power.svg" />
Vráti aktuálny výkon motora.

- Huby: [MINDSTORMS Robot Inventor](/docs/Application/Hubs/RobotInventorHub) (blok nesie ikonu hubu).

## Robot Inventor {#robot-inventor-motors}

Tieto bloky pochádzajú z aplikácie Robot Inventor a fungujú iba s [hubmi MINDSTORMS Robot Inventor a SPIKE Prime](/docs/Application/Hubs/RobotInventorHub). Nesú ikonu hubu. Na riadenie dvojkolesového robota slúžia bloky [Pohyb](/docs/Application/BlockBuilder/Blocks/Movement).

### `spustiť motor na … % výkon` (Pokročilý) {#block_ri_motor_start_power}
<img src={useBaseUrl('/img/blocks/block_ri_motor_start_power.svg')} alt="block_ri_motor_start_power.svg" />
Spustí motory na vybraných portoch zadaným výkonom, od −100 do 100 % (predvolene 75 %). Na rozdiel od bloku **spustiť motor na … % rýchlosť** motor neudržiava regulovanú rýchlosť: pod záťažou spomalí ako motor bez enkodéra.

### `bol motor prerušený?` (Guru) {#block_ri_motor_was_interrupted}
<img src={useBaseUrl('/img/blocks/block_ri_motor_was_interrupted.svg')} alt="block_ri_motor_was_interrupted.svg" />
`true`, ak posledný príkaz motora na tomto porte nedobehol do konca, pretože ho prerušil iný blok motora na rovnakom porte.

## Technic Move Hub {#technic-move-hub}

Technic Move Hub (v diaľkovo ovládaných autách LEGO® Technic) sa dá programovať dvoma spôsobmi:

- **Bloky pre porty** (vyššie uvedené bloky motorov). Tri vstavané motory hubu sú porty: `A` a `B` sú hnacie motory, `C` je motor riadenia. Sú to motory s enkodérom, takže na nich fungujú všetky vyššie uvedené bloky motorov okrem **zapnúť detekciu zaseknutia** a **výkon**. V modeloch áut LEGO sa `A` pri jazde dopredu otáča opačne ako `B` a riadenie na `C` má dorazy: raz spustite **kalibrovať hrebeň** na `C` a potom riaďte pomocou **ísť na relatívnu pozíciu** na `C` (0 je stred). Šesť svetiel hubu sú porty `1`–`6` [blokov svetla](/docs/Application/BlockBuilder/Blocks/Light) a bloky [náklonu, zrýchlenia a orientácie](/docs/Application/BlockBuilder/Blocks/Sensors#hub-tilt-and-orientation) fungujú rovnako ako na Technic Hube.
- **Bloky profilu auta** (nižšie): pohon, riadenie, brzda, výkonový impulz, svetlá a režim napájania, cez konfiguráciu auta nahratú do hubu. Pozrite si [Konfigurácie Technic Move Hubu](/docs/Application/Hubs/TechnicMoveHubConfigurations).

:::caution Jeden spôsob na hub
Bloky profilu a bloky pre porty ovládajú tie isté motory a svetlá: platí posledný príkaz a blok profilu si motory a svetlá vezme späť. Kontrola programu v editore blokov na to upozorní pri každom bloku pre port tohto hubu: „… je ovládaný blokmi profilu auta aj blokmi portov“.
:::

### `spustiť motory pri … % rýchlosť` (Začiatočník) {#block_hubs_technicmove_motors_start_motors_at_speed}
<img src={useBaseUrl('/img/blocks/block_hubs_technicmove_motors_start_motors_at_speed.svg?v=20261128')} alt="block_hubs_technicmove_motors_start_motors_at_speed.svg" />
Spustí hnacie motory zadanou rýchlosťou.

### `výkonový impulz` (Začiatočník) {#block_hubs_technicmove_motors_power_pulse}
<img src={useBaseUrl('/img/blocks/block_hubs_technicmove_motors_power_pulse.svg')} alt="block_hubs_technicmove_motors_power_pulse.svg" />
Pošle hnacím motorom výkonový impulz.

- Typické použitie: krátke zosilnenie pred ďalšími blokmi.

### `zastaviť motory` (Začiatočník) {#block_hubs_technicmove_motors_stop_motors}
<img src={useBaseUrl('/img/blocks/block_hubs_technicmove_motors_stop_motors.svg')} alt="block_hubs_technicmove_motors_stop_motors.svg" />
Zastaví hnacie motory.

### `nastaviť brzdu motorov …` (Začiatočník) {#block_hubs_technicmove_motors_brake}
<img src={useBaseUrl('/img/blocks/block_hubs_technicmove_motors_brake.svg')} alt="block_hubs_technicmove_motors_brake.svg" />
Zapne alebo vypne brzdu hnacích motorov.

- Možnosti: `vyp.`, `zap.`

### `nastaviť riadiaci rám na …` (Začiatočník) {#block_hubs_technicmove_motors_set_steering_rack_to}
<img src={useBaseUrl('/img/blocks/block_hubs_technicmove_motors_set_steering_rack_to.svg')} alt="block_hubs_technicmove_motors_set_steering_rack_to.svg" />
Natočí riadenie do zadanej polohy.

### `kalibrovať riadiaci rám` (Začiatočník) {#block_hubs_technicmove_motors_calibrate_steering_rack}
<img src={useBaseUrl('/img/blocks/block_hubs_technicmove_motors_calibrate_steering_rack.svg')} alt="block_hubs_technicmove_motors_calibrate_steering_rack.svg" />
Kalibruje riadenie vlastným algoritmom hubu, ktorý automaticky nájde rozsah riadenia.

- Riadenie musí mať pevné mechanické dorazy (napríklad konce hrebeňa riadenia).
