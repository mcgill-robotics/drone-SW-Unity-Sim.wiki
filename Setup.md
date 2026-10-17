# Setup

This gets you from zero to a drone flying in the sim. You only build PX4 once. After that it's
just: press Play in Unity, start PX4, fly.

## What you need

- **Unity 6.6** (exactly `6000.6.0f1`, install it through Unity Hub)
- **PX4 v1.17.0**, built for SITL (steps below)
- **Python 3** with `pymavlink`, for the flight test script
- **QGroundControl** (optional), for watching and flying by hand
- **ROS 2** (optional), only if you want the sim's topics or our ROS stack

Only macOS has been tested so far. Linux should work the normal PX4 way, but nobody has tried it
with this sim yet. Windows can't build PX4 SITL natively, so you'd need WSL2, which also hasn't
been tried.

## 1. Get the project

```bash
git clone https://github.com/mcgill-robotics/drone-SW-Unity-Sim.git
```

Open the folder in Unity Hub with `6000.6.0f1`. The first open takes a while because Unity
imports everything.

## 2. Build PX4 (once)

Use the same PX4 release as our flight controller, v1.17.0:

```bash
git clone --recursive -b v1.17.0 https://github.com/PX4/PX4-Autopilot.git
cd PX4-Autopilot
```

**macOS:**

```bash
xcode-select --install                # if you don't have the command line tools yet
brew install cmake ninja
python3 -m venv .venv && .venv/bin/pip install -r Tools/setup/requirements.txt
source .venv/bin/activate
ulimit -S -n 2048
make px4_sitl
```

If that fails with C++17 errors in Gazebo code, it's Homebrew's protobuf getting picked up. We
don't use Gazebo, so just turn it off:

```bash
make px4_sitl CMAKE_ARGS="-DCMAKE_DISABLE_FIND_PACKAGE_Protobuf=TRUE"
```

**Linux (Ubuntu):**

```bash
bash ./Tools/setup/ubuntu.sh --no-sim-tools   # we don't need Gazebo
make px4_sitl
```

## 3. Run it

Always start Unity first, then PX4.

1. In Unity, open `Assets/_Project/Scenes/FlightX500.unity` and press **Play**. The text in the
   top left says `PX4 SITL: waiting on TCP 4560`.

   [todo: image of the Unity game view with the "waiting on TCP 4560" overlay]

2. From the `PX4-Autopilot` folder, start PX4 with the airframe that matches the scene:

   ```bash
   PX4_SIM_MODEL=none_iris ./build/px4_sitl_default/bin/px4 -d
   ```

3. The overlay switches to `PX4 SITL: connected lockstep=on`. Once PX4 prints
   `Ready for takeoff!` you're good to go.

   [todo: image of the overlay showing connected and lockstep on]

| Scene | Vehicle | `PX4_SIM_MODEL` |
|---|---|---|
| `FlightX500.unity` | X500 quad | `none_iris` |
| `Flight.unity` | Quadplane | `gazebo-classic_standard_vtol` |

A couple of gotchas:

- Don't use `make px4_sitl gazebo-classic_standard_vtol`, because that also launches Gazebo. Run
  the binary directly like above.
- The `gz_*` airframes won't work. They talk to Gazebo over Gazebo's own transport, not MAVLink.
- `-d` means no interactive shell. Drop it if you want the `pxh>` prompt.

## 4. Fly it

**QGroundControl:** just open it. PX4 sends to UDP 14550 and QGC picks it up by itself.

**Flight test script** (uses UDP 14540, so it can run while QGC is open):

```bash
pip install pymavlink
python3 tools/px4_flight_test.py hover    # take off to 5 m, hover, land
python3 tools/px4_flight_test.py vtol     # quadplane only: transition, 60 s on the wing, back, land
```

It prints PX4's state every second and ends with `PASS`, or tells you which step failed.

**Demo mission:** for the quadplane, `missions/vtol_flyaround.plan` is a VTOL takeoff, a lap of
about 1.2 km on the wing, and a landing. In QGC: Plan view > File > Open, Upload, then Start
Mission in the Fly view.

**Keyboard (no PX4):** with the Game view focused, press `M` to fly with the keyboard. More keys
are on [Working on the Sim](Working-on-the-Sim).

## Changing the home location

By default the drone starts at PX4's usual SITL home in Zurich (47.397742, 8.545594, 488 m).

With this sim, PX4 takes its home from the GPS that Unity sends. So `PX4_HOME_LAT`,
`PX4_HOME_LON` and `PX4_HOME_ALT` have to be set **for Unity**, not PX4. Either:

- export them and launch the editor from that same terminal (opening Unity from the Dock won't
  see them):

  ```bash
  export PX4_HOME_LAT=45.5048 PX4_HOME_LON=-73.5772 PX4_HOME_ALT=30   # Montreal
  /Applications/Unity/Hub/Editor/6000.6.0f1/Unity.app/Contents/MacOS/Unity -projectPath .   # from the project folder
  ```

- or set them on the `GeoOrigin` component on the `Managers` object (heads up: rebuilding the
  scenes resets this).

drone-2027's `check_lap` flies Montreal waypoints, so it needs the Montreal home above.

## ROS 2 (optional)

There are two separate connections:

- **PX4's topics** (`/fmu/...`) go through the Micro XRCE-DDS agent. Use agent v2.4.x, because v3
  doesn't work with PX4 v1.17.

  ```bash
  MicroXRCEAgent udp4 -p 8888
  ```

- **The sim's topics** (cameras, IMU, ground truth, `/clock`) come from Unity through the ROS TCP
  endpoint on port 10000:

  ```bash
  ros2 run ros_tcp_endpoint default_server_endpoint --ros-args -p ROS_IP:=0.0.0.0
  ```

The sim doesn't need ROS at all. If there's no endpoint, Unity logs one connection error and
keeps going.

On macOS, run Unity and PX4 normally and put ROS 2 in a Linux container, with UDP 8888 and TCP
10000 reachable from the host.

## Troubleshooting

- **PX4 stops after `selected parameter backup file` and never connects.** A PX4 startup command
  got stuck, or an old PX4 is still running. Kill everything and start again:

  ```bash
  pkill -9 -f px4_sitl_default/bin/px4; pkill -9 -f px4-; rm -f /tmp/px4_lock-0 /tmp/px4-sock-0
  ```

- **Weird preflight failures after switching vehicles.** PX4 resets its params when the airframe
  changes, but it keeps missions from the last run in `build/px4_sitl_default/rootfs/dataman`. An
  old quadplane mission can fail the X500's checks. Stop PX4 and delete that file.
- **Unity says it can't listen on TCP 4560.** Another Unity editor or simulator has the port.
- **PX4 logs `poll timeout`.** Unity isn't stepping. Play mode is paused or stopped.
- **Unity says `lockstep paused`.** PX4 stopped sending motor commands for 3 steps, so Unity
  carries on without it until PX4 answers again. Usually PX4 got killed without closing the
  connection.
- **QGC stays disconnected.** Check PX4 is actually running (see the first point) and that
  nothing else is using UDP 14550.
- **drone-2027's checks lose the agent in Docker on macOS.** Docker Desktop's UDP forwarding
  breaks when the agent inside the container restarts, and every check starts and stops its own
  agent. Run the agent as the container's main process instead, and pass `--no-agent` to every
  check.
