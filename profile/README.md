# LOGOS - LOra Gossip Oscillator Sync

Several identical nodes agree over LoRa radio, **without a master**, on a common **rate** and **phase**. Each node turns them into its own output: motors and robot arms, MIDI clock, OSC and Ableton Link, lights, video. A node that goes offline drifts to its own rate; when it comes back, it locks in again.

**[Try the network simulator in your browser](https://logos-sync.github.io/logos-configurator/)**: the real consensus code, compiled to WebAssembly.

All software is free under **GPL-3.0-or-later**.

## Repositories

### Libraries

C++, hardware-independent, with host tests. They run on the nodes and, compiled to WebAssembly, in the tools: what a preview shows is what a node plays.

| Repository | Content | State |
|---|---|---|
| [logos-core](https://github.com/logos-sync/logos-core) | the consensus: leaderless rate and phase sync, radio protocol, network simulation model for the tests | v0.1.0 |
| [logos-show](https://github.com/logos-sync/logos-show) | the show file: format specification, a reader that evaluates every track at any phase (joint poses, light curves, MIDI events), converters from standard formats (see below) | planned |

Libraries used only by the node firmware live in [logos-node](https://github.com/logos-sync/logos-node) `lib/`: the per-axis motion follower (limited acceleration, never a jump, approach move after a join), the MIDI clock (24 clocks per beat, Start / Song Position / Continue / Stop; v0.1.0, tested), the light outputs (DMX512, Art-Net / sACN, pixel LEDs, phase-locked strobe), radio, drives, OSC / Link, configuration.

### Firmware

| Repository | Content | State |
|---|---|---|
| [logos-feather-m0](https://github.com/logos-sync/logos-feather-m0) | proof of concept on the Adafruit Feather M0 LoRa: phase lock over LoRa, one stepper axis | step 1; archived afterwards |
| [logos-node](https://github.com/logos-sync/logos-node) | the final firmware, ESP32-S3: on the DevKitC-1 (step 2) and on the custom PCB (step 3). One firmware for every node; a node's role is configuration | planned, step 2 |

### Hardware

| Repository | Content | State |
|---|---|---|
| logos-hardware | custom PCB (KiCad), step 2 wiring, parts lists, enclosure, 3D-printed parts. Until it exists, the step 2 parts list and the PCB plan are in logos-node. License to choose (CERN-OHL-S is the copyleft counterpart of the GPL for hardware) | not created yet |

### Tools

| Repository | Content | State |
|---|---|---|
| [logos-blender](https://github.com/logos-sync/logos-blender) | Blender add-on: import trajectories, audio and video, align them on a beat timeline, preview, limit check, export one show file per node | planned |
| [logos-configurator](https://github.com/logos-sync/logos-configurator) | browser app: finds the nodes, uploads firmware and show files over Wi-Fi (USB via Web Serial), sets parameters (network, key, per-node phase offsets, speeds), live status, network simulator (logos-core compiled to WebAssembly) | simulator available, rest planned |
| [logos-ros2](https://github.com/logos-sync/logos-ros2) | ROS 2 / Gazebo: simulated robot arms that follow real LOGOS nodes - bridge, player, launch files, dev container | planned |
| [.github](https://github.com/logos-sync/.github) | this page, shared CI templates | |

## Working on several repositories

Clone them side by side in one folder. During development the firmware and the tools use the libraries from there (PlatformIO `symlink://../logos-core`); releases pin library tags instead.

```
LOGOS/
├── logos-core/
├── logos-feather-m0/      uses ../logos-core
├── logos-configurator/    simulator builds from ../logos-core
└── ...
```

## How the pieces fit

```
 Blender, MoveIt, CAM (G-code), CSV, audio / video
            │
            ▼
 logos-blender  or  logos-show converters  ──►  one show file per node
                                                      │
                                     logos-configurator (upload over Wi-Fi)
                                                      │
              ┌───────────────────────────────────────┴──────────────┐
              ▼                                                      ▼
 logos-node: plays the show against the shared phase       logos-ros2: simulated arms
   (logos-core, logos-show reader; lib/: motion follower, MIDI clock, light outputs)
              ▲
              │ LoRa: rate and phase, no master
              ▼
 other nodes
```

## The show file (logos-show)

**What:** everything one node plays, timed in **beats of the shared phase** instead of seconds: joint trajectories, MIDI events, light cues, cues for media players (video and audio play on a separate player, not on the node), and a latency offset per output. One file per node, with a header: show ID, format version, loop length. Because time is in beats, a show stays aligned when the group tempo drifts.

**When:** whenever content goes to a node.

1. Author it in Blender (or plan it in MoveIt, take G-code from a CAM tool, write a CSV).
2. Export with the Blender add-on or a logos-show converter: one show file per node.
3. Upload with logos-configurator; each node checks the file and switches to it at a loop boundary.
4. The node plays it. The ROS 2 player reads the same file for simulated arms.

Not used in step 1: the Feather's single trajectory is compiled into its firmware.

## Roadmap

| Step | What | Nodes |
|---|---|---|
| **1. Proof of concept** | phase lock over real LoRa, one motor per node | 2× Feather M0 LoRa |
| **2. Prototype of the final node** | the final firmware; every interface of the custom PCB on breakout boards; simulated arms in ROS 2 | 2× Feather M0 + 2× ESP32-S3 DevKitC-1 |
| **3. Custom PCB** | one board, one firmware, for installations of dozens of nodes | ESP32-S3 module + SX126x LoRa module |
