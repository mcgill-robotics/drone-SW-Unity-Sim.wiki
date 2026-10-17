# drone-SW-Unity-Sim

This is our drone simulator, built in Unity. Unity handles the physics, sensors and cameras, and
the real PX4 flight code (PX4 SITL) runs on top of it, the same way it would with Gazebo. So
anything that talks to PX4 (QGroundControl, our ROS 2 stack, MAVLink scripts) works with the sim
without any changes.

[todo: image of the X500 flying in the sim with the chase camera]

## What works right now

- PX4 v1.17.0 SITL running in lockstep with Unity
- Two vehicles:
  - **X500**: PX4's standard quad, using the numbers from PX4's own Gazebo model. Takes off,
    hovers, flies to waypoints and lands.
  - **Quadplane**: 4 lift rotors, a pusher prop and a wing. Takes off, transitions to
    wing-borne flight, flies missions, transitions back and lands. The mass (6.5 kg) and prop
    size (16 inch) are ours, but thrust and aerodynamics are placeholders for now.
- Simulated IMU, magnetometer, barometer, airspeed and GPS, all with noise
- Forward and down cameras, IMU and ground truth published to ROS 2
- A scripted flight test that gives you a pass or fail
- drone-2027's 9 flight checks pass against the X500

So far it's only been tested on macOS (Apple silicon).

## What's not there yet

- Real quadplane numbers (waiting on the airframe team)
- A real world: it's a flat plane with a runway, no terrain or obstacles
- Depth cameras or LiDAR
- CI: the tests only run inside the Unity editor

## Pages

- [Setup](Setup): install everything and get your first flight
- [How It Works](How-It-Works): the big picture, what talks to what, and the main ideas
- [Working on the Sim](Working-on-the-Sim): where things are in the code, changing a vehicle,
  tests and ROS topics

The code is in the main repo: https://github.com/mcgill-robotics/drone-SW-Unity-Sim
