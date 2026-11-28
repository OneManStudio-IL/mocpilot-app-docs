---
id: Motors
title: Motorer
---

import useBaseUrl from '@docusaurus/useBaseUrl';

# Motorer {#motors}

Motorblokker starter, stopper og posisjonerer motorer som er koblet til portene på huben, og finjusterer hvordan de beveger seg. Kategorien vises når en hub i profilen har motorporter. I hver blokk velger du huben og én eller flere porter.

Noen blokker krever en motor med innebygd rotasjonssensor (enkoder), for eksempel Technic-vinkelmotorene, og en hub som kan styre den. Disse blokkene er merket «motorer med enkoder». De er ikke tilgjengelige for hubbene SBrick, SBrick Plus, BuWizz 2, WeDo 2.0 og Mould King. Technic Move Hub fungerer også med disse blokkene (motorene er portene `A`, `B` og `C`) og har i tillegg egne bilprofilblokker: se [Technic Move Hub](#technic-move-hub) nederst på denne siden.

## Kjøre motorer {#running-motors}

:::info Standardhastighet: 75 %
Hver port har en hastighet som blokkene uten eget hastighetsfelt bruker (**start motor**, **kjør … i**, **gå … til posisjon**). Den er **75 %** til **sett hastighet til** endrer den, som i LEGO® SPIKE™- og Robot Inventor-appene. Blokken **stopp motor** nullstiller den ikke: etter `sett hastighet til 60` → `start motor` → `stopp motor` kjører neste **start motor** på 60 % igjen. Hastighetsfeltene i blokkene er også 75 når du drar blokkene inn i programmet.

Dette gjelder alle hubber MOCPilot styrer: BuWizz 2, BuWizz 3, LEGO Powered Up-hubbene (Technic Hub, City Hub, BOOST Move Hub, Technic Move Hub), WeDo 2.0, SPIKE / Robot Inventor, SBrick og Mould King 4.0 / 6.0. Programmer som Robot Inventor- eller SPIKE-huben kjører selv fra en programplass, bruker også 75 %.
:::

:::info Standardstopp: brems
Til **sett motor til … ved stopp** endrer det, stopper en motor med **brems**, som i LEGO® SPIKE™- og Robot Inventor-appene: på slutten av **kjør … i** og **gå … til posisjon**, og med **stopp motor**. Dette gjelder motorer med enkoder på LEGO Powered Up-hubbene, Robot Inventor- og SPIKE-hubbene og SBrick. Enkle motorer uten enkoder, som togmotorer, stopper som før. Velg **hold posisjon** eller **frirulling** med **sett motor til … ved stopp**.

På LEGO Powered Up-hubbene (Technic Hub, City Hub, BOOST Move Hub) venter motorblokkene til huben melder at bevegelsen er ferdig, som på Robot Inventor-huben, slik at neste blokk ikke kutter av slutten av bevegelsen.
:::

### `sett hastighet til …` (Avansert) {#block_hubs_all_motors_port_set_motor_speed}
<img src={useBaseUrl('/img/blocks/block_hubs_all_motors_port_set_motor_speed.svg?v=20261128')} alt="block_hubs_all_motors_port_set_motor_speed.svg" />
Angir hastigheten (fra −100 til 100 %) som **start motor** og **kjør … i** bruker på disse portene. Blokken starter ikke motoren av seg selv. Uten den er hastigheten 75 %, og en stopp nullstiller den ikke.

### `start motor …` (Nybegynner) {#block_hubs_all_motors_port_start_motor}
<img src={useBaseUrl('/img/blocks/block_hubs_all_motors_port_start_motor.svg')} alt="block_hubs_all_motors_port_start_motor.svg" />
Starter motoren i den valgte retningen med hastigheten som er angitt med **sett hastighet til** (75 % hvis den ikke er angitt).

- Retning: med klokken eller mot klokken

### `start motor på … % hastighet` (Nybegynner) {#block_hubs_all_motors_port_start_motor_at_speed}
<img src={useBaseUrl('/img/blocks/block_hubs_all_motors_port_start_motor_at_speed.svg?v=20261128')} alt="block_hubs_all_motors_port_start_motor_at_speed.svg" />
Starter motoren med den angitte hastigheten, fra −100 til 100 %. En negativ hastighet får den til å gå den andre veien.

- Typisk bruk: kjør med en joystick eller skyveknapp: legg kontrollens verdi i hastighetsfeltet.

### `stopp motor` (Nybegynner) {#block_hubs_all_motors_port_stop_motor}
<img src={useBaseUrl('/img/blocks/block_hubs_all_motors_port_stop_motor.svg')} alt="block_hubs_all_motors_port_stop_motor.svg" />
Stopper motoren. Hastigheten som er angitt med **sett hastighet til**, beholdes: neste **start motor** kjører med den igjen.

### `kjør … i …` (Avansert) {#block_hubs_all_motors_port_run_for}
<img src={useBaseUrl('/img/blocks/block_hubs_all_motors_port_run_for.svg')} alt="block_hubs_all_motors_port_run_for.svg" />
Kjører motoren i den valgte retningen et antall rotasjoner, grader eller sekunder.

- Retning: med klokken eller mot klokken
- Enheter: `rotasjoner`, `grader`, `sekunder`
- Bare motorer med enkoder.

### `kjør i … på … % hastighet` (Avansert) {#block_hubs_all_motors_port_run_for_at_speed}
<img src={useBaseUrl('/img/blocks/block_hubs_all_motors_port_run_for_at_speed.svg?v=20261128')} alt="block_hubs_all_motors_port_run_for_at_speed.svg" />
Kjører motoren et antall rotasjoner, grader eller sekunder med den angitte hastigheten.

- Enheter: `rotasjoner`, `grader`, `sekunder`
- Bare motorer med enkoder.

## Posisjon {#position}

### `gå … til posisjon …` (Avansert) {#block_hubs_all_motors_port_go_to_position}
<img src={useBaseUrl('/img/blocks/block_hubs_all_motors_port_go_to_position.svg')} alt="block_hubs_all_motors_port_go_to_position.svg" />
Dreier motoren til en absolutt posisjon (motorens eget nullmerke).

- Vei: `korteste vei`, `med klokken`, `mot klokken`
- Bare motorer med enkoder.

### `gå til relativ posisjon … på … % hastighet` (Nybegynner) {#block_hubs_all_motors_port_go_to_relative_position}
<img src={useBaseUrl('/img/blocks/block_hubs_all_motors_port_go_to_relative_position.svg?v=20261128')} alt="block_hubs_all_motors_port_go_to_relative_position.svg" />
Dreier motoren til en posisjon, i grader, regnet fra punktet som er angitt med **sett relativ posisjon**.

- Typisk bruk: styring med en servo, der joystickverdien gir vinkelen.
- Bare motorer med enkoder; på BuWizz 3 bruker du blokken nedenfor.

### `gå til relativ posisjon …` (BuWizz 3) (Nybegynner) {#block_hubs_buwizz3_motors_port_go_to_relative_position}
<img src={useBaseUrl('/img/blocks/block_hubs_buwizz3_motors_port_go_to_relative_position.svg')} alt="block_hubs_buwizz3_motors_port_go_to_relative_position.svg" />
BuWizz 3-versjonen av blokken ovenfor, uten hastighetsinngang.

- Hubber: BuWizz 3, med motorer med enkoder.

### `sett relativ posisjon …` (Nybegynner) {#block_hubs_all_motors_port_set_relative_position}
<img src={useBaseUrl('/img/blocks/block_hubs_all_motors_port_set_relative_position.svg')} alt="block_hubs_all_motors_port_set_relative_position.svg" />
Erklærer at motorens nåværende posisjon har den angitte verdien. Relative posisjoner regnes fra den.

- Bare motorer med enkoder.

### `kalibrer tannstang … senter … grader …` (Nybegynner) {#block_hubs_all_motors_port_calibrate_steering_rack}
<img src={useBaseUrl('/img/blocks/block_hubs_all_motors_port_calibrate_steering_rack.svg')} alt="block_hubs_all_motors_port_calibrate_steering_rack.svg" />
Finner midtpunktet og vandringen til en styretannstang.

- Motoren dreier tannstangen til begge ender, måler hvor langt den kan gå, og legger resultatet i de to variablene du setter i feltene: midtposisjonen og området i grader (fra midten til den ene enden). Tannstangen stopper i midten, og det punktet blir relativ posisjon 0: styr med **gå til relativ posisjon** `område × joystick / 100`.
- Styringen må ha faste mekaniske stopp i begge ender (enden av tannstangen eller girene).
- Bare motorer med enkoder.

## Motorinnstillinger {#motor-settings}

### `sett motor til … ved stopp` (Guru) {#block_hubs_all_motors_port_set_motor_to_at_stop}
<img src={useBaseUrl('/img/blocks/block_hubs_all_motors_port_set_motor_to_at_stop.svg')} alt="block_hubs_all_motors_port_set_motor_to_at_stop.svg" />
Velger hva motoren gjør når den stopper.

- `brems`: stopper raskt. Dette er standard til denne blokken endrer det.
- `hold posisjon`: holder posisjonen aktivt (nyttig for styring).
- `frirulling`: snurrer fritt til den stopper.
- Bare motorer med enkoder.

### `slå på stall deteksjon …` (Guru) {#block_hubs_all_motors_port_set_motors_stall_detection}
<img src={useBaseUrl('/img/blocks/block_hubs_all_motors_port_set_motors_stall_detection.svg')} alt="block_hubs_all_motors_port_set_motors_stall_detection.svg" />
Slår stall-deteksjon på eller av. Når den er på, gir en motor som blir blokkert opp i stedet for å presse videre, slik at en blokk som venter på motoren, kan bli ferdig.

- Hubber: [MINDSTORMS Robot Inventor](/docs/Application/Hubs/RobotInventorHub) (blokken har hubikonet).

### `sett akselerasjon til …` (Guru) {#block_hubs_all_motors_port_set_acceleration}
<img src={useBaseUrl('/img/blocks/block_hubs_all_motors_port_set_acceleration.svg')} alt="block_hubs_all_motors_port_set_acceleration.svg" />
Velger hvor raskt motoren øker farten.

- Valg: `standard`, `rask`, `balansert`, `jevn`, `sakte`, `svært sakte`
- Bare motorer med enkoder.

### `sett retardasjon til …` (Guru) {#block_hubs_all_motors_port_set_deceleration}
<img src={useBaseUrl('/img/blocks/block_hubs_all_motors_port_set_deceleration.svg')} alt="block_hubs_all_motors_port_set_deceleration.svg" />
Velger hvor raskt motoren senker farten.

- Valg: `standard`, `rask`, `balansert`, `jevn`, `sakte`, `svært sakte`
- Bare motorer med enkoder.

## Motorverdier {#motor-values}

### `posisjon` (Nybegynner) {#block_hubs_all_motors_port_position}
<img src={useBaseUrl('/img/blocks/block_hubs_all_motors_port_position.svg')} alt="block_hubs_all_motors_port_position.svg" />
Returnerer motorens absolutte posisjon.

- Bare motorer med enkoder.

### `relativ posisjon` (Nybegynner) {#block_hubs_all_motors_port_relative_position}
<img src={useBaseUrl('/img/blocks/block_hubs_all_motors_port_relative_position.svg')} alt="block_hubs_all_motors_port_relative_position.svg" />
Returnerer motorens relative posisjon, i grader.

- Bare motorer med enkoder.

### `hastighet` (Nybegynner) {#block_hubs_all_motors_port_speed}
<img src={useBaseUrl('/img/blocks/block_hubs_all_motors_port_speed.svg')} alt="block_hubs_all_motors_port_speed.svg" />
Returnerer motorens gjeldende hastighet.

- Med en motor med enkoder (på Technic Hub, City Hub, BOOST Move Hub, Technic Move Hub, SPIKE / Robot Inventor, port 1–4 på BuWizz 3) returnerer blokken den målte hastigheten.
- Hubber uten hastighetssensor (BuWizz 2, port 5–6 på BuWizz 3, WeDo 2.0, SBrick, Mould King) returnerer hastigheten porten går med: hastigheten etter en start og 0 etter en stopp. Blokken **sett hastighet til** alene endrer den ikke før neste start (på SBrick tar en port som går, den nye hastigheten med én gang).

### `kraft` (Avansert) {#block_hubs_all_motors_port_power}
<img src={useBaseUrl('/img/blocks/block_hubs_all_motors_port_power.svg')} alt="block_hubs_all_motors_port_power.svg" />
Returnerer motorens gjeldende effekt.

- Hubber: [MINDSTORMS Robot Inventor](/docs/Application/Hubs/RobotInventorHub) (blokken har hubikonet).

## Robot Inventor {#robot-inventor-motors}

Disse blokkene kommer fra Robot Inventor-appen og fungerer bare med [MINDSTORMS Robot Inventor- og SPIKE Prime-hubbene](/docs/Application/Hubs/RobotInventorHub). De har hubikonet. For å kjøre en tohjuls robot, se blokkene under [Bevegelse](/docs/Application/BlockBuilder/Blocks/Movement).

### `start motor på … % kraft` (Avansert) {#block_ri_motor_start_power}
<img src={useBaseUrl('/img/blocks/block_ri_motor_start_power.svg')} alt="block_ri_motor_start_power.svg" />
Starter motorene på de valgte portene med angitt kraft, fra −100 til 100 % (standard 75 %). I motsetning til **start motor på … % hastighet** holder ikke motoren en regulert hastighet: under belastning går den saktere, som en motor uten enkoder.

### `ble motoren avbrutt?` (Guru) {#block_ri_motor_was_interrupted}
<img src={useBaseUrl('/img/blocks/block_ri_motor_was_interrupted.svg')} alt="block_ri_motor_was_interrupted.svg" />
`true` hvis den siste kommandoen til motoren på denne porten ikke ble fullført fordi en annen motorblokk på samme port avbrøt den.

## Technic Move Hub {#technic-move-hub}

Technic Move Hub (i de fjernstyrte LEGO® Technic-bilene) kan programmeres på to måter:

- **Portblokker** (motorblokkene ovenfor). Hubens tre innebygde motorer er porter: `A` og `B` er drivmotorene, `C` er styremotoren. De er motorer med enkoder, så alle motorblokkene ovenfor fungerer på dem unntatt **slå på stall deteksjon** og **kraft**. I LEGO-bilmodellene dreier `A` motsatt vei av `B` for å kjøre forover, og styringen på `C` har endestopp: kjør **kalibrer tannstang** på `C` én gang, og styr deretter med **gå til relativ posisjon** på `C` (0 er midten). Hubens seks lys er portene `1`–`6` i [lysblokkene](/docs/Application/BlockBuilder/Blocks/Light), og blokkene for [helling, akselerasjon og orientering](/docs/Application/BlockBuilder/Blocks/Sensors#hub-tilt-and-orientation) fungerer som på Technic Hub.
- **Bilprofilblokker** (nedenfor): kjøring, styring, brems, kraftpuls, lys og effektmodus, via bilkonfigurasjonen som er lastet inn i huben. Se [Konfigurasjoner for Technic Move Hub](/docs/Application/Hubs/TechnicMoveHubConfigurations).

:::caution Bruk én måte per hub
Profilblokkene og portblokkene styrer de samme motorene og lysene: den siste kommandoen vinner, og en profilblokk tar motorene og lysene tilbake. Programkontrollen i blokkeditoren advarer om dette på hver portblokk for den huben: «… styres både av blokkene i bilprofilen og av portblokker».
:::

### `start motorer på … % hastighet` (Nybegynner) {#block_hubs_technicmove_motors_start_motors_at_speed}
<img src={useBaseUrl('/img/blocks/block_hubs_technicmove_motors_start_motors_at_speed.svg?v=20261128')} alt="block_hubs_technicmove_motors_start_motors_at_speed.svg" />
Starter drivmotorene med den angitte hastigheten.

### `kraftpuls` (Nybegynner) {#block_hubs_technicmove_motors_power_pulse}
<img src={useBaseUrl('/img/blocks/block_hubs_technicmove_motors_power_pulse.svg')} alt="block_hubs_technicmove_motors_power_pulse.svg" />
Sender en kraftpuls til drivmotorene.

- Typisk bruk: et kort kraftløft før de neste blokkene.

### `stopp motorer` (Nybegynner) {#block_hubs_technicmove_motors_stop_motors}
<img src={useBaseUrl('/img/blocks/block_hubs_technicmove_motors_stop_motors.svg')} alt="block_hubs_technicmove_motors_stop_motors.svg" />
Stopper drivmotorene.

### `sett motorbremsen …` (Nybegynner) {#block_hubs_technicmove_motors_brake}
<img src={useBaseUrl('/img/blocks/block_hubs_technicmove_motors_brake.svg')} alt="block_hubs_technicmove_motors_brake.svg" />
Slår bremsen på drivmotorene på eller av.

- Valg: `av`, `på`

### `sett styring til …` (Nybegynner) {#block_hubs_technicmove_motors_set_steering_rack_to}
<img src={useBaseUrl('/img/blocks/block_hubs_technicmove_motors_set_steering_rack_to.svg')} alt="block_hubs_technicmove_motors_set_steering_rack_to.svg" />
Dreier styringen til den angitte posisjonen.

### `kalibrer styring` (Nybegynner) {#block_hubs_technicmove_motors_calibrate_steering_rack}
<img src={useBaseUrl('/img/blocks/block_hubs_technicmove_motors_calibrate_steering_rack.svg')} alt="block_hubs_technicmove_motors_calibrate_steering_rack.svg" />
Kalibrerer styringen med hubens egen algoritme, som finner styreområdet automatisk.

- Styringen må ha faste mekaniske stopp (for eksempel endene av styretannstangen).
