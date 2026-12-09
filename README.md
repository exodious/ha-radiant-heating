# Radiant heating control for Home Assistant

A Home Assistant package for heating a house with slow radiant floors from the average of several room sensors instead of the single reading at the thermostat. It also sends phone alerts when the heat looks wrong.

**It is log only for now.** It works out when it would call for heat and what it would set the thermostat to, and records that, but it never changes the thermostat. The alerts are its only effect. The idea is to watch its decisions against the real heating for a while before handing it control.

## How it works

- **House average.** Each room sensor labeled `heating_room` counts if it reads 41 to 95 °F and its device has reported within 2 hours. The average needs at least 3 rooms.
  - Zigbee sensors don't resend an unchanged value, so a report from any sensor on the same device (humidity, battery) counts as alive.
  - `sensor.heating_rooms_counted` shows how many rooms are in the average, and its `left_out` attribute names the rest.
- **Control temperature.** `sensor.heating_control_temperature` is the house average, or the thermostat's own reading if too few rooms report.
- **Decision.** A `generic_thermostat` named "Heating (log only)" works from the control temperature and switches `input_boolean.heating_would_call` instead of a boiler.
  - Target 70 °F, with 0.3 °F either side.
  - At least 10 minutes on and 15 minutes off, so a slow floor isn't short-cycled.
- **What it would send.** `sensor.heating_would_set_thermostat_to` records the setpoint it would give the real thermostat:
  - 2 °F above the thermostat's reading, at most 73 °F, to call for heat.
  - 68 °F to stop.

  Nudging the existing thermostat's setpoint keeps the thermostat in charge if Home Assistant goes down.

## Alerts

All go to one phone. The freeze alert is an iOS critical alert, which sounds even when the phone is silenced.

- **Freeze risk:** the house average is under 50 °F, or any labeled sensor is under 45 °F, for 5 minutes.
- **No warming:** the thermostat has called for heat for 2 hours and no `heating_room` sensor has warmed 0.5 °F. That points at the boiler or pump.
- **Lost:** the thermostat has been unreachable for 30 minutes, or too few rooms have reported for an average for 30 minutes.
- **Daily check, 10 AM:** any labeled sensor silent for 6 hours, or any battery under 15 %, including the thermostat's.

## Setup

1. Copy `radiant-heating.yaml` next to Home Assistant's `configuration.yaml` and load it as a package:

   ```yaml
   homeassistant:
     packages:
       radiant_heating: !include radiant-heating.yaml
   ```

2. Give your thermostat the entity ID `climate.thermostat`, or replace `climate.thermostat` in the file.
3. Add the label `heating_room` to each room temperature sensor that should count toward the average.
4. Add the label `heating_watch` to temperature sensors that should only be watched for freezing and in the daily check. An unheated entry or a sensor near the boiler, for example.
5. Replace `notify.mobile_app_your_phone` with your phone's notify action.
6. Check the configuration and restart Home Assistant.

Alerts and sensors use each sensor's area name, so put the sensors in areas.

## Tested with

- Thermostat: Centralite 3157100 (Zigbee, through ZHA).
- Room sensors: SONOFF SNZB-02P temperature and humidity sensors (Zigbee, through ZHA; Home Assistant lists them as eWeLink).
- A single-zone radiant floor, with the thermostat switching the boiler and pump through a relay.

## Related

- [ge-mini-split-esphome](https://github.com/exodious/ge-mini-split-esphome): local control of a GE ductless mini split. Its enforced-control package has `binary_sensor.mini_split_remote_override`, on while someone has taken over the split with its remote. Any automation here that drives a split should leave it alone while that sensor is on.
- [airgradient-usb](https://github.com/exodious/airgradient-usb): an AirGradient air monitor read over USB instead of Wi-Fi. Its temperature can serve as another room sensor.
