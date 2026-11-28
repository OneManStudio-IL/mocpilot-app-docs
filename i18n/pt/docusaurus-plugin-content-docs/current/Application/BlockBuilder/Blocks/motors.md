---
id: Motors
title: Motores
---

import useBaseUrl from '@docusaurus/useBaseUrl';

# Motores {#motors}

Os blocos de motor ligam, param e posicionam motores conectados às portas do hub e ajustam como eles se movem. A categoria aparece quando algum hub do perfil tem portas de motor. Em cada bloco, você escolhe o hub e uma ou mais portas.

Alguns blocos precisam de um motor com sensor de rotação integrado (encoder), como os motores angulares Technic, e de um hub capaz de controlá-lo. Esses blocos estão marcados como "motores com encoder". Eles não estão disponíveis para os hubs SBrick, SBrick Plus, BuWizz 2, WeDo 2.0 e Mould King. O Technic Move Hub também funciona com esses blocos (os motores dele são as portas `A`, `B` e `C`) e tem ainda os seus próprios blocos de perfil de carro: veja [Technic Move Hub](#technic-move-hub) no fim desta página.

## Acionar motores {#running-motors}

:::info Velocidade padrão: 75 %
Cada porta tem uma velocidade que os blocos sem entrada de velocidade própria usam (**iniciar motor**, **executar … por**, **ir … para a posição**). Ela é **75 %** até que **definir velocidade para** a altere, como nos apps LEGO® SPIKE™ e Robot Inventor. **Parar motor** não a redefine: depois de `definir velocidade para 60` → `iniciar motor` → `parar motor`, o próximo **iniciar motor** volta a rodar a 60 %. As entradas de velocidade dos blocos também vêm com 75 quando você os arrasta.

Isso vale para todos os hubs que o MOCPilot controla: BuWizz 2, BuWizz 3, os hubs LEGO Powered Up (Technic Hub, City Hub, BOOST Move Hub, Technic Move Hub), WeDo 2.0, SPIKE / Robot Inventor, SBrick e Mould King 4.0 / 6.0. Os programas que o hub Robot Inventor ou SPIKE executa sozinho a partir de um slot também usam 75 %.
:::

:::info Parada padrão: freio
Até que **definir motor para … ao parar** o altere, um motor para com **freio**, como nos apps LEGO® SPIKE™ e Robot Inventor: no fim de **executar … por** e **ir … para a posição**, e com **parar motor**. Isso vale para motores com encoder nos hubs LEGO Powered Up, para os hubs Robot Inventor e SPIKE e para o SBrick. Motores simples sem encoder, como os motores de trem, param como antes. Escolha **manter posição** ou **rolamento livre** com **definir motor para … ao parar**.

Nos hubs LEGO Powered Up (Technic Hub, City Hub, BOOST Move Hub), os blocos de motor esperam até que o hub informe que o movimento terminou, como no hub Robot Inventor, para que o próximo bloco não corte o fim do movimento.
:::

### `definir velocidade para …` (Avançado) {#block_hubs_all_motors_port_set_motor_speed}
<img src={useBaseUrl('/img/blocks/block_hubs_all_motors_port_set_motor_speed.svg?v=20261128')} alt="block_hubs_all_motors_port_set_motor_speed.svg" />
Define a velocidade (de −100 a 100 %) que **iniciar motor** e **executar … por** usam nestas portas. Este bloco não liga o motor sozinho. Sem ele, a velocidade é 75 %, e uma parada não a redefine.

### `iniciar motor …` (Iniciante) {#block_hubs_all_motors_port_start_motor}
<img src={useBaseUrl('/img/blocks/block_hubs_all_motors_port_start_motor.svg')} alt="block_hubs_all_motors_port_start_motor.svg" />
Liga o motor no sentido selecionado, com a velocidade definida por **definir velocidade para** (75 % se não tiver sido definida).

- Sentido: horário ou anti-horário

### `iniciar motor em … % velocidade` (Iniciante) {#block_hubs_all_motors_port_start_motor_at_speed}
<img src={useBaseUrl('/img/blocks/block_hubs_all_motors_port_start_motor_at_speed.svg?v=20261128')} alt="block_hubs_all_motors_port_start_motor_at_speed.svg" />
Liga o motor com a velocidade indicada, de −100 a 100 %. Uma velocidade negativa faz ele girar para o outro lado.

- Uso típico: dirigir com um joystick ou um slider: coloque o valor do controle no encaixe da velocidade.

### `parar motor` (Iniciante) {#block_hubs_all_motors_port_stop_motor}
<img src={useBaseUrl('/img/blocks/block_hubs_all_motors_port_stop_motor.svg')} alt="block_hubs_all_motors_port_stop_motor.svg" />
Para o motor. A velocidade definida por **definir velocidade para** permanece: o próximo **iniciar motor** volta a usá-la.

### `executar … por …` (Avançado) {#block_hubs_all_motors_port_run_for}
<img src={useBaseUrl('/img/blocks/block_hubs_all_motors_port_run_for.svg')} alt="block_hubs_all_motors_port_run_for.svg" />
Aciona o motor no sentido selecionado por um número de rotações, graus ou segundos.

- Sentido: horário ou anti-horário
- Unidades: `rotações`, `graus`, `segundos`
- Só motores com encoder.

### `executar por … em … % velocidade` (Avançado) {#block_hubs_all_motors_port_run_for_at_speed}
<img src={useBaseUrl('/img/blocks/block_hubs_all_motors_port_run_for_at_speed.svg?v=20261128')} alt="block_hubs_all_motors_port_run_for_at_speed.svg" />
Aciona o motor por um número de rotações, graus ou segundos com a velocidade indicada.

- Unidades: `rotações`, `graus`, `segundos`
- Só motores com encoder.

## Posição {#position}

### `ir … para a posição …` (Avançado) {#block_hubs_all_motors_port_go_to_position}
<img src={useBaseUrl('/img/blocks/block_hubs_all_motors_port_go_to_position.svg')} alt="block_hubs_all_motors_port_go_to_position.svg" />
Gira o motor até uma posição absoluta (a marca de zero do próprio motor).

- Caminho: `caminho mais curto`, `no sentido horário`, `no sentido anti-horário`
- Só motores com encoder.

### `ir para posição relativa … em … % velocidade` (Iniciante) {#block_hubs_all_motors_port_go_to_relative_position}
<img src={useBaseUrl('/img/blocks/block_hubs_all_motors_port_go_to_relative_position.svg?v=20261128')} alt="block_hubs_all_motors_port_go_to_relative_position.svg" />
Gira o motor até uma posição, em graus, contada a partir do ponto definido por **definir posição relativa**.

- Uso típico: direção com servo, em que o valor do joystick dá o ângulo.
- Só motores com encoder; no BuWizz 3, use o bloco abaixo.

### `ir para posição relativa …` (BuWizz 3) (Iniciante) {#block_hubs_buwizz3_motors_port_go_to_relative_position}
<img src={useBaseUrl('/img/blocks/block_hubs_buwizz3_motors_port_go_to_relative_position.svg')} alt="block_hubs_buwizz3_motors_port_go_to_relative_position.svg" />
A versão para BuWizz 3 do bloco acima, sem a entrada de velocidade.

- Hubs: BuWizz 3, com motores com encoder.

### `definir posição relativa …` (Iniciante) {#block_hubs_all_motors_port_set_relative_position}
<img src={useBaseUrl('/img/blocks/block_hubs_all_motors_port_set_relative_position.svg')} alt="block_hubs_all_motors_port_set_relative_position.svg" />
Declara que a posição atual do motor é o valor indicado. As posições relativas são contadas a partir dele.

- Só motores com encoder.

### `calibrar cremalheira … centro … graus …` (Iniciante) {#block_hubs_all_motors_port_calibrate_steering_rack}
<img src={useBaseUrl('/img/blocks/block_hubs_all_motors_port_calibrate_steering_rack.svg')} alt="block_hubs_all_motors_port_calibrate_steering_rack.svg" />
Encontra o centro e o curso de uma cremalheira de direção.

- O motor gira a cremalheira até as duas extremidades, mede até onde ela vai e coloca o resultado nas duas variáveis que você põe nos encaixes: a posição do centro e a amplitude em graus (do centro até uma extremidade). A cremalheira para no meio, e esse ponto passa a ser a posição relativa 0: controle a direção com **ir para posição relativa** `amplitude × joystick / 100`.
- A direção precisa ter batentes mecânicos firmes nas duas extremidades (o fim da cremalheira ou das engrenagens).
- Só motores com encoder.

## Configurações do motor {#motor-settings}

### `definir motor para … ao parar` (Guru) {#block_hubs_all_motors_port_set_motor_to_at_stop}
<img src={useBaseUrl('/img/blocks/block_hubs_all_motors_port_set_motor_to_at_stop.svg')} alt="block_hubs_all_motors_port_set_motor_to_at_stop.svg" />
Escolhe o que o motor faz quando para.

- `freio`: para rapidamente. Este é o padrão até que este bloco o altere.
- `manter posição`: mantém ativamente a posição (útil para a direção).
- `rolamento livre`: desacelera livremente.
- Só motores com encoder.

### `ativar detecção de bloqueio …` (Guru) {#block_hubs_all_motors_port_set_motors_stall_detection}
<img src={useBaseUrl('/img/blocks/block_hubs_all_motors_port_set_motors_stall_detection.svg')} alt="block_hubs_all_motors_port_set_motors_stall_detection.svg" />
Liga ou desliga a detecção de travamento. Com ela ligada, um motor que fica bloqueado desiste em vez de continuar forçando, e assim um bloco que espera pelo motor pode terminar.

- Hubs: [MINDSTORMS Robot Inventor](/docs/Application/Hubs/RobotInventorHub) (o bloco tem o ícone do hub).

### `definir aceleração para …` (Guru) {#block_hubs_all_motors_port_set_acceleration}
<img src={useBaseUrl('/img/blocks/block_hubs_all_motors_port_set_acceleration.svg')} alt="block_hubs_all_motors_port_set_acceleration.svg" />
Escolhe a rapidez com que o motor ganha velocidade.

- Opções: `padrão`, `rápido`, `equilibrado`, `suave`, `lento`, `muito lento`
- Só motores com encoder.

### `definir desaceleração para …` (Guru) {#block_hubs_all_motors_port_set_deceleration}
<img src={useBaseUrl('/img/blocks/block_hubs_all_motors_port_set_deceleration.svg')} alt="block_hubs_all_motors_port_set_deceleration.svg" />
Escolhe a rapidez com que o motor perde velocidade.

- Opções: `padrão`, `rápido`, `equilibrado`, `suave`, `lento`, `muito lento`
- Só motores com encoder.

## Valores do motor {#motor-values}

### `posição` (Iniciante) {#block_hubs_all_motors_port_position}
<img src={useBaseUrl('/img/blocks/block_hubs_all_motors_port_position.svg')} alt="block_hubs_all_motors_port_position.svg" />
Retorna a posição absoluta do motor.

- Só motores com encoder.

### `posição relativa` (Iniciante) {#block_hubs_all_motors_port_relative_position}
<img src={useBaseUrl('/img/blocks/block_hubs_all_motors_port_relative_position.svg')} alt="block_hubs_all_motors_port_relative_position.svg" />
Retorna a posição relativa do motor, em graus.

- Só motores com encoder.

### `velocidade` (Iniciante) {#block_hubs_all_motors_port_speed}
<img src={useBaseUrl('/img/blocks/block_hubs_all_motors_port_speed.svg')} alt="block_hubs_all_motors_port_speed.svg" />
Retorna a velocidade atual do motor.

- Com um motor com encoder (no Technic Hub, City Hub, BOOST Move Hub, Technic Move Hub, SPIKE / Robot Inventor, portas 1–4 do BuWizz 3), o bloco retorna a velocidade medida.
- Hubs sem sensor de velocidade (BuWizz 2, portas 5–6 do BuWizz 3, WeDo 2.0, SBrick, Mould King) retornam a velocidade em que a porta está funcionando: a velocidade após um início e 0 após uma parada. **Definir velocidade para** sozinho não a altera até o próximo início (no SBrick, uma porta em funcionamento assume a nova velocidade na hora).

### `potência` (Avançado) {#block_hubs_all_motors_port_power}
<img src={useBaseUrl('/img/blocks/block_hubs_all_motors_port_power.svg')} alt="block_hubs_all_motors_port_power.svg" />
Retorna a potência atual do motor.

- Hubs: [MINDSTORMS Robot Inventor](/docs/Application/Hubs/RobotInventorHub) (o bloco tem o ícone do hub).

## Robot Inventor {#robot-inventor-motors}

Estes blocos vêm do app Robot Inventor e só funcionam com os [hubs MINDSTORMS Robot Inventor e SPIKE Prime](/docs/Application/Hubs/RobotInventorHub). Eles têm o ícone do hub. Para dirigir um robô de duas rodas, veja os blocos de [Movimento](/docs/Application/BlockBuilder/Blocks/Movement).

### `iniciar motor em … % potência` (Avançado) {#block_ri_motor_start_power}
<img src={useBaseUrl('/img/blocks/block_ri_motor_start_power.svg')} alt="block_ri_motor_start_power.svg" />
Liga os motores nas portas selecionadas com a potência indicada, de −100 a 100 % (padrão 75 %). Ao contrário de **iniciar motor em … % velocidade**, o motor não mantém uma velocidade regulada: sob carga ele desacelera, como um motor sem encoder.

### `o motor foi interrompido?` (Guru) {#block_ri_motor_was_interrupted}
<img src={useBaseUrl('/img/blocks/block_ri_motor_was_interrupted.svg')} alt="block_ri_motor_was_interrupted.svg" />
`true` se o último comando do motor nesta porta não terminou porque outro bloco de motor na mesma porta o interrompeu.

## Technic Move Hub {#technic-move-hub}

O Technic Move Hub (dos carros de controle remoto LEGO® Technic) pode ser programado de duas maneiras:

- **Blocos de porta** (os blocos de motor acima). Os três motores integrados do hub são portas: `A` e `B` são os motores de tração, `C` é o motor da direção. São motores com encoder, então todos os blocos de motor acima funcionam com eles, exceto **ativar detecção de bloqueio** e **potência**. Nos modelos de carro LEGO, `A` gira no sentido contrário ao de `B` para andar para frente, e a direção em `C` tem batentes: execute **calibrar cremalheira** em `C` uma vez e depois controle a direção com **ir para posição relativa** em `C` (0 é o centro). As seis luzes do hub são as portas `1`–`6` dos [blocos de Luz](/docs/Application/BlockBuilder/Blocks/Light), e os blocos de [inclinação, aceleração e orientação](/docs/Application/BlockBuilder/Blocks/Sensors#hub-tilt-and-orientation) dele funcionam como no Technic Hub.
- **Blocos de perfil de carro** (abaixo): tração, direção, freio, pulso de potência, luzes e modo de potência, pela configuração de carro carregada no hub. Veja [Configurações do Technic Move Hub](/docs/Application/Hubs/TechnicMoveHubConfigurations).

:::caution Uma só maneira por hub
Os blocos de perfil e os blocos de porta comandam os mesmos motores e luzes: vale o último comando, e um bloco de perfil retoma o controle dos motores e das luzes. A verificação do programa no editor de blocos avisa sobre isso em cada bloco de porta desse hub: "… é controlado tanto pelos blocos do seu perfil de carro como por blocos de portas".
:::

### `iniciar motores em … % velocidade` (Iniciante) {#block_hubs_technicmove_motors_start_motors_at_speed}
<img src={useBaseUrl('/img/blocks/block_hubs_technicmove_motors_start_motors_at_speed.svg?v=20261128')} alt="block_hubs_technicmove_motors_start_motors_at_speed.svg" />
Liga os motores de tração com a velocidade indicada.

### `pulso de potência` (Iniciante) {#block_hubs_technicmove_motors_power_pulse}
<img src={useBaseUrl('/img/blocks/block_hubs_technicmove_motors_power_pulse.svg')} alt="block_hubs_technicmove_motors_power_pulse.svg" />
Envia um pulso de potência aos motores de tração.

- Uso típico: um impulso curto antes dos próximos blocos.

### `parar motores` (Iniciante) {#block_hubs_technicmove_motors_stop_motors}
<img src={useBaseUrl('/img/blocks/block_hubs_technicmove_motors_stop_motors.svg')} alt="block_hubs_technicmove_motors_stop_motors.svg" />
Para os motores de tração.

### `definir o freio dos motores …` (Iniciante) {#block_hubs_technicmove_motors_brake}
<img src={useBaseUrl('/img/blocks/block_hubs_technicmove_motors_brake.svg')} alt="block_hubs_technicmove_motors_brake.svg" />
Liga ou desliga o freio dos motores de tração.

- Opções: `desligado`, `ativado`

### `definir barra de direção para …` (Iniciante) {#block_hubs_technicmove_motors_set_steering_rack_to}
<img src={useBaseUrl('/img/blocks/block_hubs_technicmove_motors_set_steering_rack_to.svg')} alt="block_hubs_technicmove_motors_set_steering_rack_to.svg" />
Gira a direção até a posição indicada.

### `calibrar barra de direção` (Iniciante) {#block_hubs_technicmove_motors_calibrate_steering_rack}
<img src={useBaseUrl('/img/blocks/block_hubs_technicmove_motors_calibrate_steering_rack.svg')} alt="block_hubs_technicmove_motors_calibrate_steering_rack.svg" />
Calibra a direção com o algoritmo do próprio hub, que encontra a amplitude da direção automaticamente.

- A direção precisa ter batentes mecânicos firmes (por exemplo, as extremidades da cremalheira).
