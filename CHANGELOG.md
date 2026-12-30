# Changelog

Changes of the released add-in that users notice. The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
versions follow [Semantic Versioning](https://semver.org/).

## [Unreleased]

### Changed

- License: RoboDK may distribute the unmodified add-in through its Add-in Marketplace, also version 0.3.0
- User guide: pictures of the settings show the normal version

### With streaming (experimental pre-release, will follow)

- Everything of 0.3.0
- MoveStreaming: cyclic joint set points. **Concept proposal, not part of the SRCI standard**; can change at any time
- Tab "Streaming" with update rate, jitter, delay and reserve
- "Stop on stream error": quick stop or soft stop

## [0.3.0] - 2026-12-30

First public version.

- SRCI server for every robot of a RoboDK station, each with its own port
- The complete SRCI profile Core
- Moves with jerk-limited speed profiles, blending, external TCP, jog, speed override, Interrupt / Continue / Stop
- MoveApproach, MoveDepart and MovePickPlace (Linear and Direct), MoveLinearAbsoluteJ
- Forward and inverse kinematics, CalculateCartesianPosition, ShiftPosition, ReadActualTCPVelocity
- Tools, frames, I/O, registers and subprograms of the station
- Status window with diagnosis per robot, log files, "Save diagnosis" and the version of the loaded add-in
- Telegram length, cycle time, dynamics and rated payload per robot, saved in the station
- Settings window with a page for every robot and for the default values, own values are marked
- New errors appear in the status bar of RoboDK and as a red dot with their number at the tab of the robot, a list shows every
  error with time, command, code and cause
- Menu entries "Report an issue", "Request a feature" and "About"
- Several robots move at the same time without holding each other (with collision checking RoboDK checks linear paths first, the
  others pause for a moment)
- After a lost connection or with a silent client the controller runs on until the LifeSign timeout, then the robot is switched off
