<img width="150" height="150" alt="image" src="https://github.com/Teddy-Moeller/universal-sensor-calibration/blob/main/custom_components/sensor_calibration/brand/icon.png" />

# Universal Sensor Calibration
<sub><i> version 2026-11-1</i></sub>

A custom Home Assistant integration that applies calibration only to selected sensor entities without creating duplicate entities. This integration provides an in-place calibration layer for your selected sensors, correcting their values while preserving the original entity structure.

#### About Certification
Universal Sensor Calibration applies user-supplied calibration data to sensor values in Home Assistant.

It does not issue certificates, provide traceability, perform accredited laboratory measurements, provide ISO 17025 compliance, satisfy auditors, impress regulatory authorities, or magically transform hobby sensors into laboratory instruments.

If you know what those things are, you already know why it doesn't. If you don't know what those things are, consider yourself lucky. They tend to arrive with paperwork.

## Features

- Offset calibration
- Selected sensors only
- No duplicate entities
- Works with any Home Assistant sensor platform
  - Zigbee
  - Matter
  - ESPHome
  - MQTT
  - Modbus
  - REST/API sensors

## Requirements

- Home Assistant
- Access to the `custom_components` folder

## Warning

High-frequency sensor updates on resource-constrained systems may cause a growing processing backlog. This can lead to a memory-leak-like situation.

Even a Raspberry Pi 4B can handle a large number of sensors. Actual performance depends primarily on update frequency and overall system load.

## Installation

1. Copy the integration to:
   /config/custom_components/sensor_calibration/

2. Edit calibration.yaml and enter your measured and reference values.
Do not include units.

Example:
   
```yaml
sensor.office_temperature:
  - measured: 25.0
    reference: 25.52

sensor.bedroom_temperature:
  - measured: 21.0
    reference: 20.17
```

3. Edit configuration.yaml
   sensor_calibration:

4. Restart Home Assistant.

## Scope

Universal Sensor Calibration only processes numeric sensor states.

Non-existing sensor entities are ignored by design.
USC subscribes to configured entities.
If no state updates are received, no calibration actions are performed.

Sensors returning text values such as `33%`, `25°C`, `ON`, `OFF`, `OPEN`, `55°40'34.0"N`, `55.6761,12.5683`, or other non-numeric values are ignored.

Examples of valid numeric equivalents include:

- `33` instead of `33%`
- `25` instead of `25°C`
- `55.6761` instead of `55°40'34.0"N`
- `55.6761` and `12.5683` instead of `55.6761,12.5683`

Values such as `ON`, `OFF`, and `OPEN` have no meaningful numeric equivalent and are therefore not calibration candidates.

# Current Version
## v0.1.0

Single-point offset calibration
Calibration applied to original sensor entity
No duplicate entities created
Recursion protection included

## v0.2.0

New calibration point format:

```yaml
sensor.name:
  measured: x
  reference: y
```

## v0.3.0

Multi-point interpolation calibration

# Roadmap

## v0.4.0

First Public Release (Home Assistant Marketplace)

# Attribution

Original Author:
- Teddy Møller

Original Repository:
- https://github.com/teddy-moeller/universal-sensor-calibration

Please retain attribution when creating forks or derivative works.

---

## A Personal Note

Universal Sensor Calibration was created to solve a practical calibration need in Home Assistant.

My background is primarily in software testing, calibration techniques, laboratory processes, and quality assurance rather than software development. The project is therefore developed with a strong focus on documentation, testing, traceability, and practical usability.

While I continue to learn Python and Home Assistant development, feedback and constructive suggestions are always welcome.

### Project Philosophy

Enough process to create confidence.
Not enough process to create frustration.

This is the Way.
