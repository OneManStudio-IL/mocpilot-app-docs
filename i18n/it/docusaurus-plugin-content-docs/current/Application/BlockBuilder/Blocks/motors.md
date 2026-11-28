---
id: Motors
title: Motori
---

import useBaseUrl from '@docusaurus/useBaseUrl';

# Motori {#motors}

I blocchi Motori avviano, fermano e posizionano i motori collegati alle porte degli hub e regolano il modo in cui si muovono. La categoria compare quando un hub del profilo ha porte per motori. In ogni blocco scegli l'hub e una o più porte.

Alcuni blocchi richiedono un motore con sensore di rotazione integrato (encoder), come i motori angolari Technic, e un hub in grado di controllarlo. Questi blocchi sono indicati come «motori con encoder». Non sono disponibili per gli hub SBrick, SBrick Plus, BuWizz 2, WeDo 2.0 e Mould King. Anche il Technic Move Hub funziona con questi blocchi (i suoi motori sono le porte `A`, `B` e `C`) e ha inoltre i propri blocchi del profilo auto: vedi [Technic Move Hub](#technic-move-hub) in fondo a questa pagina.

## Far girare i motori {#running-motors}

:::info Velocità predefinita: 75 %
Ogni porta ha una velocità usata dai blocchi che non hanno un proprio ingresso di velocità (**avvia motore**, **eseguire … per**, **vai … alla posizione**). È **75 %** finché **imposta velocità a** non la cambia, come nelle app LEGO® SPIKE™ e Robot Inventor. Il blocco **fermare motore** non la azzera: dopo `imposta velocità a 60` → `avvia motore` → `fermare motore`, il successivo **avvia motore** gira di nuovo al 60 %. Anche gli ingressi di velocità dei blocchi valgono 75 quando trascini i blocchi nel programma.

Vale per tutti gli hub che MOCPilot controlla: BuWizz 2, BuWizz 3, gli hub LEGO Powered Up (Technic Hub, City Hub, BOOST Move Hub, Technic Move Hub), WeDo 2.0, SPIKE / Robot Inventor, SBrick e Mould King 4.0 / 6.0. Anche i programmi che l'hub Robot Inventor o SPIKE esegue da solo da uno slot programma usano il 75 %.
:::

:::info Arresto predefinito: freno
Finché **imposta motore a … all'arresto** non lo cambia, un motore si ferma con **freno**, come nelle app LEGO® SPIKE™ e Robot Inventor: alla fine dei blocchi **eseguire … per** e **vai … alla posizione** e con il blocco **fermare motore**. Vale per i motori con encoder sugli hub LEGO Powered Up, per gli hub Robot Inventor e SPIKE e per SBrick. I motori semplici senza encoder, come i motori dei treni, si fermano come prima. Scegli **mantieni posizione** o **inerzia** con **imposta motore a … all'arresto**.

Sugli hub LEGO Powered Up (Technic Hub, City Hub, BOOST Move Hub), i blocchi motore aspettano che l'hub segnali che il movimento è terminato, come sull'hub Robot Inventor, così il blocco successivo non taglia la fine del movimento.
:::

### `imposta velocità a …` (Avanzato) {#block_hubs_all_motors_port_set_motor_speed}
<img src={useBaseUrl('/img/blocks/block_hubs_all_motors_port_set_motor_speed.svg?v=20261128')} alt="block_hubs_all_motors_port_set_motor_speed.svg" />
Imposta la velocità (da −100 a 100 %) usata da **avvia motore** ed **eseguire … per** su queste porte. Questo blocco da solo non avvia il motore. Senza questo blocco la velocità è 75 %, e un arresto non la azzera.

### `avvia motore …` (Principiante) {#block_hubs_all_motors_port_start_motor}
<img src={useBaseUrl('/img/blocks/block_hubs_all_motors_port_start_motor.svg')} alt="block_hubs_all_motors_port_start_motor.svg" />
Avvia il motore nel verso selezionato alla velocità impostata con **imposta velocità a** (75 % se non è stata impostata).

- Verso: in senso orario o antiorario

### `avvia motore a … % velocità` (Principiante) {#block_hubs_all_motors_port_start_motor_at_speed}
<img src={useBaseUrl('/img/blocks/block_hubs_all_motors_port_start_motor_at_speed.svg?v=20261128')} alt="block_hubs_all_motors_port_start_motor_at_speed.svg" />
Avvia il motore alla velocità indicata, da −100 a 100 %. Una velocità negativa lo fa girare nel verso opposto.

- Uso tipico: guidare con un joystick o un cursore: inserisci il valore del controllo nello spazio della velocità.

### `fermare motore` (Principiante) {#block_hubs_all_motors_port_stop_motor}
<img src={useBaseUrl('/img/blocks/block_hubs_all_motors_port_stop_motor.svg')} alt="block_hubs_all_motors_port_stop_motor.svg" />
Ferma il motore. La velocità impostata con **imposta velocità a** resta: il successivo **avvia motore** gira di nuovo a quella velocità.

### `eseguire … per …` (Avanzato) {#block_hubs_all_motors_port_run_for}
<img src={useBaseUrl('/img/blocks/block_hubs_all_motors_port_run_for.svg')} alt="block_hubs_all_motors_port_run_for.svg" />
Fa girare il motore nel verso selezionato per un certo numero di rotazioni, gradi o secondi.

- Verso: in senso orario o antiorario
- Unità: `rotazioni`, `gradi`, `secondi`
- Solo motori con encoder.

### `eseguire per … a … % velocità` (Avanzato) {#block_hubs_all_motors_port_run_for_at_speed}
<img src={useBaseUrl('/img/blocks/block_hubs_all_motors_port_run_for_at_speed.svg?v=20261128')} alt="block_hubs_all_motors_port_run_for_at_speed.svg" />
Fa girare il motore per un certo numero di rotazioni, gradi o secondi alla velocità indicata.

- Unità: `rotazioni`, `gradi`, `secondi`
- Solo motori con encoder.

## Posizione {#position}

### `vai … alla posizione …` (Avanzato) {#block_hubs_all_motors_port_go_to_position}
<img src={useBaseUrl('/img/blocks/block_hubs_all_motors_port_go_to_position.svg')} alt="block_hubs_all_motors_port_go_to_position.svg" />
Porta il motore in una posizione assoluta (riferita al segno di zero del motore stesso).

- Percorso: `percorso più breve`, `in senso orario`, `in senso antiorario`
- Solo motori con encoder.

### `vai alla posizione relativa … a … % velocità` (Principiante) {#block_hubs_all_motors_port_go_to_relative_position}
<img src={useBaseUrl('/img/blocks/block_hubs_all_motors_port_go_to_relative_position.svg?v=20261128')} alt="block_hubs_all_motors_port_go_to_relative_position.svg" />
Porta il motore in una posizione, in gradi, contata a partire dal punto impostato con **imposta posizione relativa**.

- Uso tipico: sterzo con un servo, in cui il valore del joystick fornisce l'angolo.
- Solo motori con encoder; su BuWizz 3 usa il blocco qui sotto.

### `vai alla posizione relativa …` (BuWizz 3) (Principiante) {#block_hubs_buwizz3_motors_port_go_to_relative_position}
<img src={useBaseUrl('/img/blocks/block_hubs_buwizz3_motors_port_go_to_relative_position.svg')} alt="block_hubs_buwizz3_motors_port_go_to_relative_position.svg" />
La versione per BuWizz 3 del blocco precedente, senza lo spazio per la velocità.

- Hub: BuWizz 3, con motori dotati di encoder.

### `imposta posizione relativa …` (Principiante) {#block_hubs_all_motors_port_set_relative_position}
<img src={useBaseUrl('/img/blocks/block_hubs_all_motors_port_set_relative_position.svg')} alt="block_hubs_all_motors_port_set_relative_position.svg" />
Dichiara che la posizione attuale del motore corrisponde al valore indicato. Le posizioni relative vengono contate a partire da essa.

- Solo motori con encoder.

### `calibrare cremagliera … centro … gradi …` (Principiante) {#block_hubs_all_motors_port_calibrate_steering_rack}
<img src={useBaseUrl('/img/blocks/block_hubs_all_motors_port_calibrate_steering_rack.svg')} alt="block_hubs_all_motors_port_calibrate_steering_rack.svg" />
Trova il centro e la corsa di una cremagliera dello sterzo.

- Il motore porta la cremagliera fino a entrambe le estremità, misura quanto può spostarsi e mette il risultato nelle due variabili che inserisci negli spazi: la posizione del centro e l'escursione in gradi (dal centro a un'estremità). La cremagliera si ferma al centro, e quel punto diventa la posizione relativa 0: poi sterza con **vai alla posizione relativa** `escursione × joystick / 100`.
- Lo sterzo deve avere finecorsa meccanici rigidi a entrambe le estremità (la fine della cremagliera o degli ingranaggi).
- Solo motori con encoder.

