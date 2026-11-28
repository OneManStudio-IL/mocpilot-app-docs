---
id: Motors
title: Motors
---

import useBaseUrl from '@docusaurus/useBaseUrl';

# Motors

Motor blocks start, stop and position motors connected to hub ports, and tune how they move. The category appears when a hub in the profile has motor ports. In every block you pick the hub and one or more ports.

Some blocks need a motor with a built-in rotation sensor (encoder), such as the Technic angular motors, and a hub that can control it. These blocks are marked "encoder motors". They aren't available for SBrick, SBrick Plus, BuWizz 2, WeDo 2.0 and Mould King hubs. The Technic Move Hub works with these blocks too (its motors are ports `A`, `B` and `C`) and also has its own car profile blocks: see [Technic Move Hub](#technic-move-hub) at the end of this page.

## Running motors

:::info Default speed: 75 %
Each port has a speed that the blocks without a speed input of their own use (**start motor**, **run … for**, **go … to position**). It's **75 %** until **set speed to** changes it, as in the LEGO® SPIKE™ and Robot Inventor apps. **Stop motor** doesn't reset it: after `set speed to 60` → `start motor` → `stop motor`, the next **start motor** runs at 60 % again. The speed inputs of the blocks are also 75 when you drag them in.

This applies to every hub MOCPilot drives: BuWizz 2, BuWizz 3, the LEGO Powered Up hubs (Technic Hub, City Hub, BOOST Move Hub, Technic Move Hub), WeDo 2.0, SPIKE / Robot Inventor, SBrick and Mould King 4.0 / 6.0. Programs that the Robot Inventor or SPIKE hub runs by itself from a slot use 75 % too.
:::

:::info Default stop: brake
Until **set motor to … at stop** changes it, a motor stops with **brake**, as in the LEGO® SPIKE™ and Robot Inventor apps: at the end of **run … for** and **go … to position**, and with **stop motor**. This applies to encoder motors on the LEGO Powered Up hubs, to the Robot Inventor and SPIKE hubs and to SBrick. Simple motors without an encoder, such as train motors, stop as before. Choose **hold position** or **coast** with **set motor to … at stop**.

On the LEGO Powered Up hubs (Technic Hub, City Hub, BOOST Move Hub), the motor blocks wait until the hub reports that the move is done, as on the Robot Inventor hub, so the next block doesn't cut off the end of the move.
:::

### `set speed to …` (Advanced) {#block_hubs_all_motors_port_set_motor_speed}
<img src={useBaseUrl('/img/blocks/block_hubs_all_motors_port_set_motor_speed.svg?v=20261128')} alt="block_hubs_all_motors_port_set_motor_speed.svg" />
Sets the speed (from −100 to 100 %) that **start motor** and **run … for** use on these ports. This block doesn't start the motor by itself. Without it the speed is 75 %, and a stop doesn't reset it.

