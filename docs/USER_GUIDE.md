# User guide: SRCI Server for RoboDK

RoboDK add-in: turns every simulated robot into an SRCI robot that your PLC, Python, C++ or ROS 2 program can control.
This guide explains every menu, setting, display and button.

> **Streaming version only, experimental:** parts with this mark exist only in a separate version with "streaming" in its name. It is
> not published yet and will follow as a pre-release. Streaming is a concept proposal and not part of the SRCI standard.

The pictures show example values. They were made with a simulated robot and an example client.

## Contents

1. [Load the add-in](#1-load-the-add-in)
2. [The menu SRCI](#2-the-menu-srci)
3. [Settings](#3-settings)
4. [Start the server and connect a client](#4-start-the-server-and-connect-a-client)
5. [Status window](#5-status-window)
6. [Tab Overview](#6-tab-overview)
7. [Tab RA status](#7-tab-ra-status)
8. [Tab Log and "Save diagnosis"](#8-tab-log-and-save-diagnosis)
9. [Tab Streaming](#9-tab-streaming) (streaming version only, experimental)
10. [Items in the station](#10-items-in-the-station)
11. [Typical problems](#11-typical-problems)
12. [Supported functions](#12-supported-functions)

## 1. Load the add-in

1. Copy `SrciRoboDkPlugin.dll` to a folder where it can stay.
2. RoboDK: open **Tools > Add-ins** (Shift+I).

   ![Menu Tools, Add-ins](images/addins_menu.png)

3. Click **Load Add-in** and select the DLL. It appears in the list as **SRCI Server for RoboDK**, the green dot shows that it is loaded.

   ![Window Add-ins](images/addins_window.png)

4. The menu **SRCI** appears in the menu bar.

RoboDK remembers the path of the DLL and loads it again at the next start.

**Update:** stop the servers, close RoboDK, replace the DLL at the same place, start RoboDK. If the menu **SRCI** is missing then, load
the DLL again. The [tab Add-in](#tab-add-in) shows the version that is loaded. RoboDK keeps the old DLL in memory until it is
closed.

## 2. The menu SRCI

![Menu SRCI](images/menu.png)

| Entry | Function |
|---|---|
| Start SRCI server | Starts one server for every robot with "Server on" in the settings. It also sets the simulation speed of RoboDK to real time. |
| Stop SRCI server | Same entry while a server runs ("servers" with several robots). Stops all servers. |
| Settings ... | Opens the [settings](#3-settings). |
| Show status | Shows the [status window](#5-status-window). |
| Report an issue ... | Opens the form for a problem on GitHub in your browser. Only the versions of add-in, RoboDK and Windows are filled in. Nothing is sent before you submit the form yourself, and you need a GitHub account. |
| Request a feature ... | The same with the form for a wish. |
| About ... | Version, licenses and links: SRCI project with all clients, the standard, this guide, releases and the two forms. A right-click copies the address of a link. **Copy version info** copies the versions for a message. |

![About](images/about.png)

This project is based on the SRCI technology of PROFIBUS and PROFINET International (PI), but it is not an official
publication of PI. It is a privately initiated project, created and maintained by Thorsten Brach. The use of PI technology only
serves the interoperability of the SRCI interface; there is no connection or partnership between this project and PI. More about
SRCI: [PROFIBUS & PROFINET International – Robotics / SRCI](https://www.profibus.com/technologies/robotics-srci)

It is not affiliated with, endorsed or certified by RoboDK Inc. RoboDK is a registered trademark of RoboDK Inc.

A script can start and stop the servers as well:

```python
from robodk.robolink import Robolink
RDK = Robolink()
print(RDK.PluginCommand("SRCI Server for RoboDK", "Start"))  # or "Stop"; the answer is "running" or "stopped"
```

## 3. Settings

**SRCI > Settings ...**

![Settings of a robot, streaming version](images/settings_streaming.png)

*The pictures show the streaming version. The normal version does not have the group "Streaming".*

The list on the left selects a page, the page is on the right. Its head always shows what you are changing:

| Entry | Head | Page |
|---|---|---|
| General | grey | Network, debug messages and version. For the add-in and all robots, saved for the Windows user on this PC. |
| Default values | amber | Values for all robots without own values, saved for the Windows user on this PC. |
| a robot | blue, with name and port | Server on / off, port and the values of this robot |

Every robot of the station is in the list with its port. A green dot means that it gets a server, a grey ring that it does not.
"own values" marks robots that do not use the default everywhere. An asterisk (*) marks changes that wait for **OK**.

The window opens with the robot that is selected in RoboDK, otherwise with the first robot. You can change several robots one after
the other: all input is kept until **OK** or **Cancel**, both apply to all pages.

**OK** takes over the settings, **Cancel** changes nothing. If servers are running, what happens to a change of the robots, the
address, a port or the values of a robot depends on the clients:

- No client is connected: the servers restart at once.
- A client is connected: nothing is interrupted. The changes apply after **Stop** and **Start SRCI server**, the status window
  shows a note until then.

RoboDK does not have to be restarted. The mouse wheel only scrolls the window. It never changes a value.

### General

| Setting | Default | Range | Meaning |
|---|---|---|---|
| Address | `127.0.0.1` | IPv4 address of this PC | `127.0.0.1`: only clients on this PC. `0.0.0.0`: all network adapters, for example for a PLC. |
| First port (new robots) | 5000 | 1 to 65535 | Robots without a port of their own get the next free port from here. |
| Show SDK debug messages | off | on / off | Also records detailed messages in the log (every command and change of state). Useful for finding an error, the log grows quickly. |
| Version, File | | | Version, commit and build time of the add-in, and the path of the DLL that is loaded. A long path is shortened, the tooltip shows all of it. |

SRCI has no login and no encryption. Use `0.0.0.0` only in a network that you trust.

### Page of a robot

| Setting | Default | Range | Meaning |
|---|---|---|---|
| Server on | on | on / off | This robot gets a server. |
| Port | next free port | 1 to 65535 | TCP port of this robot. Two robots with a server must not use the same port. |

Both are saved on this PC. The other values of the page start with the default values. If you change one, it becomes an **own value**
of this robot: it is shown in bold, with the default beside it. The other values keep following the default.

- The arrow beside a value resets only this value.
- **Reset all to default** removes all own values of the robot.

Own values belong to the station: **save the station in RoboDK** to keep them. They stay with the robot when you rename it, and other
people who open the station get them too.

### Default values

![Default values](images/settings_default.png)

They apply to every robot without own values. The arrow and **Reset all to factory values** restore the values of the table below.

Default values are stored on the PC, own values in the station. On another PC the default values can be different, and a robot without
own values then behaves differently. Give the robot own values if the station must behave the same everywhere. A value that is equal
to the default cannot be an own value.

### Values

| Setting | Default | Range | Meaning |
|---|---|---|---|
| Telegram client → RC | 256 bytes | 16 to 512 | Length of the telegram from the client, see [chapter 4](#telegram-length). |
| Telegram RC → client | 256 bytes | 16 to 512 | Length of the answer, see [chapter 4](#telegram-length). |
| Cycle time | 10 ms | 1 to 1000 | Cycle of the simulated controller. The client should send its telegrams in this cycle. In the streaming version it is also reported to the client. |
| Joint speed | 180 °/s | 1 to 10000 | Joint moves (PTP), the same value for all joints |
| Joint acceleration | 720 °/s² | 1 to 100000 | Joint moves, also for braking |
| Path speed | 1000 mm/s | 1 to 100000 | Linear and circular moves |
| Path acceleration | 5000 mm/s² | 1 to 1000000 | Linear and circular moves, also for braking |
| Joint jerk | 3600 °/s³ | 0 to 10000000 | 0: no jerk limit |
| Path jerk | 50000 mm/s³ | 0 to 100000000 | 0: no jerk limit |
| Rated payload | 0 kg | 0 to 10000 | 0: the load is ignored |

A motion command with a rate of 100 % uses the full value, 50 % half of it. The speed override applies on top.

The path values are the *reference dynamics* of the robot. The client reads them with ReadRobotReferenceDynamics and can change
them with WriteRobotReferenceDynamics. Such a change is valid until the next connection, then the values of the settings apply again.

With a rated payload, the load of the active tool makes the robot slower to accelerate: acceleration and jerk are multiplied
by `1 / (1 + load / rated payload)`. At the rated payload this is half.

The add-in does not take these values from the robot in RoboDK. Set them to match your robot if the time of a motion matters.

### Stop on stream error

**Streaming version only, experimental.** What the robot does when a stream breaks off while the robot moves, for example
because set points are missing or the connection is lost.

| Setting | Default | Range | Meaning |
|---|---|---|---|
| Stop on stream error | Quick stop | Quick stop / Soft stop | Quick stop: the robot stands at once. Soft stop: all joints brake together with limited jerk. |
| Soft stop: deceleration | 100 °/s² | 10 to 5000 | Only with "Soft stop". |
| Soft stop: jerk | 1000 °/s³ | 200 to 100000 | Only with "Soft stop". |

The soft stop needs a braking distance. If it does not fit into the joint limits, or would take more than 3 s, the robot stops
at once. The setting can be different for every robot and only applies to streaming, not to other motions.

## 4. Start the server and connect a client

1. **SRCI > Start SRCI server**
2. **SRCI > Show status**: the tab of the robot shows "Waiting for client".
3. Start the client. It needs four values:

   | Value | Default |
   |---|---|
   | IP address | `127.0.0.1` on the same PC |
   | TCP port | 5000 for the first robot, 5001 for the second, ... |
   | Telegram length client → RC | 256 bytes |
   | Telegram length RC → client | 256 bytes |

4. The tab shows "Client connected". After the initialization the telegram state is `INITIALIZED (255)`.

### TCP connection

| Topic | Behaviour |
|---|---|
| Roles | The add-in is the TCP **server**, your program is the TCP **client** and opens the connection. |
| Content | Only the SRCI telegram, byte by byte as it would be on PROFINET. No header, no length field, no separator. |
| Order | The client sends first: exactly one telegram. The server answers with exactly one telegram. Then the client sends the next one. The server never sends on its own. |
| Cycle | The client sets the pace. Send one telegram per "Cycle time" of the settings (10 ms), also when there is nothing to do. |
| Robots | Every robot has its own server and port. |
| Clients | One client per robot at a time. A second client on the same port can connect, but gets no answer until the first one has disconnected. |
| New connection | Restarts the simulated controller of this robot: robot off, override 5 %. |
| No telegram | The controller runs on until the LifeSign timeout of the client, then the robot stops and is switched off. The client libraries for Python and C++ initialize again when the telegrams continue. EnableRobot has to be sent again. |

**Client on another PC or a PLC:** set the address in the settings to `0.0.0.0`, use the IP address of the RoboDK PC in the
client, and allow incoming TCP connections for RoboDK or for the port in the Windows firewall.

### Telegram length

The two lengths must be **the same on both sides**. The server cannot see a wrong length, because the telegram has no length
field in front: it waits until all bytes have arrived.

| Client | What happens |
|---|---|
| sends fewer bytes than set in the add-in | the server waits for the rest and does not answer, the client reports a timeout |
| sends more bytes than set in the add-in | the server reads the rest as the start of the next telegram |
| expects another length for the answer | the client waits for bytes that never come, or reads a wrong telegram |

In all these cases the client is connected but not initialized.

| Length | Use |
|---|---|
| 256 / 256 | recommended, enough for all options of this guide |
| 128 / 128 | works, also with two sequences or with the cyclic joint and Cartesian position |
| 64 / 64 | smallest length of the client libraries. Motions work, but cyclic positions do not fit. |
| 512 / 512 | largest length of the add-in, no advantage in normal use |

Lengths of 64, 128, 256 and 512 bytes were tested. The client libraries refuse less than 64 bytes.

### Settings of the client (ParCfg of the RobotTask)

The SRCI clients for PLC, Python and C++ use the same names. Set the values **before** the RobotTask is enabled: it reads them once
when it starts.

| Setting | Default | For this add-in | Meaning, wrong value |
|---|---|---|---|
| `Com.TelegramLengthPlcToRob` | 256 | **must match** "Telegram client → RC" | see [telegram length](#telegram-length). Python and C++ take it from the transport. |
| `Com.TelegramLengthRobToPlc` | 256 | **must match** "Telegram RC → client" | the same for the answer |
| `Com.LifeSignTimeOut` | 50 ms | **500 ms recommended** | Time without a new telegram until the connection counts as lost. 50 ms can work, but Windows is not a real-time system: single delays then end the connection ("LifeSign timeout", `16#80A5`). |
| `Plc.CycleTime` | 10 ms | the cycle in which you call the RobotTask | tells the controller how often the client sends |
| `Com.TwoSequences` | off | optional | Second telegram sequence. Must be switched on in three places: also `Plc.OptionalCyclic.UseTwoSequences` and `Rob.OptionalCyclic.UseTwoSequences`. Otherwise `16#80AB`. |
| `Rob.OptionalCyclic.UseJointPosition`, `.UseCartesianPosition` | off | optional | Actual position in every telegram. It must fit into the telegram, use at least 128 bytes. |
| `Plc.Parameter.SynchronizationModes` | no synchronization | optional | Compares tools, frames, loads, ... of client and controller at the start and while running. |
| `Rob.Parameter.MessageLevel` | warning | optional | From which severity on the controller sends its messages to the client. |
| all others | | leave the default | |

Not needed for this add-in:

- **Forcing the core functions**: the add-in reports the functions it supports.
- **`AxesGroupID`**: stays 0, also with several robots, because every robot has its own server.
- **`SystemTime`** (input of the RobotTask on a PLC): only used for time stamps.
- A license for the SRCI communication. The PLC may need one for its own TCP function, see below.

> **Streaming version only, experimental:** the stream needs additional blocks in the cyclic data. They have to be switched on
> before the start:
>
> | Client | Setting |
> |---|---|
> | Python | `client.program.enable_streaming()` before `wait_initialized()` |
> | C++ | `client.program().enable_streaming();` before `wait_initialized()` |
> | ROS 2 | start with `streaming:=true` |
> | PLC | `Plc.OptionalCyclic.UseJointPosition`, `Plc.OptionalCyclic.UseStreamingHeader` and `Rob.OptionalCyclic.UseStreamingState` |
>
> Without them the command MoveStreaming ends with `16#8F51`. Use 256 bytes in both directions, and a cycle time that is not longer
> than the sample period of the set points.

### From the connection to the first motion

| Step | Command | Note |
|---|---|---|
| 1 | connect, RobotTask on | wait until the RobotTask is `Initialized` |
| 2 | GroupReset | clears old errors |
| 3 | EnableRobot | stays active as long as the robot is to be switched on |
| 4 | ChangeSpeedOverride | **The controller starts with 5 %.** Without this step the robot moves very slowly. |
| 5 | MoveAxesAbsolute, MoveLinearAbsolute, ... | |

### Example: Python

`pip install srci-client`. The first joint moves by 10 degrees and back.

```python
from srci.api import SrciClient
from srci.fb import (MC_ChangeSpeedOverrideFB, MC_EnableRobotFB, MC_GroupResetFB, MC_MoveAxesAbsoluteFB,
                     MC_ReadActualPositionFB)
from srci.transport import TcpTransport

transport = TcpTransport("127.0.0.1", 5000, 256, 256, response_timeout=1.0)  # address, port, telegram lengths
with SrciClient(transport, cycle_time=0.01) as client:
    client.program.ParCfg.Com.LifeSignTimeOut = 500  # ms
    client.wait_initialized(timeout=10.0)

    client.execute(MC_GroupResetFB())
    client.enable(MC_EnableRobotFB())
    override = MC_ChangeSpeedOverrideFB()
    override.ParCmd.Override = 100.0
    client.execute(override)

    actual = client.execute(MC_ReadActualPositionFB()).OutCmd.ActualJointPosition
    move = MC_MoveAxesAbsoluteFB()
    move.ParCmd.JointPosition = actual
    move.ParCmd.VelocityRate = 50.0
    for step in (10.0, -10.0):
        move.ParCmd.JointPosition.J1 += step
        client.execute(move, timeout=30.0)
    print("done")
```

### Example: C++

The same motion with the [C++ client](https://github.com/ThorstenBrach/SRCI_CLIENT_CPP).

```cpp
#include <cstdio>

#include "srci/api.hpp"
#include "srci/fb.hpp"

using namespace srci;

int main() {
    try {
        TcpTransport transport("127.0.0.1", 5000, 256, 256);  // address, port, telegram lengths
        SrciClient client(transport);
        client.program().ParCfg.Com.LifeSignTimeOut = 500;  // ms
        client.wait_initialized(10.0);

        client.execute<MC_GroupResetFB>();
        auto& enable = client.create<MC_EnableRobotFB>();
        client.enable(enable);
        MC_ChangeSpeedOverrideFB speed;
        speed.ParCmd.Override = 100;
        client.execute(speed);

        MC_ReadActualPositionFB read;
        client.execute(read);
        MC_MoveAxesAbsoluteFB move;
        move.ParCmd.JointPosition = read.OutCmd.ActualJointPosition;
        move.ParCmd.VelocityRate = 50.0F;
        for (const float step : {10.0F, -10.0F}) {
            move.ParCmd.JointPosition.J1 += step;
            client.execute(move, 30.0);
        }
        client.disable(enable);
        std::printf("done\n");
        return 0;
    } catch (const std::exception& e) {
        std::printf("ERROR: %s\n", e.what());
        return 1;
    }
}
```

### Example: ROS 2

The ROS 2 driver is not published yet, it will follow. It uses 256 bytes and a LifeSign timeout of 500 ms by default.

### Example: PLC

The [library for TwinCAT and CODESYS](https://github.com/ThorstenBrach/SRCI_CLIENT_PLC) exchanges its telegrams over two byte arrays,
`RobotOutData` (PLC → RC) and `RobotInData` (RC → PLC). With a real robot they are linked to PROFINET. For this add-in your PLC
program has to carry them over TCP. **The library contains no function block for this**, you need a TCP client of your PLC system, for
example TF6310 (library Tc2_TcpIp, needs a license) in TwinCAT, or the network library of CODESYS.

One cycle of the TCP client:

1. Send all 256 bytes of `RobotOutData`.
2. Collect received bytes until all 256 bytes of the answer are there. TCP can deliver them in several parts.
3. Copy them to `RobotInData`, call the function blocks and the RobotTask, begin again.

After an error or a timeout close the connection and open it again, otherwise an old answer can shift all following ones.

Configuration of the RobotTask, before `Enable` is set (extract, not a complete program):

```iecst
RobotTask.ParCfg.Com.TelegramLengthPlcToRob := 256;
RobotTask.ParCfg.Com.TelegramLengthRobToPlc := 256;
RobotTask.ParCfg.Com.LifeSignTimeOut        := T#500MS;
RobotTask.ParCfg.Plc.CycleTime              := T#10MS; // cycle in which the RobotTask is called
```

The add-in needs the address `0.0.0.0`, unless the PLC runs on the same PC.

### Changes in the station while the servers run

| Event | What happens |
|---|---|
| A robot is added to the station | The servers keep running. The new robot gets its server at the next start. |
| A robot is deleted | Only its server stops. |
| The station is closed, or another station becomes active | All servers stop. |

## 5. Status window

**SRCI > Show status** opens the window "SRCI Status". You can dock it in RoboDK or move it to another screen. It has the tab
"Add-in" and one tab per robot, named `<robot> : <port>`. The display is updated four times per second.

### New errors

You do not have to keep the window open to notice an error:

- **Message in the status bar of RoboDK**, for 30 seconds or until the error is acknowledged: `SRCI <robot>: <cause> - see SRCI > Show status`. It appears once
  when a new error begins. The same cause again within 10 seconds is not repeated.
- **Red dot with a number at the tab of the robot.** The dot means: this robot has an error that is not acknowledged. The number
  is the number of errors in its [error box](#error-box). The dot disappears when the client has acknowledged the errors
  (GroupReset), when it disconnects or when the server stops.

No window opens on its own. Warnings and information only appear in the [log](#8-tab-log-and-save-diagnosis).

### Tab Add-in

![Tab Add-in](images/status_addin.png)

| Element | Meaning |
|---|---|
| First line | "Server stopped" or the number of running servers. Also a note if changed settings wait for the next start. |
| Version and path | The DLL that is loaded. Please give this version when you report a problem. |
| Log | Messages of the add-in itself: start, stop, ports. The controls are the same as in the [tab Log](#8-tab-log-and-save-diagnosis). |

### Head of a robot tab

![Tab Overview while the robot moves](images/overview.png)

The head is always visible, whichever tab below it is open.

| Display | Values |
|---|---|
| Client | grey "Server stopped", grey "Waiting for client", green "Client connected" |
| Power | grey "Power off", green "Power on"; red with "error pending" while the client has not acknowledged an error |
| RA state | state of the motion sequence: Idle, Executing or Interrupted ("-" without a client) |
| Override | speed override that is active in the controller. At 0 % the robot does not move. Yellow below 10 % while a motion runs or waits (not while a stream runs, the override does not act on it). |
| Connected → Initialized → Enabled → Moving | How far the client has come. Green steps are done. |
| Text beside it | The next step: what the client has to do now, for example "Switch the robot on: EnableRobot". Yellow if something is wrong or slow, for example a telegram with the wrong length or a low override. |
| Streaming off / Streaming active / Stream error stop | **Streaming version only, experimental.** Blue: a stream is running. Red: the last stream ended with an error that is still pending. |
| **Open log** | Opens the log file of this robot in the text editor of Windows. |

"RA" means robot arm, "RC" means robot controller.

## 6. Tab Overview

| Group | Row | Meaning |
|---|---|---|
| Connection | Port | TCP port of this robot |
| | Telegram to / from server | telegram lengths the server expects and sends. "only 128 received" means that the client sends shorter telegrams: set the same lengths on both sides. |
| | Client | address and port of the client |
| | Telegram state | state of the SRCI connection. `INITIALIZED (255)` is normal operation, a text with "ERROR" names the reason of a failed connection. |
| | LifeSign | counter from the last answer, changes all the time while the connection works |
| | Client cycle | time between two telegrams of the client: mean and largest value of the last 100 |
| | Processing | longest time the server needed for one telegram in the last 100 |
| | Telegrams / connections | number since the start of the server |
| | Last connection ended | time and reason: closed by the client, connection lost or answer could not be sent. If telegrams were missing before, for how long. |
| Command | Active command | "none", or "motion" with the ID of the command ("MoveStreaming" in the streaming version) |
| | Motions in the planner | motions that are running or waiting |
| | Last error | last error message of the controller, cleared with a new connection |
| | Server | only visible if the server itself has a problem, for example with its port |
| Robot | Name | name of the robot in the station |
| | Operation mode | T1, T2, AUTO, ... as reported to the client |
| | Fastest joint | speed of the fastest joint, smoothed |
| | Collision | "detected" if the controller reports a collision. RoboDK only checks collisions if its collision check is on. |
| TCP: tool n in frame m | X, Y, Z, RX, RY, RZ | position of the active tool in the active frame, the same values as ReadActualPosition returns for this tool and frame. Active are the tool and frame of the last motion or jog; before the first one tool 0 and frame 0, marked with "(default)". Streaming version: ", streaming" is added while a stream runs. A stream has joint positions only and selects no tool or frame. |
| Joints | J1 to J6 | joint positions. For linear axes the unit is mm. |
| Active tool and frame | Tool n | values of the tool as the client has written them, and the mass of its load. Tool 0 is the flange. |
| | Frame m | values of the frame and the frame they refer to. Frame 0 is the robot base. |
| | Shoulder / elbow / wrist | arm configuration |
| | Turn numbers J1 to J6 | full turns of each axis, with the sign of the angle |

RX, RY and RZ are rotations about the **fixed** axes X, then Y, then Z, as the SRCI specification defines them (the same as Z-Y'-X''
about the moving axes). Near RY = ±90° RX and RZ can jump although the robot hardly moves: the same orientation then has many
pairs of RX and RZ.

### Error box

![Tab Overview with a pending error](images/overview_error.png)

The red box appears above the tabs while errors are pending. It has one entry per error, the newest at the top:

- **First line:** time, command, number of the command (cmdID) and error code, for example `16#6C04`. Errors that no command
  caused have only the time and, if known, the code.
- **Second line:** the cause.
- **Click on an entry:** shows all messages of this error, a second click closes it. One error writes several messages, they
  still count as one error.
- **x 3:** the same error came directly again, here three times in total.

Many errors: the box gets a scroll bar. It keeps the newest 20, older ones are in the [log](#8-tab-log-and-save-diagnosis).

The last line shows which commands the **client** has to send, for example GroupReset, then EnableRobot. GroupReset clears all
errors. The add-in has no button to acknowledge an error, as the client controls the robot.

## 7. Tab RA status

![Tab RA status](images/ra_status.png)

The status word of the robot arm from the last answer, exactly as the client receives it.

| Element | Meaning |
|---|---|
| `16#........` | the status word as a hexadecimal number |
| **Copy** | copies the word and all its bits as text to the clipboard |
| List of bits | filled green: the bit is set. Filled red: set and an alarm (ErrorPending, CollisionDetected). Empty circle: not set. |
| RA sequence state (bits 8-9) | the frame marks the current state |
| Operation mode (bits 10-12) | the frame marks the current mode |

| Bit | Name | Set when |
|---|---|---|
| 0 | IsMoving | the robot moves |
| 1 | PrimarySequencePaused | the primary sequence is paused |
| 2 | InPrimaryPos | the robot has not left the primary sequence, or is back at the position where it was left |
| 3 | SecondarySequenceActive | the secondary sequence is active |
| 4 | IsBlending | the robot is blending from one motion into the next |
| 5 | ErrorPending | an error has not been acknowledged |
| 6 | RestartInProgress | the controller restarts |
| 7 | Enabled | the robot is switched on |
| 13 | CollisionDetected | a collision was detected |
| 14 | RestartRequested | the controller asks for a restart |
| 15 to 17 | Accelerating, Decelerating, ConstantVelocity | phase of the motion |

The simulation does not set every bit in every situation where a real controller would.

## 8. Tab Log and "Save diagnosis"

![Tab Log](images/log.png)

| Element | Function |
|---|---|
| Level | All, Info and above (default), Warnings and errors, Errors. It only filters the display. Debug messages exist only if "Show SDK debug messages" is on in the settings. |
| Search | shows only lines that contain the text |
| **Open file** | opens the log file |
| **Open folder** | opens the folder with all log files |
| **Save diagnosis** | asks for a file name and writes one text file with version, connection, robot, status word, streaming values and log |

Warnings are yellow-brown, errors are red, debug messages are grey. If the same message comes again and again, the log shows it
once and then the number of repetitions.

The window keeps the last 2000 messages, plus 2000 debug messages. The files are in `%LOCALAPPDATA%\SRCI\RoboDK\log`, one per robot
(`<robot>_<port>.log`) and `plugin.log`. At 5 MB a file is renamed to `<name>.1.log` and a new one begins, one old file is kept.

A log and a saved diagnosis contain robot names, the client address and the path of the DLL. Read them before you pass them on.

## 9. Tab Streaming

**Streaming version only, experimental.** The client sends joint set points in short intervals (command *MoveStreaming*), the
robot follows them with a small delay. The tab shows how evenly the set points arrive.

![Tab Streaming](images/streaming.png)

*Example with a simple Python test client on a normal Windows PC. The figures are no measure of what is possible.*

Without a stream the tab shows the values of the last one.

| Value | Meaning | Good to know |
|---|---|---|
| Update rate | set points per second, over the last 400 intervals. "target" is the rate the client has announced. | should be close to the target |
| Jitter | how unevenly the set points arrive: standard deviation of (interval of arrival − interval of the client time stamps) over the last 400 intervals | small compared with the sample period |
| 99 %, max | 99 % of the deviations are smaller than the first value; "max" is the largest one since the start of the stream or the last reset | single peaks are normal on Windows |
| Playback delay | time between the arrival of a set point and its execution, mean of the last 100 cycles. "set" is the delay the client has asked for (InterpolationDelay). | a longer delay tolerates more jitter |
| Reserve | how early a set point arrived before it was needed, smallest value since the start or the last reset | yellow below 5 ms, red below 0: there was a gap |
| Buffer | set points that have arrived and are not yet executed, with the lowest value | |
| Missed / late | set points that never arrived (gap in the counter) / sample periods without a new set point. "watchdog at": more missing periods in a row than this stop the stream. | yellow if not 0 / 0 |

In formulas, for a set point *k* with the arrival time *a* and the client time stamp *t*:

```text
deviation(k) = (a(k) - a(k-1)) - (t(k) - t(k-1))
jitter       = standard deviation of the last 400 deviations
lateness(k)  = (a(k) - t(k)) - smallest (a - t) of the last 10 s
reserve(k)   = InterpolationDelay - lateness(k) - (t(k) - t(k-1))
```

The clocks of client and PC are not synchronized. The fastest set point of the last 10 s counts as "no delay", so the constant
latency of a network cannot be seen here.

**Diagram:** the last 400 intervals between two set points in ms. The solid line is the sample period.

| Row under "Stream" | Meaning |
|---|---|
| State | READY (waits for the first set point), ACTIVE, DECELERATING, ERROR_STOP, or "ended" |
| Running since / Duration | length of the stream |
| Set points | number received |
| Sample period | interval that the client has announced |
| Reported to the client | cycle and allowed sample periods, from "Cycle time" in the settings |
| Largest distance to the start | largest distance of a joint from the first set point |
| Stop on stream error | the setting, see [Stop on stream error](#stop-on-stream-error) |
| Last stop while moving | how the last interrupted stream was stopped |

| Button | Function |
|---|---|
| **Reset statistics** | clears the diagram, jitter, reserve and the lowest buffer value. The counters stay. |
| **Pause** / **Resume** | freezes the display of this tab. The stream goes on. A new stream ends the pause. |

Error codes of the stream:

| Code | Meaning |
|---|---|
| 16#8F50 | general streaming error |
| 16#8F51 | the client has not configured the telegram blocks for the set points |
| 16#8F52 | the first set point is too far from the actual position |
| 16#8F53 | set points are missing or late |
| 16#8F54 | a set point violates a limit |

No error code, the stream waits:

- **The robot is switched off:** MoveStreaming waits like every other motion and does not become `Ready`. Switching the robot on
  does not start it. End it, send GroupStop and start it again. This also applies if the robot is switched off while a stream is
  READY.
- **Other motions are still running or waiting:** the stream becomes `Ready` when they are done.

The robot can stay switched on when the client changes between a stream and other motions. End the stream before the next motion.

## 10. Items in the station

The add-in creates items in the station when the client needs them. You can move them in RoboDK, the client is informed about
the change.

| Item | Meaning |
|---|---|
| `SRCI Base` | reference frame at the robot base, only if the robot has no frame of its own |
| `SRCI Frame n` | frame n of the client |
| `SRCI Tool n` | tool n of the client |
| `SRCI Fixed Tool n` | external (stationary) tool |

Inputs, outputs and registers are station parameters that begin with the name of the robot, for example `<robot> DO1.3`,
`<robot> DI1.3`, `<robot> AO2`, `<robot> Int5` or `<robot> Real7`. The command CallSubprogram with job n runs the program
`<robot> Job n` of the station, or `Job n`.

## 11. Typical problems

| Problem | What to check |
|---|---|
| The add-in does not load | Windows 64 bit and RoboDK 64 bit? DLL unblocked (right-click, Properties)? [Visual C++ Redistributable x64](https://aka.ms/vs/17/release/vc_redist.x64.exe) installed? |
| "No robot in the station" / "No robot enabled in the settings" | Open a station with a robot, set "Server on" on its page in the settings. |
| "port ... not available" | Another program uses the port, or a second RoboDK is running. Choose another port in the settings, also in the client. |
| "invalid bind address" | The address in the settings is not a valid IPv4 address. |
| The client does not connect | Server started? Port of the right robot? For a client on another PC: address `0.0.0.0` and the Windows firewall. |
| The client connects but is not initialized | Same telegram lengths on both sides? A telegram that is too short is shown at the top of the robot tab. Is another client connected to this port? Look at "Telegram state". |
| The robot does not move | "Power on"? An error pending (red box)? Override above 0 %? RA state "Interrupted": the client has to continue or stop the sequence. |
| The robot moves very slowly | Look at the override. The simulated controller starts with 5 %, the client can raise it (ChangeSpeedOverride). |
| Changed settings have no effect | A client is connected: stop and start the servers. Does the robot have own values? Its page in the settings shows them in bold. |
| The values of a robot are gone after opening the station | They are part of the station: save the station after changing them. They are on the page of the robot, not on the page "Default values". |
| "LifeSign timeout" | The client sent nothing for too long, for example at a breakpoint. Reset the client and initialize again. |
| A motion stops with an error | The log names the reason: joint limit, target not reachable, path not possible or collision. |
| The program waits forever for a refused motion | See [A motion is refused](#a-motion-is-refused). |
| A linear move is refused near the wrist singularity | See [Limits of the path check](#limits-of-the-path-check). |
| Another robot pauses for a moment when a linear move starts | Collision checking is on in RoboDK: RoboDK then checks the whole path before the move, and all robots wait. Without collision checking the add-in checks the path itself and nothing waits. |
| The version did not change after an update | RoboDK still uses the old DLL: close RoboDK completely and start it again. |

### A motion is refused

If a motion cannot be executed (joint limit, target not reachable, path not possible, collision), the robot is switched off. As
SRCI requires it, the block of the motion then does **not** report `Error`:

- The block of the motion shows `CommandInterrupted`, stays `Busy` and names the reason in `InfoID`, for example `16#6C02`
  (error during the motion), `16#6C03` (target not reachable) or `16#6C04` (joint limit).
- The block EnableRobot shows `Error` with `16#8C04`, and the message buffer contains the text of the error.

A program that only waits for `Done` or `Error` of the motion waits until its own timeout. This includes `client.execute(...)` in
Python and C++. Check `CommandInterrupted` or the error of EnableRobot as well. To go on, send GroupReset, then EnableRobot again
and then GroupStop (removes the refused motion), as the red box shows it.

### Limits of the path check

Before a linear move the add-in checks the whole path. Without collision checking in RoboDK this is its own check, which can
differ from RoboDK near a wrist singularity (for many robots: J5 close to 0):

- The add-in refuses a path if a joint would have to turn more than 10 degrees within 2 mm. RoboDK accepts some of these paths.
- It can accept a path that starts very close to the singularity and that RoboDK refuses. The wrist then turns very fast. A real
  robot may refuse the path or stop. Start such a move with J5 further away from 0, or use a joint move.
- **Collisions are only checked while collision checking is on in RoboDK.** With it, RoboDK checks the path.

If this does not help, use **SRCI > Report an issue ...** and attach the file from
"Save diagnosis". Read it first, it contains names and addresses.

Remember: this is a simulation without safety functions. A program that runs here is not proven for a real robot.

## 12. Supported functions

ReadRobotData reports exactly these functions. The server refuses every other command with the error 16#8F11 (not supported).

| Group | Functions |
|---|---|
| Controller | ReadRobotData, ExchangeConfiguration, EnableRobot, GroupReset, ReadMessages, ChangeSpeedOverride, SetOperationMode, CreateServerLog, ReadServerLog |
| Position | ReadActualPosition, ReadActualPositionCyclic, ReadActualTCPVelocity |
| Calculation | CalculateForwardKinematic, CalculateInverseKinematic, CalculateCartesianPosition, ShiftPosition |
| Data | Read and Write: FrameData, ToolData, LoadData, RobotReferenceDynamics, RobotDefaultDynamics, RobotSWLimits |
| Joint moves | MoveAxesAbsolute, MoveAxesRelative, MoveDirectAbsolute, MoveDirectRelative, MoveDirectOffset |
| Path moves | MoveLinearAbsolute, MoveLinearRelative, MoveLinearOffset, MoveLinearAbsoluteJ, MoveCircularAbsolute, MoveCircularRelative |
| Moves with auxiliary positions | MoveApproach, MoveDepart, MovePickPlace, each as Linear and Direct |
| Jog and motion control | GroupJog, GroupStop, GroupInterrupt, GroupContinue, SetSequence, ReturnToPrimary, WaitTime |
| Triggers | SetTriggerUser, SetTriggerRegister, SetTriggerError, ReactAtTrigger, WaitForTrigger |
| I/O and registers | ReadDigitalInputs, ReadDigitalOutputs, WriteDigitalOutputs, ReadAnalogInput, ReadAnalogOutput, WriteAnalogOutput, ReadIntegers, WriteIntegers, ReadReals, WriteReals |
| Programs | CallSubprogram, StopSubprogram |
| Streaming version only | MoveStreaming (experimental, not part of the standard) |

This is the complete SRCI profile Core and more. CreateClientLog and ReadClientLog, also part of the profile, run in the client.

Not supported in this version are for example splines, conveyor tracking, work areas, force functions, CalculateFrame and
CalculateTool.

Good to know:

- **Approach, depart, pick and place:** the offsets count in the axes of the tool (default) or of the frame. AuxCornerDistance is the
  radius in which the robot rounds the auxiliary position, 0 is an exact stop. VelocityCoefficient changes the speed of the part
  directly at the start (depart) or at the target (approach). Pick and place always stops at its target.
- **MoveLinearAbsoluteJ:** a straight path can end in another arm configuration than the given joints. The server then refuses the
  move instead of stopping in other joints.
- **CalculateInverseKinematic** uses the arm configuration and the turn numbers of the position. Not reachable is 16#8C62, outside
  the joint limits 16#8C63.
- **ShiftPosition:** arm configuration, turn numbers and external axes stay as in the given position.
- **SafeReferencing** has no function bit. The server interrupts the command with 16#8F11, GroupStop ends it.
