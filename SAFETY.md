# Safety — Arm Control for Arctos

Read this before the first use. A robot arm is strong and fast enough to hurt you.

## Before you start
- Keep people, pets and loose objects out of the arm's reach.
- Keep a hand near **STOP** (or press **Space** / **Esc**). STOP halts every motor at once and stays latched until you press **Clear fault**.
- Use the app's STOP first. Pull the 24 V plug only in a real emergency: the driver maker says plugging or unplugging cables while powered can damage a driver.
- Start with the belts off on a new build, then belts on at low speed.

## What the app does for you
- **Nothing moves when you connect.** The app only reads the drivers. You press Enable yourself.
- **The bus must be stable for 60 s** (every driver answering) before Enable works.
- **One checked path** for every move. It checks soft limits, speed limits and whether the joint is homed and set up.
- **New settings move small and slow.** A joint whose direction, gear ratio and limits are not confirmed in Setup can only move ±10° from where it was enabled, at 10 % speed.
- **It stops everything when:**
  - a driver stops answering during a move;
  - a joint falls behind its command (blocked, overloaded or jammed);
  - a driver's stall protection trips;
  - a limit sensor is touched during a move;
  - a driver restarts (its zero is lost, so you must home it again);
  - the app window stops answering or closes during a move.
- **Drivers with firmware 1.0.9** also stop by themselves if the app goes silent for 0.5 s (driver heartbeat), and they get a second "falling behind" check inside the driver. On a very busy computer this heartbeat can stop a move: the event log then says "stopped by its driver watchdog". Close other programs.
- **Disable is refused while a joint moves.** Press STOP first. A loose shoulder or elbow falls under its own weight.
- **Pause** stops the current move at once (normal slow-down, not a fault). **Resume** checks the move again and goes on to the same point.
- **Zero here** is only for a joint whose home sensor is broken or not wired yet. Use Home on every joint with a working sensor.
- **A new home angle** un-homes that joint and clears its saved limits: home it and save the limits again.
- **Tool moves and programs** need every joint homed and set up, and the 3D model checked against the real arm. Every point and every move between points is checked for the table, the arm's own body and its reach before anything moves.
- **New or changed programs** must be previewed in 3D, then run step by step at 10 %, before a full run.
- **Never changed by the app:** a driver's CAN ID, CAN speed, checksum mode, PID values and factory reset. These can make a driver unreachable.

## Closing the app
- Closing the window or the app stops every motor. The motors stay **enabled and holding**, so the arm does not drop.
- To free the joints, hold the arm and press **Disable all**, or switch off the 24 V supply when the arm is resting.

## Setup order (Setup screen)
1. Direction of each joint. 2. Gear ratio (move 30°, measure). 3. Wrist mixing (B and C). 4. Home all. 5. Soft limits (jog to each end, save). 6. 3D check. 7. Gripper bytes.

## Known limits
- The collision check covers the real part shapes with small spheres (about 18 mm), plus 5 mm of clearance. Cables, tools in the gripper and anything you added to the arm are not in the model. Keep extra room.
- Older driver firmware (before 1.0.9) has no driver heartbeat. On firmware 1.0.6 or older, a joint can go limp after homing; hold the arm during its first home.
- The simulated arm in the app is for learning. It does not prove that the real arm is safe.
