# ArduPilot Ignition Gazebo

This fork of [`ardupilot_gazebo`](https://github.com/khancyr/ardupilot_gazebo) incorporates
[@gerkey's port to ignition](https://github.com/gerkey/ardupilot_gazebo)
and has been updated to support [Ignition Edifice](https://ignitionrobotics.org/docs/edifice).

There are two branches with Ignition support: the first uses the
[ArduPilot SITL-JSON](https://ardupilot.org/dev/docs/sitl-with-JSON.html)
backend; the second uses the
[ArduPilot SITL-Gazebo](https://ardupilot.org/dev/docs/using-gazebo-simulator-with-sitl.html#using-gazebo-simulator-with-sitl)
backend with a binary protocol. The intention is to deprecate the binary backend. 
Further development for Ignition (sensors, etc.) will use SIT-JSON.
The set up for both is similar and described in more detail below.

## Prerequisites

Ignition Edifice is supported on Ubuntu Bionic and Ubuntu Focal. If you are running Ubuntu as a virtual machine you will need Ubuntu 20.04 (Focal) in order to have the OpenGL support required for the `ogre2` render engine.

Follow the instructions for a [binary install of ignition edifice](https://ignitionrobotics.org/docs/edifice/install#binary-installation-instructions) and verify that ignition gazebo is running correctly.

Set up an [ArduPilot development environment](https://ardupilot.org/dev/index.html). In the following it is assumed that you are able to
run ArduPilot SITL using the [MAVProxy GCS](https://ardupilot.org/mavproxy/index.html).

## Using the ArduPilot SITL-JSON backend

The branch `ignition-edifice` uses the
[ArduPilot SITL-JSON](https://ardupilot.org/dev/docs/sitl-with-JSON.html)
backend and is compatible with Ignition Edifice.

### Setup

Install [`RapidJSON`](https://miloyip.github.io/rapidjson/):

```bash
sudo apt-get update && sudo apt-get install rapidjson-dev -y
```

Clone the repo and build with:

```bash
git clone https://github.com/srmainwaring/ardupilot_gazebo.git -b ignition-edifice
cd ardupilot_gazebo
mkdir build && cd build
cmake .. -DCMAKE_BUILD_TYPE=RelWithDebInfo
make -j4
```

### Running

#### Configure the environment

We assume your platform is Ubuntu and the plugin code has been cloned into `$HOME/Code/ardupilot/sim/ardupilot_gazebo`. Set the ignition environment variables in your `.bashrc` or the terminal used run gazebo:

```bash
export IGN_CONFIG_PATH=/usr/share/ignition

export IGN_RENDERING_RESOURCE_PATH=/usr/share/ignition/ignition-rendering5

export IGN_GAZEBO_RESOURCE_PATH=\
$HOME/Code/ardupilot/sim/ardupilot_gazebo/models:\
$HOME/Code/ardupilot/sim/ardupilot_gazebo/worlds

export IGN_GAZEBO_SYSTEM_PLUGIN_PATH=\
/usr/lib/x86_64-linux-gnu/ign-gazebo-5/plugins:\
$HOME/Code/ardupilot/sim/ardupilot_gazebo/build
```

#### Run Gazebo

```bash
$ ign gazebo -v 4 -r iris_arducopter_runway.world
```

#### Run ArduPilot SITL

```bash
$ sim_vehicle.py -v ArduCopter -f gazebo-iris --model JSON --map --console
```

#### Arm and takeoff

```bash
STABILIZE> mode guided
GUIDED> arm throttle
GUIDED> takeoff 5
```

This image shows the simulation running on an Ubuntu virtual machine hosted on macOS.
The text overlay is presenting additional OpenGL information used to analyse the hardware acceleration on the VM.

![Quadcopter Takeoff](images/ign-gazebo_ardupilot_takeoff.gif)

## Using the ArduPilot SITL-Gazebo backend (legacy API)

The branch `feature/ignition-edifice-sitl-gazebo` uses the
[ArduPilot SITL-Gazebo](https://ardupilot.org/dev/docs/using-gazebo-simulator-with-sitl.html#using-gazebo-simulator-with-sitl)
backend.

The procedure to set up and and run the simulation is the same as for the SITL-JSON
backend except for the differences below.  

### Setup

Clone the repo and build with:

```bash
git clone https://github.com/srmainwaring/ardupilot_gazebo.git -b feature/ignition-edifice-sitl-gazebo
cd ardupilot_gazebo
mkdir build && cd build
cmake .. -DCMAKE_BUILD_TYPE=RelWithDebInfo
make -j4
```

### Running

#### Run ArduPilot SITL

```bash
$ sim_vehicle.py -v ArduCopter -f gazebo-iris --map --console
```

## Other Platforms

There is experimental support for running the simulation on [[other platforms|OtherPlatforms]].

