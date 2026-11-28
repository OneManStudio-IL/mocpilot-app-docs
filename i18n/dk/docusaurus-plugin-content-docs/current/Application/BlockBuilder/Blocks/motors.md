---
id: Motors
title: Motorer
---

import useBaseUrl from '@docusaurus/useBaseUrl';

# Motorer {#motors}

Motorblokke starter, stopper og positionerer motorer, der er tilsluttet hubbens porte, og justerer, hvordan de bevæger sig. Kategorien vises, når en hub i profilen har motorporte. I hver blok vælger du hubben og en eller flere porte.

Nogle blokke kræver en motor med indbygget rotationssensor (encoder), for eksempel Technic-vinkelmotorerne, og en hub, der kan styre den. Disse blokke er markeret med »encodermotorer«. De er ikke tilgængelige for SBrick, SBrick Plus, BuWizz 2, WeDo 2.0 og Mould King-hubs. Technic Move Hub virker også med disse blokke (dens motorer er portene `A`, `B` og `C`) og har desuden sine egne bilprofilblokke: se [Technic Move Hub](#technic-move-hub) sidst på denne side.

## Kør motorer {#running-motors}

:::info Standardhastighed: 75 %
Hver port har en hastighed, som blokkene uden deres eget hastighedsinput bruger (**start motor**, **kør … i**, **gå … til position**). Den er **75 %**, indtil **indstil hastighed til** ændrer den, ligesom i appene LEGO® SPIKE™ og Robot Inventor. Blokken **stop motor** nulstiller den ikke: efter `indstil hastighed til 60` → `start motor` → `stop motor` kører den næste **start motor** igen ved 60 %. Blokkenes hastighedsinput er også 75, når du trækker dem ind.

Det gælder alle hubs, som MOCPilot styrer: BuWizz 2, BuWizz 3, LEGO Powered Up-hubbene (Technic Hub, City Hub, BOOST Move Hub, Technic Move Hub), WeDo 2.0, SPIKE / Robot Inventor, SBrick og Mould King 4.0 / 6.0. Programmer, som Robot Inventor- eller SPIKE-hubben selv kører fra en programplads, bruger også 75 %.
:::

:::info Standardstop: bremse
Indtil **indstil motor til … ved stop** ændrer det, stopper en motor med **bremse**, ligesom i appene LEGO® SPIKE™ og Robot Inventor: i slutningen af **kør … i** og **gå … til position** og med **stop motor**. Det gælder encodermotorer på LEGO Powered Up-hubbene, Robot Inventor- og SPIKE-hubbene og SBrick. Simple motorer uden encoder, for eksempel togmotorer, stopper som før. Vælg **hold position** eller **rulle frit** med **indstil motor til … ved stop**.

På LEGO Powered Up-hubbene (Technic Hub, City Hub, BOOST Move Hub) venter motorblokkene, indtil hubben melder, at bevægelsen er færdig, ligesom på Robot Inventor-hubben, så den næste blok ikke afbryder slutningen af bevægelsen.
:::

### `indstil hastighed til …` (Avanceret) {#block_hubs_all_motors_port_set_motor_speed}
<img src={useBaseUrl('/img/blocks/block_hubs_all_motors_port_set_motor_speed.svg?v=20261128')} alt="block_hubs_all_motors_port_set_motor_speed.svg" />
Indstiller den hastighed (fra −100 til 100 %), som **start motor** og **kør … i** bruger på disse porte. Blokken starter ikke selv motoren. Uden den er hastigheden 75 %, og et stop nulstiller den ikke.

### `start motor …` (Begynder) {#block_hubs_all_motors_port_start_motor}
<img src={useBaseUrl('/img/blocks/block_hubs_all_motors_port_start_motor.svg')} alt="block_hubs_all_motors_port_start_motor.svg" />
Starter motoren i den valgte retning med den hastighed, der er indstillet med **indstil hastighed til** (75 %, hvis den ikke er indstillet).

- Retning: med uret eller mod uret

### `start motor ved … % hastighed` (Begynder) {#block_hubs_all_motors_port_start_motor_at_speed}
<img src={useBaseUrl('/img/blocks/block_hubs_all_motors_port_start_motor_at_speed.svg?v=20261128')} alt="block_hubs_all_motors_port_start_motor_at_speed.svg" />
Starter motoren med den angivne hastighed fra −100 til 100 %. En negativ hastighed får den til at dreje den anden vej.

- Typisk brug: kør med et joystick eller en skyder – sæt kontrollens værdi ind i hastighedsfeltet.

### `stop motor` (Begynder) {#block_hubs_all_motors_port_stop_motor}
<img src={useBaseUrl('/img/blocks/block_hubs_all_motors_port_stop_motor.svg')} alt="block_hubs_all_motors_port_stop_motor.svg" />
Stopper motoren. Hastigheden, der er indstillet med **indstil hastighed til**, bevares: den næste **start motor** kører med den igen.

### `kør … i …` (Avanceret) {#block_hubs_all_motors_port_run_for}
<img src={useBaseUrl('/img/blocks/block_hubs_all_motors_port_run_for.svg')} alt="block_hubs_all_motors_port_run_for.svg" />
Kører motoren i den valgte retning et antal rotationer, grader eller sekunder.

- Retning: med uret eller mod uret
- Enheder: `rotationer`, `grader`, `sekunder`
- Kun encodermotorer.

### `kør i … ved … % hastighed` (Avanceret) {#block_hubs_all_motors_port_run_for_at_speed}
<img src={useBaseUrl('/img/blocks/block_hubs_all_motors_port_run_for_at_speed.svg?v=20261128')} alt="block_hubs_all_motors_port_run_for_at_speed.svg" />
Kører motoren et antal rotationer, grader eller sekunder med den angivne hastighed.

- Enheder: `rotationer`, `grader`, `sekunder`
- Kun encodermotorer.

## Position {#position}

### `gå … til position …` (Avanceret) {#block_hubs_all_motors_port_go_to_position}
<img src={useBaseUrl('/img/blocks/block_hubs_all_motors_port_go_to_position.svg')} alt="block_hubs_all_motors_port_go_to_position.svg" />
Drejer motoren til en absolut position (motorens eget nulmærke).

- Vej: `korteste vej`, `med uret`, `mod uret`
- Kun encodermotorer.

### `gå til relativ position … ved … % hastighed` (Begynder) {#block_hubs_all_motors_port_go_to_relative_position}
<img src={useBaseUrl('/img/blocks/block_hubs_all_motors_port_go_to_relative_position.svg?v=20261128')} alt="block_hubs_all_motors_port_go_to_relative_position.svg" />
Drejer motoren til en position i grader, regnet fra det punkt, der er indstillet med **indstil relativ position**.

- Typisk brug: styring med en servo, hvor joystickets værdi giver vinklen.
- Kun encodermotorer; på BuWizz 3 bruger du blokken nedenfor.

### `gå til relativ position …` (BuWizz 3) (Begynder) {#block_hubs_buwizz3_motors_port_go_to_relative_position}
<img src={useBaseUrl('/img/blocks/block_hubs_buwizz3_motors_port_go_to_relative_position.svg')} alt="block_hubs_buwizz3_motors_port_go_to_relative_position.svg" />
BuWizz 3-udgaven af blokken ovenfor uden hastighedsinput.

- Hubs: BuWizz 3 med encodermotorer.

### `indstil relativ position …` (Begynder) {#block_hubs_all_motors_port_set_relative_position}
<img src={useBaseUrl('/img/blocks/block_hubs_all_motors_port_set_relative_position.svg')} alt="block_hubs_all_motors_port_set_relative_position.svg" />
Erklærer motorens aktuelle position for at være den angivne værdi. Relative positioner regnes fra den.

- Kun encodermotorer.

### `kalibrer tandstang … center … grader …` (Begynder) {#block_hubs_all_motors_port_calibrate_steering_rack}
<img src={useBaseUrl('/img/blocks/block_hubs_all_motors_port_calibrate_steering_rack.svg')} alt="block_hubs_all_motors_port_calibrate_steering_rack.svg" />
Finder midten og vandringen for en styretandstang.

- Motoren drejer tandstangen til begge ender, måler, hvor langt den kan komme, og lægger resultatet i de to variabler, du sætter ind i felterne: midterpositionen og området i grader (fra midten til den ene ende). Tandstangen stopper i midten, og det punkt bliver relativ position 0: styr med **gå til relativ position** `område × joystick / 100`.
- Styretøjet skal have faste mekaniske stop i begge ender (enden af tandstangen eller gearingen).
- Kun encodermotorer.

## Motorindstillinger {#motor-settings}

### `indstil motor til … ved stop` (Guru) {#block_hubs_all_motors_port_set_motor_to_at_stop}
<img src={useBaseUrl('/img/blocks/block_hubs_all_motors_port_set_motor_to_at_stop.svg')} alt="block_hubs_all_motors_port_set_motor_to_at_stop.svg" />
Vælger, hvad motoren gør, når den stopper.

- `bremse`: stopper hurtigt. Det er standarden, indtil denne blok ændrer det.
- `hold position`: holder aktivt sin position (nyttigt til styring).
- `rulle frit`: løber frit ud.
- Kun encodermotorer.

### `tænd for blokering registrering …` (Guru) {#block_hubs_all_motors_port_set_motors_stall_detection}
<img src={useBaseUrl('/img/blocks/block_hubs_all_motors_port_set_motors_stall_detection.svg')} alt="block_hubs_all_motors_port_set_motors_stall_detection.svg" />
Slår blokeringsregistrering til eller fra. Når den er slået til, giver en blokeret motor op i stedet for at blive ved med at skubbe, så en blok, der venter på motoren, kan blive færdig.

- Hubs: [MINDSTORMS Robot Inventor](/docs/Application/Hubs/RobotInventorHub) (blokken har hub-ikonet).

### `indstil acceleration til …` (Guru) {#block_hubs_all_motors_port_set_acceleration}
<img src={useBaseUrl('/img/blocks/block_hubs_all_motors_port_set_acceleration.svg')} alt="block_hubs_all_motors_port_set_acceleration.svg" />
Vælger, hvor hurtigt motoren kommer op i fart.

- Valg: `standard`, `hurtig`, `balanceret`, `jævn`, `langsom`, `meget langsom`
- Kun encodermotorer.

### `indstil deceleration til …` (Guru) {#block_hubs_all_motors_port_set_deceleration}
<img src={useBaseUrl('/img/blocks/block_hubs_all_motors_port_set_deceleration.svg')} alt="block_hubs_all_motors_port_set_deceleration.svg" />
Vælger, hvor hurtigt motoren sænker farten.

- Valg: `standard`, `hurtig`, `balanceret`, `jævn`, `langsom`, `meget langsom`
- Kun encodermotorer.

## Motorværdier {#motor-values}

### `position` (Begynder) {#block_hubs_all_motors_port_position}
<img src={useBaseUrl('/img/blocks/block_hubs_all_motors_port_position.svg')} alt="block_hubs_all_motors_port_position.svg" />
Returnerer motorens absolutte position.

- Kun encodermotorer.

### `relativ position` (Begynder) {#block_hubs_all_motors_port_relative_position}
<img src={useBaseUrl('/img/blocks/block_hubs_all_motors_port_relative_position.svg')} alt="block_hubs_all_motors_port_relative_position.svg" />
Returnerer motorens relative position i grader.

- Kun encodermotorer.

### `hastighed` (Begynder) {#block_hubs_all_motors_port_speed}
<img src={useBaseUrl('/img/blocks/block_hubs_all_motors_port_speed.svg')} alt="block_hubs_all_motors_port_speed.svg" />
Returnerer motorens aktuelle hastighed.

- Med en encodermotor (på Technic Hub, City Hub, BOOST Move Hub, Technic Move Hub, SPIKE / Robot Inventor, BuWizz 3 port 1–4) returnerer blokken den målte hastighed.
- Hubs uden hastighedssensor (BuWizz 2, BuWizz 3 port 5–6, WeDo 2.0, SBrick, Mould King) returnerer den hastighed, porten kører med: hastigheden efter en start og 0 efter et stop. Blokken **indstil hastighed til** alene ændrer den ikke før næste start (på SBrick tager en kørende port den nye hastighed med det samme).

### `effekt` (Avanceret) {#block_hubs_all_motors_port_power}
<img src={useBaseUrl('/img/blocks/block_hubs_all_motors_port_power.svg')} alt="block_hubs_all_motors_port_power.svg" />
Returnerer motorens aktuelle effekt.

- Hubs: [MINDSTORMS Robot Inventor](/docs/Application/Hubs/RobotInventorHub) (blokken har hub-ikonet).

## Robot Inventor {#robot-inventor-motors}

Disse blokke kommer fra Robot Inventor-appen og virker kun med [hubbene fra MINDSTORMS Robot Inventor og SPIKE Prime](/docs/Application/Hubs/RobotInventorHub). De har hub-ikonet. Brug blokkene i [Bevægelse](/docs/Application/BlockBuilder/Blocks/Movement) til at køre en tohjulet robot.

### `start motor ved … % effekt` (Avanceret) {#block_ri_motor_start_power}
<img src={useBaseUrl('/img/blocks/block_ri_motor_start_power.svg')} alt="block_ri_motor_start_power.svg" />
Starter motorerne på de valgte porte med den angivne effekt fra −100 til 100 % (standard 75 %). I modsætning til **start motor ved … % hastighed** holder motoren ikke en reguleret hastighed: Under belastning sænker den farten som en motor uden encoder.

### `blev motoren afbrudt?` (Guru) {#block_ri_motor_was_interrupted}
<img src={useBaseUrl('/img/blocks/block_ri_motor_was_interrupted.svg')} alt="block_ri_motor_was_interrupted.svg" />
`true`, hvis den sidste kommando til motoren på denne port ikke blev fuldført, fordi en anden motorblok på samme port afbrød den.

## Technic Move Hub {#technic-move-hub}

Technic Move Hub (i de fjernstyrede LEGO® Technic-biler) kan programmeres på to måder:

- **Portblokke** (motorblokkene ovenfor). Hubbens tre indbyggede motorer er porte: `A` og `B` er drivmotorerne, `C` er styremotoren. De er encodermotorer, så alle motorblokkene ovenfor virker på dem undtagen **tænd for blokering registrering** og **effekt**. I LEGO-bilmodellerne drejer `A` den modsatte vej af `B` for at køre fremad, og styringen på `C` har endestop: Kør **kalibrer tandstang** på `C` én gang, og styr derefter med **gå til relativ position** på `C` (0 er midten). Hubbens seks lys er portene `1`–`6` i [lysblokkene](/docs/Application/BlockBuilder/Blocks/Light), og dens blokke til [hældning, acceleration og orientering](/docs/Application/BlockBuilder/Blocks/Sensors#hub-tilt-and-orientation) virker som på Technic Hub.
- **Bilprofilblokke** (nedenfor): kørsel, styring, bremse, kraftimpuls, lys og effekttilstand via den bilkonfiguration, der er indlæst i hubben. Se [Technic Move Hub-konfigurationer](/docs/Application/Hubs/TechnicMoveHubConfigurations).

:::caution Brug én måde pr. hub
Profilblokkene og portblokkene styrer de samme motorer og lys: Den sidste kommando vinder, og en profilblok tager motorerne og lysene tilbage. Programkontrollen i blokeditoren advarer om det på hver portblok for den hub: »… styres både af blokkene i bilprofilen og af portblokke«.
:::

### `start motorer ved … % hastighed` (Begynder) {#block_hubs_technicmove_motors_start_motors_at_speed}
<img src={useBaseUrl('/img/blocks/block_hubs_technicmove_motors_start_motors_at_speed.svg?v=20261128')} alt="block_hubs_technicmove_motors_start_motors_at_speed.svg" />
Starter drivmotorerne med den angivne hastighed.

### `kraftimpuls` (Begynder) {#block_hubs_technicmove_motors_power_pulse}
<img src={useBaseUrl('/img/blocks/block_hubs_technicmove_motors_power_pulse.svg')} alt="block_hubs_technicmove_motors_power_pulse.svg" />
Sender en kraftimpuls til drivmotorerne.

- Typisk brug: et kort boost før de næste blokke.

### `stop motorer` (Begynder) {#block_hubs_technicmove_motors_stop_motors}
<img src={useBaseUrl('/img/blocks/block_hubs_technicmove_motors_stop_motors.svg')} alt="block_hubs_technicmove_motors_stop_motors.svg" />
Stopper drivmotorerne.

### `sæt motorbremse …` (Begynder) {#block_hubs_technicmove_motors_brake}
<img src={useBaseUrl('/img/blocks/block_hubs_technicmove_motors_brake.svg')} alt="block_hubs_technicmove_motors_brake.svg" />
Slår drivmotorernes bremse til eller fra.

- Valg: `off`, `aktiveret`

### `sæt styring til …` (Begynder) {#block_hubs_technicmove_motors_set_steering_rack_to}
<img src={useBaseUrl('/img/blocks/block_hubs_technicmove_motors_set_steering_rack_to.svg')} alt="block_hubs_technicmove_motors_set_steering_rack_to.svg" />
Drejer styringen til den angivne position.

### `kalibrer styring` (Begynder) {#block_hubs_technicmove_motors_calibrate_steering_rack}
<img src={useBaseUrl('/img/blocks/block_hubs_technicmove_motors_calibrate_steering_rack.svg')} alt="block_hubs_technicmove_motors_calibrate_steering_rack.svg" />
Kalibrerer styringen med hubbens egen algoritme, som automatisk finder styringens udslag.

- Styretøjet skal have faste mekaniske stop (for eksempel enderne af styretandstangen).
