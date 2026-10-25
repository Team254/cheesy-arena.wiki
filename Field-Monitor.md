The **FMS Field Monitor** provides a live view of robot connectivity, driver station status, and match state styled after the official *FIRST* Field Monitor.

To view the FMS Field Monitor, open the Cheesy Arena web interface (typically `http://10.0.100.5:8080`) and select **Display &rarr; FMS Field Monitor** (or **FMS Field Monitor (FTA)**) from the navigation bar, or navigate directly to `/displays/fms_field_monitor`. Use **`Ctrl+B`** (or **`Cmd+B`** on macOS) at any time to swap the left/right position of the Red and Blue field ends.

![Field Monitor Overview - Pre-Match Disconnected](https://github.com/user-attachments/assets/e5ed58dc-4251-4cbd-bfd2-e54fd732dc5b)


The Field Monitor shows match state and robot/driver station connectivity:
* **Top Row:** Displays the loaded match number/name (e.g., `Qualification 12 of 42`), field **Access Point** and **Switch** status badges (when Network Security is enabled), the match countdown timer (in seconds), and the current match state (`PRE-MATCH`, `AUTONOMOUS`, `PAUSE`, `TELEOPERATED`, `POST-MATCH`, or `TIMEOUT`).
* **Bottom Row:** Displays the last match cycle time, whether the event is running ahead/behind/on schedule, and—when in FTA mode (`?fta=true`)—the live Red and Blue alliance scores.

## Driver Station Pane

Each of the six driver stations has a pane that shows status for that station. By default, Red 1–3 are stacked top-to-bottom on the left and Blue 3–1 are stacked top-to-bottom on the right, matching the physical layout of the field. In each pane, the large number on the top left indicates the **team number** assigned to that station, followed by the colored **station badge** (`STATION 1`, `STATION 2`, or `STATION 3`). In the example above, Team #1 is assigned to the Red 1 station and Team #6 is assigned to the Blue 3 station.

Four indicators show the connectivity and operational state of the station:

| Label | Description |
| --- | --- |
| **DS** | Driver Station Ethernet and software connectivity. |
| **RADIO** | Robot radio connectivity and Wi-Fi signal quality. |
| **RIO** | Indicates whether the Driver Station is communicating with the roboRIO and whether robot code is running. |
| **Robot Status Pill** | Pill in the top-right corner indicating the current state of the robot (`NOT READY`, `READY`, `AUTO`, `AUTO DISABLED`, `TELEOP`, `TELEOP DISABLED`, `A-STOP`, `E-STOP`, `BYPASSED`, or `NO TEAM`). |

[Status Indicators](#status-indicators) below provides details on the meaning of each connectivity symbol and color.

When a robot is connected, the statistics row at the bottom of the pane populates with live diagnostic metrics about the robot and its field connection:

| Label | Description |
| --- | --- |
| **BATTERY** | Current voltage and lowest (`Min`) voltage reported by the roboRIO. The minimum voltage resets when transitioning from `PRE-MATCH` to `AUTONOMOUS`. Highlights in **red** if the battery drops below **8.0V** while linked. |
| **BWU** | Network bandwidth utilization between the Driver Station and robot, in megabits per second (`Mbps`). Highlights in **red** if bandwidth reaches **7.1 Mbps** or higher. |
| **TRIP** | The round-trip time taken by control/status packets between the Driver Station and the roboRIO, in milliseconds (`ms`). |
| **PACKET LOSS** | Count of control packets sent by the Driver Station that were not acknowledged by the roboRIO. |

## Pre-Match (Connecting & Station Alerts)

As teams plug into their stations and power on their robots during `PRE-MATCH`, live status is shown on the monitor. Prior to any devices connecting (as shown in the overview image at the top of the page), all stations display `NOT READY` with `x DS`, `x RADIO`, and `x RIO`.

![Pre-Match Connecting and Move To Station](https://github.com/user-attachments/assets/df946127-bc5d-4564-a577-a1726ba56730)


In the example above:
* **Red 1 (Team 1):** Has a computer plugged into the station Ethernet port, but the Driver Station software is not communicating (`⚠ DS`).
* **Red 2 (Team 2):** Has the Driver Station connected (`DS`) and the robot radio associated with the Field Access Point, but the Driver Station cannot ping the radio (`⚠ RADIO`).
* **Red 3 (Team 3):** Has the Driver Station (`DS`) and radio (`RADIO`) connected and the roboRIO detected, but robot code is not running (`⚠ RIO`).
* **Blue 1 (Team 4):** Is fully connected (`DS`, `RADIO`, and `RIO` all green) and **`READY`**.
* **Blue 3 (Team 6):** Team 5's laptop is plugged into Team 6's station (Blue Station 3) instead of Blue Station 2, indicated by the yellow bar **`MOVE TO BLUE 2`**. The team's Driver Station and the rear display on the back of the team sign will also indicate that they should move to Blue 2.

![Pre-Match Team Mismatch](https://github.com/user-attachments/assets/c1d0f852-9ee5-4a69-b050-73e2d24bdd84)

* **Red 3 (Team 3):** The laptop connected in Red Station 3 has a team number configured that is not scheduled in the current match, indicated by the yellow bar **`TEAM MISMATCH`**. `TEAM MISMATCH` can also appear if teams from the previous match are still plugged in when the next match is loaded.

## Match Ready

![Match Ready with Bypassed Station](https://github.com/user-attachments/assets/e38419d8-569b-4648-8205-b8494403c20d)

The match is ready to start. Team 3 in Red Station 3 is **Bypassed** (will not run in this match).

> **Note:** When a robot is bypassed, all of the status indicators for that station are greyed out (50% transparency) and display `BYPASSED`, but will still update in real time if the robot or Driver Station connects to the field.

## Match Running

![Match Running Autonomous](https://github.com/user-attachments/assets/f934bf5b-3607-4c9c-a860-5a90eeddc4b0)



All robots are enabled and running in `AUTONOMOUS` mode (`AUTO`).

## Match Running (E-Stop, Disconnect & Warnings)

![Match Running E-Stop and Disconnect](https://github.com/user-attachments/assets/bfad3374-9ba3-4296-b86b-1f4fbc966753)


Robots are running in `TELEOPERATED` mode:
* **Red 1 (Team 1):** The robot's radio and roboRIO lost connection during the match. An elapsed disconnect timer (`x RADIO (14s)` and `x RIO (14s)`) counts up automatically while the match is running.
* **Red 2 (Team 2):** The robot is reporting a low battery voltage (`7.6V Min 7.4`, below the `8.0V` threshold) and high bandwidth utilization (`7.420 Mbps`, at or above the `7.1 Mbps` threshold), causing both metrics to highlight in red.
* **Red 3 (Team 3):** The robot has been E-Stopped (`E-STOP`), either by the alliance station E-Stop button or by field staff.

> **Note:** When a robot is E-Stopped, all of the status indicators for that station are greyed out (50% transparency) and the disconnect timer is suppressed, but indicators still update in real time if the robot or Driver Station connects to the field.

## Post-Match (Match Over / Aborted)

![Post-Match](https://github.com/user-attachments/assets/7821bd1e-bcd0-4837-a91c-793857a40152)

When a match runs to completion or is aborted by field personnel, the monitor transitions to `POST-MATCH`. All stations become greyed out (50% transparency) until the next match is loaded. Robot radios are no longer connected (`x RADIO`), while Driver Station laptops still plugged into Ethernet show `⚠ DS`.

## Special Indicators & FTA Mode

![Special Indicators and FTA Mode](https://github.com/user-attachments/assets/890a8beb-65c8-45c8-8782-e76f3560f005)


* **`New Key` Badge:** In Red Station 2 (Team 2) and Blue Station 1 (Team 4), the grey badge that says **`New Key`** indicates that the team has not yet connected to the field in a match during the event.
* **FTA Mode (`?fta=true`):** Selecting **Display &rarr; FMS Field Monitor (FTA)** (or appending `?fta=true` while logged in as an admin) enables FTA-specific features:
  * **FTA Notes:** Displays a note bar (`💬`) at the bottom of each station pane. Clicking the note bar opens an inline text editor to view or update persistent notes for that team in real time.
  * **Live Scores:** Displays the live Red and Blue alliance scores in the bottom corners of the screen.

---

## Status Indicators

<!-- Individual indicator screenshots can be captured from status_indicators.html if desired -->

## Driver Station (`DS`)

| Indicator | Explanation |
| --- | --- |
| ![x DS](https://github.com/user-attachments/assets/af08e0a5-2320-48b9-ad76-ee8d90e6ed45) | No Ethernet device is detected at the station. |
| ![⚠ DS](https://github.com/user-attachments/assets/a9aeaa0d-7478-4c41-a4cd-3006cd1381ce) | A device is connected via Ethernet at the station, but Cheesy Arena cannot communicate with the Driver Station software. |
| ![DS](https://github.com/user-attachments/assets/7b63e783-d1ff-46d0-a43f-3680f694cd91) | A device is connected with Driver Station software running and the correct team number assigned. |

## Robot Radio (`RADIO`)

| Indicator | Explanation |
| --- | --- |
| ![x RADIO](https://github.com/user-attachments/assets/13f531a2-25a6-4001-aab8-18d4c9203f97) |  The radio is not connected to the Field Access Point. |
| ![x RADIO (14s)](https://github.com/user-attachments/assets/2d4360a9-b5f7-4e22-b549-026c85dd5b12) | The radio disconnected during an active match; displays the elapsed time disconnected (unless bypassed or E-Stopped). |
| ![⚠ RADIO](https://github.com/user-attachments/assets/15e8d630-64e8-4b1d-8d83-f796d50ef8f8) | The radio is connected to the Field Access Point, but cannot be pinged by the Driver Station software. |
| ![RADIO 1 Bar](https://github.com/user-attachments/assets/49cc02f6-5750-449d-925f-924ddc7a9ccc) | The radio is connected to the Field Access Point, can be pinged by the Driver Station software, and has **poor (caution)** connection quality. |
| ![RADIO 2 Bars](https://github.com/user-attachments/assets/1d7c6d2e-aec4-4ded-a782-8035ebfa375a) | The radio is connected to the Field Access Point, can be pinged by the Driver Station software, and has **fair (warning)** connection quality. |
| ![RADIO 3 Bars](https://github.com/user-attachments/assets/1dd95647-9a1c-4731-8089-4dc4c708bf53) | The radio is connected to the Field Access Point, can be pinged by the Driver Station software, and has **good** connection quality. |
| ![RADIO 4 Bars](https://github.com/user-attachments/assets/8829543f-ecbb-47e0-b480-a6ea6b087abd) | The radio is connected to the Field Access Point, can be pinged by the Driver Station software, and has **excellent** connection quality. |

## roboRIO (`RIO`)

| Indicator | Explanation |
| --- | --- |
| ![x RIO](https://github.com/user-attachments/assets/181e23bf-ce43-4247-87c3-93e3d9fe604f) | roboRIO is not detected. |
| ![x RIO (14s)](https://github.com/user-attachments/assets/b2e8a6f9-eac3-425b-8b84-97ef65df16a5) | roboRIO lost communication during an active match; displays the elapsed time disconnected (unless bypassed or E-Stopped). |
| ![⚠ RIO](https://github.com/user-attachments/assets/34aae0a1-7b1d-4fdf-b70d-961fc8b09fb3) | roboRIO is detected, but no robot code is observed running. |
| ![RIO](https://github.com/user-attachments/assets/d018c15d-c3dd-48a1-81e6-d4ad32c628b3) | roboRIO is detected, with robot code running. |

## Robot Status Pill

These robot status pills appear in the top-right corner of each station pane:

| Indicator | Explanation |
| --- | --- |
| ![E-STOP](https://github.com/user-attachments/assets/6590ce63-93b8-4a86-8a65-0787aef183c6) | Robot is E-Stopped *(Pane dimmed to 50% opacity)*. |
| ![A-STOP](https://github.com/user-attachments/assets/1709012f-6f45-4fd8-8dad-63e2b3390d92) | Robot is A-Stopped. |
| ![AUTO DISABLED](https://github.com/user-attachments/assets/d6fcd338-cd70-4ab0-a05e-463814dd0ce1) | Robot is disabled in Autonomous mode. |
| ![TELEOP DISABLED](https://github.com/user-attachments/assets/f2a71ae7-b374-4f48-8033-6d973ed53dbd) | Robot is disabled in Teleoperated mode. |
| ![AUTO](https://github.com/user-attachments/assets/f8a03cdb-bffd-4ff8-bff7-6cc255cf796c) | Robot is enabled in Autonomous mode. |
| ![TELEOP](https://github.com/user-attachments/assets/9a950da0-3dfd-4441-b3dc-e56db8e96051) | Robot is enabled in Teleoperated mode. |
| ![BYPASSED](https://github.com/user-attachments/assets/8a81d026-e666-4d1c-871e-3d7f0766dd63) | Robot has been bypassed and will not run in this match *(Pane greyed out at 50% opacity)*. |
| ![NOT READY](https://github.com/user-attachments/assets/c688e0ea-cd7e-49d7-adc6-e3f3538ffb7f) | Robot is not fully connected and ready for match operation (shown outside of an active match). |
| ![READY](https://github.com/user-attachments/assets/e7672657-ea5e-417f-b4f1-4c8dc620abb2) | Robot is fully connected and ready for match operation (shown prior to match start). |
| ![NO TEAM](https://github.com/user-attachments/assets/35f0f800-f1f1-4ed2-b6fb-f2b7c2b525bd) | No team is assigned to this alliance station for the current match. |

## Additional Indicators & Diagnostic Warnings

| Indicator | Explanation |
| --- | --- |
| ![New Key](https://github.com/user-attachments/assets/99b23c55-b75c-457e-96c9-f4c8f0f120fa) | Appears next to the station badge (`STATION 1..3`) when the assigned team has not yet connected in a match at the event. |
| ![Access Point and Switch Active](https://github.com/user-attachments/assets/a9e91b3d-8346-4ab2-9e3f-e8cadf5f0acb)<br>![Access Point and Switch Configuring](https://github.com/user-attachments/assets/aeb94116-cbc5-4756-ac13-7fbf4c5dfbda)<br>![Access Point and Switch Error](https://github.com/user-attachments/assets/5a438d0b-87b4-436a-b3a2-4006b43a56e0) | Appears in the top status bar when Network Security is enabled, indicating the status of the field network hardware (Green = `ACTIVE`, Blue with `⚙` = `CONFIGURING`, Red with `⚠` = Disconnected/Error). |
| ![Low Battery Warning](https://github.com/user-attachments/assets/1ebdd5d6-d445-45f9-a0a4-962534c136a4) | Battery voltage warning: highlights in red when a connected robot reports battery voltage below **8.0V**. |
| ![High BWU Warning](https://github.com/user-attachments/assets/cc81c017-7ea7-4420-a187-edb00176aae8) | Bandwidth utilization warning: highlights in red when a connected robot consumes **7.1 Mbps or more**. |

## Station Status Alerts

When any of these indicators appear, the connectivity blocks and statistics for that station are hidden until the issue is resolved:

| Indicator | Explanation |
| --- | --- |
| ![MOVE TO BLUE 2](https://github.com/user-attachments/assets/7e9595ab-4eec-4dda-9428-9ae2e06a1aba) | The device connected to the station is running Driver Station software configured for the team that is scheduled to be in Blue Station 2. |
| ![MOVE TO RED 1](https://github.com/user-attachments/assets/ab423e71-a121-4878-aab2-0a87af098724) | The device connected to the station is running Driver Station software configured for the team that is scheduled to be in Red Station 1. |
| ![TEAM MISMATCH](https://github.com/user-attachments/assets/13e24c77-7701-48fd-b93f-3dfd24138603) | The device connected to the station is running Driver Station software configured for a team that is not scheduled to be in this match. |
