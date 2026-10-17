# How It Works

The short version: PX4 thinks it's flying a real drone. Unity plays the part of the real world.

## The big picture

```
QGroundControl ── MAVLink UDP 14550 ──┐
MAVLink scripts ─ MAVLink UDP 14540 ──┤
                                      ▼
Unity ──── HIL MAVLink, TCP 4560 ──► PX4 SITL ── uXRCE-DDS, UDP 8888 ──► ROS 2
  │                                                                       ▲
  └──────── cameras, IMU, ground truth, /clock (ROS TCP endpoint) ────────┘
```

[todo: cleaner diagram of the same thing]

**PX4 SITL** ("software in the loop") is the real PX4 flight code, just compiled for your
computer instead of the flight controller. It doesn't know it's in a sim: it gets sensor readings
and sends out motor commands, exactly like on the drone.

**Unity** is everything PX4 can't see: the physics, the sensors and the cameras. It reads PX4's
motor commands, turns them into forces on the vehicle, and sends back what the sensors would
measure.

Everything above PX4 (QGC, our ROS 2 code, scripts) only talks to PX4, so it can't tell the sim
from the real drone. That's the point: the code we test here is the same code that flies.

| Process | What it does | Ports |
|---|---|---|
| Unity | Physics, sensors, rendering | Listens on TCP 4560 for PX4; connects to the ROS TCP endpoint on TCP 10000 |
| PX4 SITL | The real autopilot code | MAVLink on UDP 14550 (QGC) and 14540 (scripts); uXRCE-DDS on UDP 8888 |
| QGroundControl | Monitoring, params, missions, logs | Talks to PX4 |
| Micro XRCE-DDS agent | Turns PX4's internal topics into ROS 2 `/fmu/...` topics | PX4 and ROS 2 |
| ROS TCP endpoint | Turns Unity's topics into ROS 2 topics | Unity and ROS 2 |

## Lockstep: how Unity and PX4 stay in sync

Unity talks to PX4 the same way Gazebo Classic does, with MAVLink "HIL" messages. Every physics
step (250 times a second):

1. Unity sends the sensor readings (IMU, magnetometer, barometer, airspeed), plus GPS at 10 Hz.
2. Unity **waits** for PX4 to answer with motor and servo commands.
3. Unity applies the commands and steps the physics.

Because Unity waits every step, sim time only moves forward when PX4 has answered. On a slow
computer the sim just runs slower than real time instead of feeding PX4 stale data. PX4 uses the
sim's time as its clock, so it doesn't notice.

If PX4 stops answering for 3 steps (say it crashed), Unity stops waiting and keeps going on its
own until PX4 comes back.

## Coordinate frames

This is the part that trips everyone up. There are three different conventions:

| Where | Convention |
|---|---|
| Unity | Left-handed. x = right (east), y = up, z = forward (north) |
| PX4 | World NED (north, east, down), body FRD (forward, right, down) |
| ROS topics from the sim | World ENU (east, north, up), body FLU (forward, left, up), as in REP 103 |

[todo: image showing the three sets of axes on the drone]

Each conversion lives in one place in the code and has unit tests, so you shouldn't need to redo
this math yourself. If you ever do: rotation rates don't just swap axes between left- and
right-handed frames, they also flip sign.

## Sensors

- **IMU:** acceleration and rotation rate where the IMU is mounted, plus white noise and a bias
  that slowly drifts. PX4 and the ROS IMU topic read the same simulated IMU.
- **Magnetometer, barometer, airspeed, GPS:** computed from the true state, plus noise.
- **Cameras:** a forward camera and a down camera, rendered in Unity and published as JPEG with
  matching camera info.

Every sensor needs *some* noise. PX4 marks a sensor as failed if it keeps reporting the exact same
value, so a perfect sensor on a parked drone would get rejected.

## Vehicle physics

All forces go on one rigid body. Unity doesn't do any control or mixing: PX4 decides what each
motor and servo should do, Unity just turns that into forces.

- **Rotor:** thrust goes up with speed squared, and speed follows the command with a small lag.
  Also adds the reaction torque that makes a quad yaw.
- **Wing:** lift that grows with angle of attack until it stalls, plus drag, sideforce and some
  stability and damping.
- **Control surface:** a turning force that grows with airspeed and deflection.
- **Wind:** a steady wind plus slow gusts.

The X500's numbers come from PX4's own Gazebo model. The quadplane's thrust and aero are guesses
that are good enough for PX4 to fly it, and will be replaced with measured values.

## Home and GPS

The sim has a "geo origin": the latitude, longitude and altitude of the middle of the Unity world.
Unity uses it to turn positions into GPS coordinates. PX4 sets its home from that GPS, which is
why you change the home location on the Unity side (see [Setup](Setup#changing-the-home-location)).

The magnetic field comes from the same table PX4 uses to check its compass, so the simulated
compass always agrees with what PX4 expects, wherever home is.

## Scenes are built from code

The two scenes aren't edited by hand. `SceneBuilder.cs` builds them from scratch, and every
vehicle number (mass, thrust, rotor positions, sensors) lives in that file. That way a change to a
vehicle shows up as a readable diff instead of a huge scene file change. More on that in
[Working on the Sim](Working-on-the-Sim).