## Impostazioni del motore {#motor-settings}

### `imposta motore a … all'arresto` (Guru) {#block_hubs_all_motors_port_set_motor_to_at_stop}
<img src={useBaseUrl('/img/blocks/block_hubs_all_motors_port_set_motor_to_at_stop.svg')} alt="block_hubs_all_motors_port_set_motor_to_at_stop.svg" />
Sceglie che cosa fa il motore quando si ferma.

- `freno`: si ferma rapidamente. È l'impostazione predefinita finché questo blocco non la cambia.
- `mantieni posizione`: mantiene attivamente la sua posizione (utile per lo sterzo).
- `inerzia`: rallenta liberamente fino a fermarsi.
- Solo motori con encoder.

### `attivare il rilevamento del blocco …` (Guru) {#block_hubs_all_motors_port_set_motors_stall_detection}
<img src={useBaseUrl('/img/blocks/block_hubs_all_motors_port_set_motors_stall_detection.svg')} alt="block_hubs_all_motors_port_set_motors_stall_detection.svg" />
Attiva o disattiva il rilevamento del blocco del motore. Quando è attivo, un motore che si blocca rinuncia invece di continuare a spingere, così un blocco che attende il motore può terminare.

- Hub: [MINDSTORMS Robot Inventor](/docs/Application/Hubs/RobotInventorHub) (il blocco ha l'icona dell'hub).

