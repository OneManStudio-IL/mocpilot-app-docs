---
id: Motors
title: Motores
---

import useBaseUrl from '@docusaurus/useBaseUrl';

# Motores {#motors}

Los bloques de motores arrancan, detienen y posicionan los motores conectados a los puertos del hub, y ajustan cómo se mueven. La categoría aparece cuando algún hub del perfil tiene puertos para motores. En cada bloque eliges el hub y uno o varios puertos.

Algunos bloques necesitan un motor con sensor de giro integrado (encoder), como los motores angulares Technic, y un hub capaz de controlarlo. Estos bloques están marcados como «motores con encoder». No están disponibles para los hubs SBrick, SBrick Plus, BuWizz 2, WeDo 2.0 y Mould King. El Technic Move Hub también funciona con estos bloques (sus motores son los puertos `A`, `B` y `C`) y además tiene sus propios bloques de perfil de coche: consulta [Technic Move Hub](#technic-move-hub) al final de esta página.

## Mover motores {#running-motors}

:::info Velocidad predeterminada: 75 %
Cada puerto tiene una velocidad que usan los bloques sin entrada de velocidad propia (**iniciar motor**, **ejecutar … durante**, **ir … a la posición**). Es del **75 %** hasta que **establecer velocidad a** la cambia, como en las apps LEGO® SPIKE™ y Robot Inventor. El bloque **detener motor** no la restablece: después de `establecer velocidad a 60` → `iniciar motor` → `detener motor`, el siguiente **iniciar motor** vuelve a funcionar al 60 %. Las entradas de velocidad de los bloques también valen 75 al arrastrarlos.

Esto se aplica a todos los hubs que maneja MOCPilot: BuWizz 2, BuWizz 3, los hubs LEGO Powered Up (Technic Hub, City Hub, BOOST Move Hub, Technic Move Hub), WeDo 2.0, SPIKE / Robot Inventor, SBrick y Mould King 4.0 / 6.0. Los programas que el hub Robot Inventor o SPIKE ejecuta por sí solo desde una ranura de programa también usan el 75 %.
:::

:::info Parada predeterminada: freno
Hasta que **establecer motor en … al detenerse** lo cambia, un motor se detiene con **freno**, como en las apps LEGO® SPIKE™ y Robot Inventor: al final de **ejecutar … durante** y de **ir … a la posición**, y con **detener motor**. Esto se aplica a los motores con encoder en los hubs LEGO Powered Up, a los hubs Robot Inventor y SPIKE y a SBrick. Los motores simples sin encoder, como los motores de tren, se detienen como antes. Elige **mantener posición** o **deslizamiento** con **establecer motor en … al detenerse**.

En los hubs LEGO Powered Up (Technic Hub, City Hub, BOOST Move Hub), los bloques de motor esperan a que el hub informe de que el movimiento ha terminado, como en el hub Robot Inventor, para que el siguiente bloque no corte el final del movimiento.
:::

### `establecer velocidad a …` (Avanzado) {#block_hubs_all_motors_port_set_motor_speed}
<img src={useBaseUrl('/img/blocks/block_hubs_all_motors_port_set_motor_speed.svg?v=20261128')} alt="block_hubs_all_motors_port_set_motor_speed.svg" />
Fija la velocidad (de −100 a 100 %) que usan **iniciar motor** y **ejecutar … durante** en estos puertos. Este bloque no arranca el motor por sí solo. Sin él, la velocidad es del 75 %, y una parada no la restablece.

### `iniciar motor …` (Principiante) {#block_hubs_all_motors_port_start_motor}
<img src={useBaseUrl('/img/blocks/block_hubs_all_motors_port_start_motor.svg')} alt="block_hubs_all_motors_port_start_motor.svg" />
Arranca el motor en el sentido elegido a la velocidad fijada con **establecer velocidad a** (75 % si no se ha fijado).

- Sentido: horario o antihorario

### `iniciar motor en … % velocidad` (Principiante) {#block_hubs_all_motors_port_start_motor_at_speed}
<img src={useBaseUrl('/img/blocks/block_hubs_all_motors_port_start_motor_at_speed.svg?v=20261128')} alt="block_hubs_all_motors_port_start_motor_at_speed.svg" />
Arranca el motor a la velocidad indicada, de −100 a 100 %. Una velocidad negativa lo hace girar en el otro sentido.

- Uso típico: conducir con un joystick o un deslizador: pon el valor del control en el campo de velocidad.

### `detener motor` (Principiante) {#block_hubs_all_motors_port_stop_motor}
<img src={useBaseUrl('/img/blocks/block_hubs_all_motors_port_stop_motor.svg')} alt="block_hubs_all_motors_port_stop_motor.svg" />
Detiene el motor. La velocidad fijada con **establecer velocidad a** se mantiene: el siguiente **iniciar motor** vuelve a usarla.

### `ejecutar … durante …` (Avanzado) {#block_hubs_all_motors_port_run_for}
<img src={useBaseUrl('/img/blocks/block_hubs_all_motors_port_run_for.svg')} alt="block_hubs_all_motors_port_run_for.svg" />
Hace girar el motor en el sentido elegido un número de rotaciones, grados o segundos.

- Sentido: horario o antihorario
- Unidades: `rotaciones`, `grados`, `segundos`
- Solo motores con encoder.

### `ejecutar durante … en … % velocidad` (Avanzado) {#block_hubs_all_motors_port_run_for_at_speed}
<img src={useBaseUrl('/img/blocks/block_hubs_all_motors_port_run_for_at_speed.svg?v=20261128')} alt="block_hubs_all_motors_port_run_for_at_speed.svg" />
Hace girar el motor un número de rotaciones, grados o segundos a la velocidad indicada.

- Unidades: `rotaciones`, `grados`, `segundos`
- Solo motores con encoder.

## Posición {#position}

### `ir … a la posición …` (Avanzado) {#block_hubs_all_motors_port_go_to_position}
<img src={useBaseUrl('/img/blocks/block_hubs_all_motors_port_go_to_position.svg')} alt="block_hubs_all_motors_port_go_to_position.svg" />
Gira el motor hasta una posición absoluta (la marca de cero propia del motor).

- Recorrido: `camino más corto`, `en sentido horario`, `en sentido antihorario`
- Solo motores con encoder.

### `ir a posición relativa … en … % velocidad` (Principiante) {#block_hubs_all_motors_port_go_to_relative_position}
<img src={useBaseUrl('/img/blocks/block_hubs_all_motors_port_go_to_relative_position.svg?v=20261128')} alt="block_hubs_all_motors_port_go_to_relative_position.svg" />
Gira el motor hasta una posición, en grados, contada desde el punto fijado con **establecer posición relativa**.

- Uso típico: dirección con un servo, donde el valor del joystick da el ángulo.
- Solo motores con encoder; en BuWizz 3 usa el bloque siguiente.

### `ir a posición relativa …` (BuWizz 3) (Principiante) {#block_hubs_buwizz3_motors_port_go_to_relative_position}
<img src={useBaseUrl('/img/blocks/block_hubs_buwizz3_motors_port_go_to_relative_position.svg')} alt="block_hubs_buwizz3_motors_port_go_to_relative_position.svg" />
La versión para BuWizz 3 del bloque anterior, sin la entrada de velocidad.

- Hubs: BuWizz 3, con motores con encoder.

### `establecer posición relativa …` (Principiante) {#block_hubs_all_motors_port_set_relative_position}
<img src={useBaseUrl('/img/blocks/block_hubs_all_motors_port_set_relative_position.svg')} alt="block_hubs_all_motors_port_set_relative_position.svg" />
Declara que la posición actual del motor es el valor indicado. Las posiciones relativas se cuentan a partir de él.

- Solo motores con encoder.

### `calibrar cremallera … centro … grados …` (Principiante) {#block_hubs_all_motors_port_calibrate_steering_rack}
<img src={useBaseUrl('/img/blocks/block_hubs_all_motors_port_calibrate_steering_rack.svg')} alt="block_hubs_all_motors_port_calibrate_steering_rack.svg" />
Encuentra el centro y el recorrido de una cremallera de dirección.

- El motor lleva la cremallera hasta ambos extremos, mide cuánto puede recorrer y guarda el resultado en las dos variables que colocas en los campos: la posición central y el rango en grados (del centro a un extremo). La cremallera se detiene en el medio, y ese punto pasa a ser la posición relativa 0: dirige con **ir a posición relativa** `rango × joystick / 100`.
- La dirección debe tener topes mecánicos firmes en ambos extremos (el final de la cremallera o los engranajes).
- Solo motores con encoder.

## Ajustes del motor {#motor-settings}

### `establecer motor en … al detenerse` (Gurú) {#block_hubs_all_motors_port_set_motor_to_at_stop}
<img src={useBaseUrl('/img/blocks/block_hubs_all_motors_port_set_motor_to_at_stop.svg')} alt="block_hubs_all_motors_port_set_motor_to_at_stop.svg" />
Elige qué hace el motor cuando se detiene.

- `freno`: se detiene rápidamente. Es el valor predeterminado hasta que este bloque lo cambia.
- `mantener posición`: mantiene activamente su posición (útil para la dirección).
- `deslizamiento`: gira libremente hasta pararse.
- Solo motores con encoder.

### `activar detección de bloqueo …` (Gurú) {#block_hubs_all_motors_port_set_motors_stall_detection}
<img src={useBaseUrl('/img/blocks/block_hubs_all_motors_port_set_motors_stall_detection.svg')} alt="block_hubs_all_motors_port_set_motors_stall_detection.svg" />
Activa o desactiva la detección de bloqueo. Si está activada, un motor que se bloquea se rinde en lugar de seguir empujando, así que un bloque que espera al motor puede terminar.

- Hubs: [MINDSTORMS Robot Inventor](/docs/Application/Hubs/RobotInventorHub) (el bloque lleva el icono del hub).

### `establecer aceleración a …` (Gurú) {#block_hubs_all_motors_port_set_acceleration}
<img src={useBaseUrl('/img/blocks/block_hubs_all_motors_port_set_acceleration.svg')} alt="block_hubs_all_motors_port_set_acceleration.svg" />
Elige con qué rapidez acelera el motor.

- Opciones: `predeterminado`, `rápido`, `equilibrado`, `suave`, `lento`, `muy lento`
- Solo motores con encoder.

### `establecer deceleración a …` (Gurú) {#block_hubs_all_motors_port_set_deceleration}
<img src={useBaseUrl('/img/blocks/block_hubs_all_motors_port_set_deceleration.svg')} alt="block_hubs_all_motors_port_set_deceleration.svg" />
Elige con qué rapidez frena el motor.

- Opciones: `predeterminado`, `rápido`, `equilibrado`, `suave`, `lento`, `muy lento`
- Solo motores con encoder.

## Valores del motor {#motor-values}

### `posición` (Principiante) {#block_hubs_all_motors_port_position}
<img src={useBaseUrl('/img/blocks/block_hubs_all_motors_port_position.svg')} alt="block_hubs_all_motors_port_position.svg" />
Devuelve la posición absoluta del motor.

- Solo motores con encoder.

### `posición relativa` (Principiante) {#block_hubs_all_motors_port_relative_position}
<img src={useBaseUrl('/img/blocks/block_hubs_all_motors_port_relative_position.svg')} alt="block_hubs_all_motors_port_relative_position.svg" />
Devuelve la posición relativa del motor, en grados.

- Solo motores con encoder.

### `velocidad` (Principiante) {#block_hubs_all_motors_port_speed}
<img src={useBaseUrl('/img/blocks/block_hubs_all_motors_port_speed.svg')} alt="block_hubs_all_motors_port_speed.svg" />
Devuelve la velocidad actual del motor.

- Con un motor con encoder (en Technic Hub, City Hub, BOOST Move Hub, Technic Move Hub, SPIKE / Robot Inventor, puertos 1–4 del BuWizz 3) el bloque devuelve la velocidad medida.
- Los hubs sin sensor de velocidad (BuWizz 2, puertos 5–6 del BuWizz 3, WeDo 2.0, SBrick, Mould King) devuelven la velocidad a la que funciona el puerto: esa velocidad tras un arranque y 0 tras una parada. El bloque **establecer velocidad a** por sí solo no la cambia hasta el siguiente arranque (en SBrick, un puerto en marcha adopta la nueva velocidad al instante).

### `potencia` (Avanzado) {#block_hubs_all_motors_port_power}
<img src={useBaseUrl('/img/blocks/block_hubs_all_motors_port_power.svg')} alt="block_hubs_all_motors_port_power.svg" />
Devuelve la potencia actual del motor.

- Hubs: [MINDSTORMS Robot Inventor](/docs/Application/Hubs/RobotInventorHub) (el bloque lleva el icono del hub).

## Robot Inventor {#robot-inventor-motors}

Estos bloques vienen de la app Robot Inventor y solo funcionan con los [hubs MINDSTORMS Robot Inventor y SPIKE Prime](/docs/Application/Hubs/RobotInventorHub). Llevan el icono del hub. Para conducir un robot de dos ruedas, consulta los bloques de [Movimiento](/docs/Application/BlockBuilder/Blocks/Movement).

### `iniciar motor en … % potencia` (Avanzado) {#block_ri_motor_start_power}
<img src={useBaseUrl('/img/blocks/block_ri_motor_start_power.svg')} alt="block_ri_motor_start_power.svg" />
Arranca los motores de los puertos seleccionados con la potencia indicada, de −100 a 100 % (75 % de forma predeterminada). A diferencia de **iniciar motor en … % velocidad**, el motor no mantiene una velocidad regulada: con carga se frena, como un motor sin encoder.

### `¿se interrumpió el motor?` (Gurú) {#block_ri_motor_was_interrupted}
<img src={useBaseUrl('/img/blocks/block_ri_motor_was_interrupted.svg')} alt="block_ri_motor_was_interrupted.svg" />
`true` si la última orden del motor de este puerto no terminó porque otro bloque de motor del mismo puerto la interrumpió.

## Technic Move Hub {#technic-move-hub}

El Technic Move Hub (de los coches teledirigidos LEGO® Technic) se puede programar de dos formas:

- **Bloques de puerto** (los bloques de motores anteriores). Los tres motores integrados del hub son puertos: `A` y `B` son los motores de tracción y `C` es el motor de dirección. Son motores con encoder, así que todos los bloques de motores anteriores funcionan con ellos, excepto **activar detección de bloqueo** y **potencia**. En los modelos de coche LEGO, `A` gira en sentido contrario a `B` para avanzar, y la dirección en `C` tiene topes: ejecuta **calibrar cremallera** en `C` una vez y después dirige con **ir a posición relativa** en `C` (0 es el centro). Las seis luces del hub son los puertos `1`–`6` de los [bloques de Luz](/docs/Application/BlockBuilder/Blocks/Light), y sus bloques de [inclinación, aceleración y orientación](/docs/Application/BlockBuilder/Blocks/Sensors#hub-tilt-and-orientation) funcionan como en el Technic Hub.
- **Bloques de perfil de coche** (a continuación): tracción, dirección, freno, pulso de potencia, luces y modo de potencia, mediante la configuración de coche cargada en el hub. Consulta [Configuraciones del Technic Move Hub](/docs/Application/Hubs/TechnicMoveHubConfigurations).

:::caution Una sola forma por hub
Los bloques de perfil y los bloques de puerto controlan los mismos motores y luces: gana la última orden, y un bloque de perfil recupera el control de los motores y las luces. La comprobación del programa en el editor de bloques lo avisa en cada bloque de puerto de ese hub: «… está controlado tanto por los bloques de su perfil de coche como por bloques de puertos».
:::

### `iniciar motores a … % velocidad` (Principiante) {#block_hubs_technicmove_motors_start_motors_at_speed}
<img src={useBaseUrl('/img/blocks/block_hubs_technicmove_motors_start_motors_at_speed.svg?v=20261128')} alt="block_hubs_technicmove_motors_start_motors_at_speed.svg" />
Arranca los motores de tracción a la velocidad indicada.

### `pulso de potencia` (Principiante) {#block_hubs_technicmove_motors_power_pulse}
<img src={useBaseUrl('/img/blocks/block_hubs_technicmove_motors_power_pulse.svg')} alt="block_hubs_technicmove_motors_power_pulse.svg" />
Envía un pulso de potencia a los motores de tracción.

- Uso típico: un impulso breve antes de los bloques siguientes.

### `detener motores` (Principiante) {#block_hubs_technicmove_motors_stop_motors}
<img src={useBaseUrl('/img/blocks/block_hubs_technicmove_motors_stop_motors.svg')} alt="block_hubs_technicmove_motors_stop_motors.svg" />
Detiene los motores de tracción.

### `ajustar el freno de los motores …` (Principiante) {#block_hubs_technicmove_motors_brake}
<img src={useBaseUrl('/img/blocks/block_hubs_technicmove_motors_brake.svg')} alt="block_hubs_technicmove_motors_brake.svg" />
Activa o desactiva el freno de los motores de tracción.

- Opciones: `apagado`, `activado`

### `establecer barra de dirección a …` (Principiante) {#block_hubs_technicmove_motors_set_steering_rack_to}
<img src={useBaseUrl('/img/blocks/block_hubs_technicmove_motors_set_steering_rack_to.svg')} alt="block_hubs_technicmove_motors_set_steering_rack_to.svg" />
Gira la dirección hasta la posición indicada.

### `calibrar barra de dirección` (Principiante) {#block_hubs_technicmove_motors_calibrate_steering_rack}
<img src={useBaseUrl('/img/blocks/block_hubs_technicmove_motors_calibrate_steering_rack.svg')} alt="block_hubs_technicmove_motors_calibrate_steering_rack.svg" />
Calibra la dirección con el algoritmo propio del hub, que encuentra automáticamente el rango de la dirección.

- La dirección debe tener topes mecánicos firmes (por ejemplo, los extremos de la cremallera de dirección).
