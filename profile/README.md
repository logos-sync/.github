# LOGOS - LOra Gossip OScillator

*In principio erat Verbum, et Verbum erat apud Deum, et Deus erat Verbum.*

LOGOS is a decentralized, distributed system: nodes agree over LoRa radio on a common **rate** and **phase** of a shared oscillator, and each node turns it into its own output. There is no master: every node runs the same firmware and broadcasts its own state together with the state of every other node it knows of, so the network forms a mesh and every node computes the same consensus.
Nodes never send a timestamp: they agree on how fast the oscillator runs and where it is in its cycle. A node can join at any time and the whole network adapts to it; an isolated node keeps running at its own rate and locks in again when it is back.

**[DEMO](https://logos-sync.github.io/logos-configurator/)**: the network simulator runs the real consensus code, compiled to WebAssembly.

## Planned interfaces

- **Motion:** up to 6 step/dir axes; drives over Modbus RTU and CANopen
- **Music:** MIDI clock over USB, BLE and DIN; Ableton Link
- **Media and show control:** OSC over Wi-Fi or Ethernet, for media servers and video players
- **Light:** DMX512, Art-Net / sACN, addressable LEDs, a strobe locked to the motor phase
- **Simulation:** robot arms in ROS 2 / Gazebo

## Repositories

| Repository | Content |
|---|---|
| [logos-core](https://github.com/logos-sync/logos-core) | the consensus library: rate and phase agreement, radio protocol, network simulation model for the tests |
| [logos-show](https://github.com/logos-sync/logos-show) | the show file: format, a reader that evaluates every track at any phase (joint poses, light curves, MIDI events), converters from Blender, MoveIt, G-code and CSV |
| [logos-feather-m0](https://github.com/logos-sync/logos-feather-m0) | proof of concept on the Adafruit Feather M0 LoRa: phase lock over LoRa, one stepper motor |
| [logos-node](https://github.com/logos-sync/logos-node) | the node firmware for the ESP32-S3: one firmware for every node, its role is configuration. Its `lib/` holds the motion follower, the MIDI clock and the light outputs |
| [logos-blender](https://github.com/logos-sync/logos-blender) | Blender add-on: align trajectories, audio and video on a beat timeline, preview, export one show file per node |
| [logos-configurator](https://github.com/logos-sync/logos-configurator) | browser app: finds the nodes, uploads firmware and show files, sets parameters, shows their status; hosts the network simulator |
| [logos-ros2](https://github.com/logos-sync/logos-ros2) | ROS 2 / Gazebo: simulated robot arms that follow real LOGOS nodes |
| [.github](https://github.com/logos-sync/.github) | this page |

Clone the repositories side by side in one folder: the firmware and the tools use the libraries from their sibling folders (e.g. `../logos-core`).

All software is free under **GPL-3.0-or-later**.