### `start motor …` (Beginner) {#block_hubs_all_motors_port_start_motor}
<img src={useBaseUrl('/img/blocks/block_hubs_all_motors_port_start_motor.svg')} alt="block_hubs_all_motors_port_start_motor.svg" />
Starts the motor in the selected direction at the speed set by **set speed to** (75 % if it wasn't set).

- Direction: clockwise or counterclockwise

### `start motor at … % speed` (Beginner) {#block_hubs_all_motors_port_start_motor_at_speed}
<img src={useBaseUrl('/img/blocks/block_hubs_all_motors_port_start_motor_at_speed.svg?v=20261128')} alt="block_hubs_all_motors_port_start_motor_at_speed.svg" />
Starts the motor at the given speed, from −100 to 100 %. A negative speed turns it the other way.

- Typical use: drive from a joystick or a slider: put the control's value into the speed slot.

### `stop motor` (Beginner) {#block_hubs_all_motors_port_stop_motor}
<img src={useBaseUrl('/img/blocks/block_hubs_all_motors_port_stop_motor.svg')} alt="block_hubs_all_motors_port_stop_motor.svg" />
Stops the motor. The speed set by **set speed to** stays: the next **start motor** runs at it again.

### `run … for …` (Advanced) {#block_hubs_all_motors_port_run_for}
<img src={useBaseUrl('/img/blocks/block_hubs_all_motors_port_run_for.svg')} alt="block_hubs_all_motors_port_run_for.svg" />
Runs the motor in the selected direction for a number of rotations, degrees or seconds.

- Direction: clockwise or counterclockwise
- Units: `rotations`, `degrees`, `seconds`
- Encoder motors only.

### `run for … at … % speed` (Advanced) {#block_hubs_all_motors_port_run_for_at_speed}
<img src={useBaseUrl('/img/blocks/block_hubs_all_motors_port_run_for_at_speed.svg?v=20261128')} alt="block_hubs_all_motors_port_run_for_at_speed.svg" />
Runs the motor for a number of rotations, degrees or seconds at the given speed.

- Units: `rotations`, `degrees`, `seconds`
- Encoder motors only.

## Position

### `go … to position …` (Advanced) {#block_hubs_all_motors_port_go_to_position}
<img src={useBaseUrl('/img/blocks/block_hubs_all_motors_port_go_to_position.svg')} alt="block_hubs_all_motors_port_go_to_position.svg" />
Turns the motor to an absolute position (the motor's own zero mark).

- Path: `shortest path`, `clockwise`, `counterclockwise`
- Encoder motors only.

### `go to relative position … at … % speed` (Beginner) {#block_hubs_all_motors_port_go_to_relative_position}
<img src={useBaseUrl('/img/blocks/block_hubs_all_motors_port_go_to_relative_position.svg?v=20261128')} alt="block_hubs_all_motors_port_go_to_relative_position.svg" />
Turns the motor to a position, in degrees, counted from the point set by **set relative position to**.

- Typical use: steering with a servo, where the joystick value gives the angle.
- Encoder motors only; on BuWizz 3 use the block below.

### `go to relative position …` (BuWizz 3) (Beginner) {#block_hubs_buwizz3_motors_port_go_to_relative_position}
<img src={useBaseUrl('/img/blocks/block_hubs_buwizz3_motors_port_go_to_relative_position.svg')} alt="block_hubs_buwizz3_motors_port_go_to_relative_position.svg" />
The BuWizz 3 version of the block above, without the speed input.

- Hubs: BuWizz 3, with encoder motors.

### `set relative position to …` (Beginner) {#block_hubs_all_motors_port_set_relative_position}
<img src={useBaseUrl('/img/blocks/block_hubs_all_motors_port_set_relative_position.svg')} alt="block_hubs_all_motors_port_set_relative_position.svg" />
Declares the motor's current position to be the given value. Relative positions are counted from it.

- Encoder motors only.

### `calibrate rack … center … degrees …` (Beginner) {#block_hubs_all_motors_port_calibrate_steering_rack}
<img src={useBaseUrl('/img/blocks/block_hubs_all_motors_port_calibrate_steering_rack.svg')} alt="block_hubs_all_motors_port_calibrate_steering_rack.svg" />
Finds the center and the travel of a steering rack.

- The motor turns the rack to both ends, measures how far it can go and puts the result into the two variables you place in the slots: the center position and the range in degrees (from the center to one end). The rack stops in the middle, and that point becomes relative position 0: steer with **go to relative position** `range × joystick / 100`.
- The steering must have hard mechanical stops at both ends (the end of the rack or the gearing).
- Encoder motors only.

## Motor settings

### `set motor to … at stop` (Guru) {#block_hubs_all_motors_port_set_motor_to_at_stop}
<img src={useBaseUrl('/img/blocks/block_hubs_all_motors_port_set_motor_to_at_stop.svg')} alt="block_hubs_all_motors_port_set_motor_to_at_stop.svg" />
Chooses what the motor does when it stops.

- `brake`: stops quickly. This is the default until this block changes it.
- `hold position`: actively holds its position (useful for steering).
- `coast`: spins down freely.
- Encoder motors only.

### `turn stall detection …` (Guru) {#block_hubs_all_motors_port_set_motors_stall_detection}
<img src={useBaseUrl('/img/blocks/block_hubs_all_motors_port_set_motors_stall_detection.svg')} alt="block_hubs_all_motors_port_set_motors_stall_detection.svg" />
Turns stall detection on or off. With it on, a motor that gets blocked gives up instead of pushing on, so a block that waits for the motor can finish.

- Hubs: [MINDSTORMS Robot Inventor](/docs/Application/Hubs/RobotInventorHub) (the block has the hub icon).

### `set acceleration to …` (Guru) {#block_hubs_all_motors_port_set_acceleration}
<img src={useBaseUrl('/img/blocks/block_hubs_all_motors_port_set_acceleration.svg')} alt="block_hubs_all_motors_port_set_acceleration.svg" />
Chooses how quickly the motor speeds up.

- Options: `default`, `fast`, `balanced`, `smooth`, `slow`, `very slow`
- Encoder motors only.

### `set deceleration to …` (Guru) {#block_hubs_all_motors_port_set_deceleration}
<img src={useBaseUrl('/img/blocks/block_hubs_all_motors_port_set_deceleration.svg')} alt="block_hubs_all_motors_port_set_deceleration.svg" />
Chooses how quickly the motor slows down.

- Options: `default`, `fast`, `balanced`, `smooth`, `slow`, `very slow`
- Encoder motors only.

## Motor values

### `position` (Beginner) {#block_hubs_all_motors_port_position}
<img src={useBaseUrl('/img/blocks/block_hubs_all_motors_port_position.svg')} alt="block_hubs_all_motors_port_position.svg" />
Returns the motor's absolute position.

- Encoder motors only.

### `relative position` (Beginner) {#block_hubs_all_motors_port_relative_position}
<img src={useBaseUrl('/img/blocks/block_hubs_all_motors_port_relative_position.svg')} alt="block_hubs_all_motors_port_relative_position.svg" />
Returns the motor's relative position, in degrees.

- Encoder motors only.

### `speed` (Beginner) {#block_hubs_all_motors_port_speed}
<img src={useBaseUrl('/img/blocks/block_hubs_all_motors_port_speed.svg')} alt="block_hubs_all_motors_port_speed.svg" />
Returns the motor's current speed.

- With an encoder motor (on the Technic Hub, City Hub, BOOST Move Hub, Technic Move Hub, SPIKE / Robot Inventor, BuWizz 3 ports 1–4) the block returns the measured speed.
- Hubs without a speed sensor (BuWizz 2, BuWizz 3 ports 5–6, WeDo 2.0, SBrick, Mould King) return the speed the port is running at: the speed after a start and 0 after a stop. **Set speed to** alone doesn't change it until the next start (on SBrick a running port takes the new speed at once).

### `power` (Advanced) {#block_hubs_all_motors_port_power}
<img src={useBaseUrl('/img/blocks/block_hubs_all_motors_port_power.svg')} alt="block_hubs_all_motors_port_power.svg" />
Returns the motor's current power.

- Hubs: [MINDSTORMS Robot Inventor](/docs/Application/Hubs/RobotInventorHub) (the block has the hub icon).

## Robot Inventor {#robot-inventor-motors}

These blocks come from the Robot Inventor app and work only with the [MINDSTORMS Robot Inventor and SPIKE Prime hubs](/docs/Application/Hubs/RobotInventorHub). They carry the hub icon. To drive a two-wheeled robot, see the [Movement](/docs/Application/BlockBuilder/Blocks/Movement) blocks.

### `start motor at … % power` (Advanced) {#block_ri_motor_start_power}
<img src={useBaseUrl('/img/blocks/block_ri_motor_start_power.svg')} alt="block_ri_motor_start_power.svg" />
Starts the motors on the selected ports at the given power, from −100 to 100 % (default 75 %). Unlike **start motor at … % speed**, the motor doesn't keep a regulated speed: under load it slows down, like a motor without an encoder.

### `was the motor interrupted?` (Guru) {#block_ri_motor_was_interrupted}
<img src={useBaseUrl('/img/blocks/block_ri_motor_was_interrupted.svg')} alt="block_ri_motor_was_interrupted.svg" />
`true` if the last command of the motor on this port didn't finish because another motor block on the same port cut it short.

## Technic Move Hub {#technic-move-hub}

The Technic Move Hub (in the LEGO® Technic remote-controlled cars) can be programmed in two ways:

- **Port blocks** (the motor blocks above). The hub's three built-in motors are ports: `A` and `B` are the drive motors, `C` is the steering motor. They are encoder motors, so every motor block above works on them except **turn stall detection** and **power**. In the LEGO car models, `A` turns the other way than `B` to drive forward, and the steering on `C` has end stops: run **calibrate rack** on `C` once, then steer with **go to relative position** on `C` (0 is the center). The hub's six lights are ports `1`–`6` of the [light blocks](/docs/Application/BlockBuilder/Blocks/Light), and its [tilt, acceleration and orientation](/docs/Application/BlockBuilder/Blocks/Sensors#hub-tilt-and-orientation) blocks work as on the Technic Hub.
- **Car profile blocks** (below): drive, steer, brake, power pulse, lights and power mode, through the car configuration loaded into the hub. See [Technic Move Hub configurations](/docs/Application/Hubs/TechnicMoveHubConfigurations).

:::caution Use one way per hub
The profile blocks and the port blocks command the same motors and lights: the last command wins, and a profile block takes the motors and lights back. The program check in the block editor warns about it on every port block of that hub: "… is controlled both by its car profile blocks and by port blocks".
:::

### `start motors at … % speed` (Beginner) {#block_hubs_technicmove_motors_start_motors_at_speed}
<img src={useBaseUrl('/img/blocks/block_hubs_technicmove_motors_start_motors_at_speed.svg?v=20261128')} alt="block_hubs_technicmove_motors_start_motors_at_speed.svg" />
Starts the drive motors at the given speed.

### `power pulse` (Beginner) {#block_hubs_technicmove_motors_power_pulse}
<img src={useBaseUrl('/img/blocks/block_hubs_technicmove_motors_power_pulse.svg')} alt="block_hubs_technicmove_motors_power_pulse.svg" />
Sends a power pulse to the drive motors.

- Typical use: a short boost before the next blocks.

### `stop motors` (Beginner) {#block_hubs_technicmove_motors_stop_motors}
<img src={useBaseUrl('/img/blocks/block_hubs_technicmove_motors_stop_motors.svg')} alt="block_hubs_technicmove_motors_stop_motors.svg" />
Stops the drive motors.

### `set motors brake …` (Beginner) {#block_hubs_technicmove_motors_brake}
<img src={useBaseUrl('/img/blocks/block_hubs_technicmove_motors_brake.svg')} alt="block_hubs_technicmove_motors_brake.svg" />
Turns the drive motors' brake on or off.

- Options: `off`, `on`

### `set steering rack to …` (Beginner) {#block_hubs_technicmove_motors_set_steering_rack_to}
<img src={useBaseUrl('/img/blocks/block_hubs_technicmove_motors_set_steering_rack_to.svg')} alt="block_hubs_technicmove_motors_set_steering_rack_to.svg" />
Turns the steering to the given position.

### `calibrate steering rack` (Beginner) {#block_hubs_technicmove_motors_calibrate_steering_rack}
<img src={useBaseUrl('/img/blocks/block_hubs_technicmove_motors_calibrate_steering_rack.svg')} alt="block_hubs_technicmove_motors_calibrate_steering_rack.svg" />
Calibrates the steering with the hub's own algorithm, which finds the steering range automatically.

- The steering must have hard mechanical stops (for example, the ends of the steering rack).
