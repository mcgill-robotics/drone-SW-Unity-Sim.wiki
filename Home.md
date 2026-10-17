# drone-SW-Unity-Sim

Unity sim for the drone. Unity does physics, sensors and cameras, PX4 SITL runs the real flight
code on top (same setup as with Gazebo). QGC, ROS 2 and MAVLink scripts talk to PX4 like normal,
they don't know it's a sim.

[todo: image of the X500 flying in the sim]

## Done

- PX4 v1.17.0 SITL in lockstep with Unity
- X500 quad, numbers from PX4's Gazebo model: takeoff, hover, waypoints, landing
- Quadplane (4 lift rotors + pusher): takeoff, transition, missions on the wing, transition back,
  landing
- IMU, mag, baro, airspeed and GPS, all with noise
- Forward + down cameras, IMU and ground truth over ROS 2
- Flight test script with pass/fail
- drone-2027's 9 flight checks pass on the X500
- Tested on macOS (Apple silicon)

## Todo

- Real quadplane numbers. Mass (6.5 kg) and props (16") are ours, thrust and aero are
  placeholders until airframe has data
- World is a flat plane with a runway, no terrain or obstacles
- No depth camera or LiDAR
- No CI, tests only run in the editor
- Not tested on Linux or Windows

## Pages

- [Setup](Setup)
- [Architecture](Architecture)
- [Development](Development)

Repo: https://github.com/mcgill-robotics/drone-SW-Unity-Sim