### `imposta accelerazione a …` (Guru) {#block_hubs_all_motors_port_set_acceleration}
<img src={useBaseUrl('/img/blocks/block_hubs_all_motors_port_set_acceleration.svg')} alt="block_hubs_all_motors_port_set_acceleration.svg" />
Sceglie quanto rapidamente accelera il motore.

- Opzioni: `predefinito`, `veloce`, `bilanciato`, `morbido`, `lento`, `molto lento`
- Solo motori con encoder.

### `imposta decelerazione a …` (Guru) {#block_hubs_all_motors_port_set_deceleration}
<img src={useBaseUrl('/img/blocks/block_hubs_all_motors_port_set_deceleration.svg')} alt="block_hubs_all_motors_port_set_deceleration.svg" />
Sceglie quanto rapidamente rallenta il motore.

- Opzioni: `predefinito`, `veloce`, `bilanciato`, `morbido`, `lento`, `molto lento`
- Solo motori con encoder.

## Valori del motore {#motor-values}

### `posizione` (Principiante) {#block_hubs_all_motors_port_position}
<img src={useBaseUrl('/img/blocks/block_hubs_all_motors_port_position.svg')} alt="block_hubs_all_motors_port_position.svg" />
Restituisce la posizione assoluta del motore.

- Solo motori con encoder.

### `posizione relativa` (Principiante) {#block_hubs_all_motors_port_relative_position}
<img src={useBaseUrl('/img/blocks/block_hubs_all_motors_port_relative_position.svg')} alt="block_hubs_all_motors_port_relative_position.svg" />
Restituisce la posizione relativa del motore, in gradi.

- Solo motori con encoder.

### `velocità` (Principiante) {#block_hubs_all_motors_port_speed}
<img src={useBaseUrl('/img/blocks/block_hubs_all_motors_port_speed.svg')} alt="block_hubs_all_motors_port_speed.svg" />
Restituisce la velocità attuale del motore.

- Con un motore con encoder (su Technic Hub, City Hub, BOOST Move Hub, Technic Move Hub, SPIKE / Robot Inventor, porte 1–4 del BuWizz 3) il blocco restituisce la velocità misurata.
- Gli hub senza sensore di velocità (BuWizz 2, porte 5–6 del BuWizz 3, WeDo 2.0, SBrick, Mould King) restituiscono la velocità a cui gira la porta: la velocità dopo un avvio e 0 dopo un arresto. Il solo blocco **imposta velocità a** non la cambia fino all'avvio successivo (su SBrick una porta in funzione prende subito la nuova velocità).

### `potenza` (Avanzato) {#block_hubs_all_motors_port_power}
<img src={useBaseUrl('/img/blocks/block_hubs_all_motors_port_power.svg')} alt="block_hubs_all_motors_port_power.svg" />
Restituisce la potenza attuale del motore.

- Hub: [MINDSTORMS Robot Inventor](/docs/Application/Hubs/RobotInventorHub) (il blocco ha l'icona dell'hub).

## Robot Inventor {#robot-inventor-motors}

Questi blocchi provengono dall'app Robot Inventor e funzionano solo con gli [hub MINDSTORMS Robot Inventor e SPIKE Prime](/docs/Application/Hubs/RobotInventorHub). Hanno l'icona dell'hub. Per guidare un robot a due ruote, vedi i blocchi [Movimento](/docs/Application/BlockBuilder/Blocks/Movement).

### `avvia motore a … % potenza` (Avanzato) {#block_ri_motor_start_power}
<img src={useBaseUrl('/img/blocks/block_ri_motor_start_power.svg')} alt="block_ri_motor_start_power.svg" />
Avvia i motori sulle porte selezionate alla potenza indicata, da −100 a 100 % (75 % come predefinito). A differenza di **avvia motore a … % velocità**, il motore non mantiene una velocità regolata: sotto carico rallenta, come un motore senza encoder.

