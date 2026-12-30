[![Latest release](https://img.shields.io/github/v/release/ThorstenBrach/SRCI_SERVER_ROBODK?include_prereleases&label=release)](https://github.com/ThorstenBrach/SRCI_SERVER_ROBODK/releases)
![SRCI V1.5.9](https://img.shields.io/badge/SRCI_specification-V1.5.9-informational)
![Platform](https://img.shields.io/badge/platform-Windows_x64-lightgrey)
[![Documentation: Wiki](https://img.shields.io/badge/documentation-wiki-2ea44f?logo=github)](https://github.com/ThorstenBrach/SRCI/wiki)

# SRCI Server for RoboDK

<img src="https://raw.githubusercontent.com/wiki/ThorstenBrach/SRCI/images/SRCI_Logo.png" align="left" width="170" alt="SRCI">

**RoboDK add-in: turns every simulated robot into an SRCI robot that your PLC, Python, C++ or ROS 2 program can control.**

SRCI is the Standard Robot Command Interface. Your program controls the simulated robot as it would control a real robot
controller, no robot hardware is needed.

<br clear="all">

This repository contains the documentation and the **releases** (ready-built add-in for Windows). The source code is not
public.

> This project is based on the SRCI technology of PROFIBUS and PROFINET International (PI), but it is not an official
> publication of PI. It is a privately initiated project, created and maintained by Thorsten Brach. The use of PI technology only
> serves the interoperability of the SRCI interface; there is no connection or partnership between this project and PI. More about
> SRCI: [PROFIBUS & PROFINET International – Robotics / SRCI](https://www.profibus.com/technologies/robotics-srci)
>
> It is not affiliated with, endorsed or certified by RoboDK Inc. RoboDK is a registered trademark of RoboDK Inc.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/images/schematic_dark.svg">
  <img src="docs/images/schematic.svg" width="880" alt="Clients send SRCI telegrams over TCP/IP to RoboDK, the add-in runs one server per robot">
</picture>

## What it can do

- the complete SRCI profile **Core**
- Joint, linear and circular moves, blending, relative and offset moves, external TCP
- Approach, depart and pick and place moves with auxiliary positions
- Forward and inverse kinematics, conversion between frames, mirroring and shifting of positions
- Jog in axis, frame and tool coordinates, speed override, Interrupt / Continue / Stop
- Tools and frames as station items: a change in RoboDK is reported to the client
- Digital and analog I/O and registers as station parameters, subprograms of the station
- Joint limits, path check and collisions become SRCI alarm messages
- Several robots per station, each with its own server and port
- Diagnosis per robot: connection, status word, log, "Save diagnosis"

It is a simulation of the interface, not of a specific robot controller: a real controller can differ in timing, dynamics
and supported commands. All functions: [user guide](docs/USER_GUIDE.md#12-supported-functions).

## Requirements

- Windows 10 or 11, 64 bit
- RoboDK for Windows, 64 bit (tested with 6.1.1)
- the current [Microsoft Visual C++ Redistributable](https://learn.microsoft.com/cpp/windows/latest-supported-vc-redist) (x64)

The Qt libraries come with RoboDK, nothing else has to be installed.

## Installation

1. Download `SrciRoboDkPlugin-<version>.zip` from [Releases](https://github.com/ThorstenBrach/SRCI_SERVER_ROBODK/releases) and unpack it
   to a folder where it can stay.
2. The DLL is not signed. Compare its SHA-256 value with the one in the release notes:

   ```powershell
   Get-FileHash .\SrciRoboDkPlugin.dll
   ```

3. Windows can block files from the internet: right-click the DLL, **Properties**, **Unblock**.
4. RoboDK: **Tools > Add-ins** (Shift+I) **> Load Add-in** and select the DLL. The menu **SRCI** appears.

RoboDK keeps the DLL in use. For an update close RoboDK, replace the file and start RoboDK again. The tab
"Add-in" of the status window shows the version that is loaded.

## Start the server

1. Open a station with at least one robot.
2. **SRCI > Settings**: select the robots and their ports (default 5000, 5001, ...).
3. **SRCI > Start SRCI server**
4. **SRCI > Show status** shows the connection, the robot and the log.

Every setting, display and button is explained with pictures in the **[user guide](docs/USER_GUIDE.md)**.

Address `127.0.0.1` allows clients on this PC only. `0.0.0.0` also allows a PLC on the network. SRCI has no login and no
encryption: use `0.0.0.0` only in a network that you trust.

## Connect a client

TCP to the PC with RoboDK, port of the robot, telegram length 256 bytes in both directions.

| Client | Project |
|---|---|
| PLC, IEC 61131-3 (TwinCAT 3, CODESYS 3.5) | [SRCI_CLIENT_PLC](https://github.com/ThorstenBrach/SRCI_CLIENT_PLC) |
| Python | [SRCI_CLIENT_PY](https://github.com/ThorstenBrach/SRCI_CLIENT_PY) |
| C++ | [SRCI_CLIENT_CPP](https://github.com/ThorstenBrach/SRCI_CLIENT_CPP) |
| ROS 2 driver | not published yet, will follow |

## Experimental: streaming

> **Streaming is a concept proposal. It is not part of the SRCI specification (V1.5.9), and no robot manufacturer offers
> it.** Command, telegrams and error codes can change or disappear at any time. Do not use it in production.

A separate version of the add-in with the command *MoveStreaming* is in preparation: the client sends joint set points in every
telegram and the simulated robot follows them. It is meant for trying out trajectories from ROS 2 and MoveIt over SRCI. It is not
published yet and will follow as a pre-release, together with the clients that know MoveStreaming.

## Safety

**This is a simulation.** It has no safety functions, and a program that runs well here is not proven for a real robot. Before you
connect the same client to a real robot: check limits, tools and frames, reduce the speed, keep the workspace clear and have the
emergency stop within reach. Only the safety functions of the real controller and of the plant protect people.

## Known limits

- The robot base is frame 0.
- Commands beyond the [supported functions](docs/USER_GUIDE.md#12-supported-functions), for example splines, CalculateFrame and
  CalculateTool, are refused with `16#8F11`.
- Dynamics are kinematic only (speed, acceleration, jerk), there is no dynamics model.
- After a lost connection a move runs on until the LifeSign timeout of the client and then ends abruptly.
- With collision checking on in RoboDK, other robots of the station pause for a moment when a linear move starts.
- Collisions are only checked while collision checking is on in RoboDK.
- Near a wrist singularity the path check can decide differently from RoboDK, see
  [Limits of the path check](docs/USER_GUIDE.md#limits-of-the-path-check).
- A refused motion reports `CommandInterrupted`, not `Error`, see [A motion is refused](docs/USER_GUIDE.md#a-motion-is-refused).

## Problems

| Symptom | Remedy |
|---|---|
| The add-in does not load | Unblock the DLL, install the Visual C++ Redistributable, use the 64-bit version of RoboDK |
| The client does not connect | Is the server started, the port free, the address `0.0.0.0` for a client on another PC, the Windows firewall open? |
| `16#80A5` (LifeSign timeout) | The client sent no telegram for too long: reset the RobotTask and initialize again |

Please report other problems with **SRCI > Report an issue** and wishes with **SRCI > Request a feature**. Both open a
[form on GitHub](https://github.com/ThorstenBrach/SRCI_SERVER_ROBODK/issues/new/choose) in your browser and fill in only the
versions of add-in, RoboDK and Windows. Issues are public. **SRCI > Show status > Log > Save diagnosis** writes a text file that helps to
find the cause. It contains robot names, client address and log: read it before you attach it.

## License

Free to use, also commercially. Please do not pass the DLL on, link to the [releases](https://github.com/ThorstenBrach/SRCI_SERVER_ROBODK/releases)
instead. Only RoboDK may also distribute it, through its Add-in Marketplace. The terms are in [LICENSE.md](LICENSE.md), third-party components in [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md). Use at your
own risk.
