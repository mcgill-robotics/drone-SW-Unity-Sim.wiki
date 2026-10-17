# Setup

## Requirements

- Unity 6000.6.0f1 (through Unity Hub)
- PX4 v1.17.0, built for SITL
- Python 3 + pymavlink, for the flight test script
- QGroundControl (optional)
- ROS 2 (optional)

Only tested on macOS. Linux should be fine with the normal PX4 setup but hasn't been tried.
Windows needs WSL2 for PX4, also not tried.

## Project

```bash
git clone https://github.com/mcgill-robotics/drone-SW-Unity-Sim.git
```

Open it in Unity Hub with 6000.6.0f1. First import takes a while.

## PX4 build

Only once. Same version as the flight controller:

```bash
git clone --recursive -b v1.17.0 https://github.com/PX4/PX4-Autopilot.git
cd PX4-Autopilot
```

macOS:

```bash
xcode-select --install   # if needed
brew install cmake ninja
python3 -m venv .venv && .venv/bin/pip install -r Tools/setup/requirements.txt
source .venv/bin/activate
ulimit -S -n 2048
make px4_sitl
```

If it fails with C++17 errors in Gazebo code, Homebrew's protobuf is getting picked up. We don't
need Gazebo, so turn it off:

```bash
make px4_sitl CMAKE_ARGS="-DCMAKE_DISABLE_FIND_PACKAGE_Protobuf=TRUE"
```

Ubuntu:

```bash
bash ./Tools/setup/ubuntu.sh --no-sim-tools
make px4_sitl
```

## Running

Unity first, then PX4.

1. Open `Assets/_Project/Scenes/FlightX500.unity`, press Play. Top left should say
   `PX4 SITL: waiting on TCP 4560`.

   [todo: image of the waiting overlay]

2. In `PX4-Autopilot`:

   ```bash
   PX4_SIM_MODEL=none_iris ./build/px4_sitl_default/bin/px4 -d
   ```

3. Overlay changes to `PX4 SITL: connected lockstep=on`. Wait for `Ready for takeoff!` in the PX4
   output.

   [todo: image of the connected overlay]

| Scene | Vehicle | PX4_SIM_MODEL |
|---|---|---|
| FlightX500.unity | X500 | none_iris |
| Flight.unity | Quadplane | gazebo-classic_standard_vtol |

Notes:

- Don't use `make px4_sitl gazebo-classic_standard_vtol`, it starts Gazebo too
- `gz_*` airframes don't work, they use Gazebo transport instead of MAVLink
- `-d` means no PX4 shell. Remove it if you want `pxh>`

## Flying

- QGC: just open it, connects on UDP 14550
- Flight test script (UDP 14540, works with QGC open):

  ```bash
  pip install pymavlink
  python3 tools/px4_flight_test.py hover   # takeoff to 5 m, hover, land
  python3 tools/px4_flight_test.py vtol    # quadplane: transition, 60 s fixed wing, back, land
  ```

  Ends with `PASS` or says which step failed.

- Quadplane demo mission: `missions/vtol_flyaround.plan` (VTOL takeoff, ~1.2 km lap, landing). In
  QGC: Plan view > File > Open, Upload, then Start Mission in the Fly view.
- Keyboard without PX4: `M`, see [Keys](Development#keys)

## Home location

Default is PX4's SITL home in Zurich (47.397742, 8.545594, 488 m).

PX4 gets its home from the GPS Unity sends, so `PX4_HOME_LAT/LON/ALT` have to be set for Unity,
not PX4:

- Export them and start Unity from the same terminal (launching from the Dock won't see them):

  ```bash
  export PX4_HOME_LAT=45.5048 PX4_HOME_LON=-73.5772 PX4_HOME_ALT=30   # Montreal
  /Applications/Unity/Hub/Editor/6000.6.0f1/Unity.app/Contents/MacOS/Unity -projectPath .   # from the project folder
  ```

- Or set them on `GeoOrigin` on the `Managers` object. Gets reset when the scenes are rebuilt.

drone-2027's `check_lap` uses Montreal waypoints, so it needs the Montreal home.

## ROS 2

Optional, the sim runs fine without it.

- PX4 topics (`/fmu/...`) go through the Micro XRCE-DDS agent. Use v2.4.x, v3 doesn't work with
  PX4 1.17.

  ```bash
  MicroXRCEAgent udp4 -p 8888
  ```

- Sim topics (cameras, IMU, ground truth, `/clock`) go through the ROS TCP endpoint on port 10000.

  ```bash
  ros2 run ros_tcp_endpoint default_server_endpoint --ros-args -p ROS_IP:=0.0.0.0
  ```

On macOS: Unity and PX4 native, ROS 2 in a Linux container with UDP 8888 and TCP 10000 open.

## Troubleshooting

- **PX4 stuck after `selected parameter backup file`**: a startup command hung or an old PX4 is
  still running. Kill everything and restart:

  ```bash
  pkill -9 -f px4_sitl_default/bin/px4; pkill -9 -f px4-; rm -f /tmp/px4_lock-0 /tmp/px4-sock-0
  ```

- **Preflight fails after switching vehicles**: params reset when the airframe changes, missions
  don't. Stop PX4 and delete `build/px4_sitl_default/rootfs/dataman`.
- **Unity can't listen on TCP 4560**: another editor or sim is using the port.
- **PX4 logs `poll timeout`**: Unity isn't stepping, play mode is paused or stopped.
- **Unity logs `lockstep paused`**: PX4 didn't answer for 3 steps, Unity keeps going on its own
  until it does. Usually PX4 got killed without closing the socket.
- **QGC won't connect**: check PX4 is actually running and nothing else is on UDP 14550.
- **drone-2027 checks lose the agent in Docker on macOS**: Docker Desktop's UDP forwarding breaks
  when the agent restarts, and each check starts and stops its own. Run the agent as the
  container's main process and pass `--no-agent` to every check.