### `il motore è stato interrotto?` (Guru) {#block_ri_motor_was_interrupted}
<img src={useBaseUrl('/img/blocks/block_ri_motor_was_interrupted.svg')} alt="block_ri_motor_was_interrupted.svg" />
`true` se l'ultimo comando del motore su questa porta non è terminato perché un altro blocco motore sulla stessa porta l'ha interrotto.

## Technic Move Hub {#technic-move-hub}

Il Technic Move Hub (nelle auto radiocomandate LEGO® Technic) si può programmare in due modi:

- **Blocchi per le porte** (i blocchi Motori descritti sopra). I tre motori integrati dell'hub sono porte: `A` e `B` sono i motori di trazione, `C` è il motore dello sterzo. Sono motori con encoder, quindi tutti i blocchi Motori descritti sopra funzionano con essi, tranne **attivare il rilevamento del blocco** e **potenza**. Nei modelli di auto LEGO, `A` gira nel verso opposto a `B` per andare avanti, e lo sterzo su `C` ha dei finecorsa: esegui una volta **calibrare cremagliera** su `C`, poi sterza con **vai alla posizione relativa** su `C` (0 è il centro). Le sei luci dell'hub sono le porte `1`–`6` dei [blocchi Luce](/docs/Application/BlockBuilder/Blocks/Light), e i suoi blocchi di [inclinazione, accelerazione e orientamento](/docs/Application/BlockBuilder/Blocks/Sensors#hub-tilt-and-orientation) funzionano come sul Technic Hub.
- **Blocchi del profilo auto** (qui sotto): trazione, sterzo, freno, impulso di potenza, luci e modalità di potenza, tramite la configurazione dell'auto caricata nell'hub. Vedi [Configurazioni del Technic Move Hub](/docs/Application/Hubs/TechnicMoveHubConfigurations).

:::caution Un solo modo per hub
I blocchi del profilo e i blocchi per le porte comandano gli stessi motori e le stesse luci: vince l'ultimo comando, e un blocco del profilo riprende il controllo di motori e luci. Il controllo del programma nell'editor dei blocchi lo segnala su ogni blocco per le porte di quell'hub: «… è controllato sia dai blocchi del suo profilo auto sia da blocchi delle porte».
:::

### `avvia i motori a … % velocità` (Principiante) {#block_hubs_technicmove_motors_start_motors_at_speed}
<img src={useBaseUrl('/img/blocks/block_hubs_technicmove_motors_start_motors_at_speed.svg?v=20261128')} alt="block_hubs_technicmove_motors_start_motors_at_speed.svg" />
Avvia i motori di trazione alla velocità indicata.

### `impulso di potenza` (Principiante) {#block_hubs_technicmove_motors_power_pulse}
<img src={useBaseUrl('/img/blocks/block_hubs_technicmove_motors_power_pulse.svg')} alt="block_hubs_technicmove_motors_power_pulse.svg" />
Invia un impulso di potenza ai motori di trazione.

- Uso tipico: una breve spinta prima dei blocchi successivi.

### `fermare i motori` (Principiante) {#block_hubs_technicmove_motors_stop_motors}
<img src={useBaseUrl('/img/blocks/block_hubs_technicmove_motors_stop_motors.svg')} alt="block_hubs_technicmove_motors_stop_motors.svg" />
Ferma i motori di trazione.

### `imposta il freno dei motori …` (Principiante) {#block_hubs_technicmove_motors_brake}
<img src={useBaseUrl('/img/blocks/block_hubs_technicmove_motors_brake.svg')} alt="block_hubs_technicmove_motors_brake.svg" />
Attiva o disattiva il freno dei motori di trazione.

- Opzioni: `spento`, `abilitato`

### `imposta la cremagliera dello sterzo su …` (Principiante) {#block_hubs_technicmove_motors_set_steering_rack_to}
<img src={useBaseUrl('/img/blocks/block_hubs_technicmove_motors_set_steering_rack_to.svg')} alt="block_hubs_technicmove_motors_set_steering_rack_to.svg" />
Porta lo sterzo nella posizione indicata.

### `calibrare la cremagliera dello sterzo` (Principiante) {#block_hubs_technicmove_motors_calibrate_steering_rack}
<img src={useBaseUrl('/img/blocks/block_hubs_technicmove_motors_calibrate_steering_rack.svg')} alt="block_hubs_technicmove_motors_calibrate_steering_rack.svg" />
Calibra lo sterzo con l'algoritmo proprio dell'hub, che trova automaticamente l'escursione dello sterzo.

- Lo sterzo deve avere finecorsa meccanici rigidi (ad esempio le estremità della cremagliera dello sterzo).
