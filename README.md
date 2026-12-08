# HomeKit Arduino Bridge

A microcontroller rig with temperature, motion, and door sensors that I bridged
into HomeKit. Lights, the garage, and the thermostat now all respond to what
the sensors report.

## Status

Early build — work in progress.

## What it does

- **Temperature, motion, and door sensors** read by the microcontroller and
  published where Apple Home can see them.
- **Lights, garage, and thermostat** react to what those sensors report.
- **HomeKit bridge**, so everything shows up in the Home app alongside my
  other accessories.

## Hardware

- Microcontroller (Arduino-class)
- Temperature, motion, and door sensors

## Related projects

- [OpenClaw Assistant](../openclaw-assistant)
- [Cisco Switch Lab](../cisco-switch-lab)

## About

Part of my CS 220 portfolio. See [my GitHub profile](https://github.com/CBrisko).
