# Working on the Sim

Where things are, and how to make the common changes.

## Where the code is

```
Assets/_Project/Scripts/     all the runtime code (namespace DroneSim)
  Bridge/      the PX4 connection and the MAVLink encoder
  Vehicle/     Rotor, Wing, ControlSurface, VehicleActuators, ManualControl (keyboard flying)
  Sensors/     IMU model, cameras, ground truth, sensor delay
  World/       GeoOrigin (home + GPS math), magnetic field table, Wind
  Core/        settings, ROS topic names, ROS clock, publisher base class, reset
  UserCamera/  chase camera and free camera
  Utils/       noise helpers
Assets/Editor/DroneSim/      SceneBuilder: builds both scenes
Assets/Tests/EditMode/       unit tests
tools/                       px4_flight_test.py
missions/                    QGC mission for the quadplane
```

The scene-wide stuff (`SimSettings`, `ROSSettings`, `GeoOrigin`, `Wind`) sits as components on
the `Managers` object in each scene.

## Changing a vehicle

Don't edit the scenes by hand. Instead:

1. Change the numbers in `Assets/Editor/DroneSim/SceneBuilder.cs` (mass, thrust, rotor
   positions, inertia, sensor positions...).
2. In Unity, run **Drone Sim > Build Flight Scenes** (or build just one scene from the same menu).
3. Commit both the builder and the regenerated scenes.

[todo: image of the Drone Sim menu in Unity]

Anything you tweak in the Inspector gets wiped the next time someone rebuilds the scenes, so put
it in the builder if you want to keep it.

### Quadplane channels

PX4 sends 16 output channels. The quadplane uses these, from PX4's
`1040_gazebo-classic_standard_vtol` airframe:

| Channel | What | Range | Notes |
|---|---|---|---|
| 0 | Lift rotor front-right | 0..1 | spins CCW |
| 1 | Lift rotor rear-left | 0..1 | spins CCW |
| 2 | Lift rotor front-left | 0..1 | spins CW |
| 3 | Lift rotor rear-right | 0..1 | spins CW |
| 4 | Pusher | 0..1 | |
| 5 | Left aileron | -1..1 | positive rolls left |
| 6 | Right aileron | -1..1 | positive rolls right |
| 7 | Elevator | -1..1 | positive pitches nose up |

There's no rudder. The X500 uses channels 0 to 3 in the same order. The same table is in the code
as `StandardVtolChannels`. When our real aircraft gets its own PX4 airframe, update
`StandardVtolChannels`, the builder and this table together.

## Keys

With the Game view focused:

- `R` resets the vehicle to where it started.
- `M` toggles keyboard flying (no PX4 needed):
  - `Shift` / `Ctrl`: lift rotors up / down
  - `W` / `S`: pitch, `A` / `D`: roll, `Q` / `E`: yaw
  - `Up` / `Down`: pusher
  - `Space`: cut all motors
- Right drag orbits the chase camera, scroll zooms.

## Tests

The unit tests cover the risky math: the MAVLink messages (checked byte for byte against
pymavlink), the frame conversions, the GPS math, the magnetic field and the actuators.

In Unity: **Window > General > Test Runner > EditMode > Run All**.

From a terminal, with the editor closed:

```bash
/Applications/Unity/Hub/Editor/6000.6.0f1/Unity.app/Contents/MacOS/Unity -batchmode -nographics \
  -projectPath . -runTests -testPlatform EditMode -testResults results.xml -logFile test.log
```

For a real end-to-end check, run `tools/px4_flight_test.py` with PX4 connected (see
[Setup](Setup#4-fly-it)).

## ROS topics

These come from Unity through the ROS TCP endpoint:

| Topic | Type | Rate |
|---|---|---|
| `/clock` | rosgraph_msgs/Clock | 10 Hz |
| `/sim/imu/data` | sensor_msgs/Imu | 10 Hz |
| `/sim/forward_cam/image_raw/compressed` | sensor_msgs/CompressedImage | 10 Hz |
| `/sim/forward_cam/camera_info` | sensor_msgs/CameraInfo | 10 Hz |
| `/sim/down_cam/image_raw/compressed` | sensor_msgs/CompressedImage | 10 Hz |
| `/sim/down_cam/camera_info` | sensor_msgs/CameraInfo | 10 Hz |
| `/sim/ground_truth/pose` | geometry_msgs/PoseStamped (ENU) | 50 Hz |
| `/sim/ground_truth/twist` | geometry_msgs/TwistStamped (body FLU) | 50 Hz |
| `/sim/ground_truth/gps` | sensor_msgs/NavSatFix | 50 Hz |

Unity also listens on `/simulation/reset` (std_msgs/Bool) and resets the vehicle when it gets
`true`.

- Topic and frame names are on the `ROSSettings` component.
- Rates are on each publisher component. The master on/off switch and JPEG settings are on
  `SimSettings`.
- PX4's own topics (`/fmu/...`) don't come from Unity. They go through the XRCE-DDS agent.

## Handy knobs

- **Wind:** the `Wind` component on `Managers` has a steady wind vector plus gust size and period.
- **Randomizing on reset:** `SimulationResetManager` can randomize mass, rotor thrust and wind
  every time you reset, which is useful for checking that a controller holds up. It's off by
  default.
- **Sensor noise:** the IMU noise and bias settings are on the `ImuModel` component. GPS,
  barometer, magnetometer and airspeed noise are on `Px4HilBridge`.
