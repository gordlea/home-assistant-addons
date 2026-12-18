> **This is the edge build of f02mqtt.** It is rebuilt from every commit to `main` and may contain untested changes.
> Do not run it at the same time as the stable `Flipper Zero 2 MQTT` add-on: both use the same Flipper, MQTT client id and topics.
> Stable releases are published as the `f02mqtt` add-on in this same repository.

# Home Assistant Add-on: Flipper Zero 2 MQTT (f02mqtt)

![Supports aarch64 Architecture][aarch64-shield] ![Supports amd64 Architecture][amd64-shield]

Plug a [Flipper Zero](https://flipperzero.one/) into your Home Assistant machine over USB and send its saved Sub-GHz recordings (`.sub` files) from Home Assistant. Ceiling fans, fireplaces, gates, blinds: anything you have recorded with the Flipper.

Every file becomes:

- **a button**: one press sends the signal once;
- **a "hold" switch**: the Flipper transmits for as long as the switch is on, like holding the button on the original remote (fireplace flame up/down, blinds, dimmers...);
- **a tile in the add-on's "Flipper" sidebar panel**: click to send, or press and hold to keep transmitting until you let go.

See the source code at [f02mqtt](https://github.com/gordlea/f02mqtt/). It can also run standalone, without Home Assistant's add-on system.

> Only transmit to devices you own, on frequencies you are allowed to use where you live.

## TL;DR

**1. One folder per remote.** On the Flipper's SD card, put the `.sub` files of each thing you control in its own folder under `/ext/subghz`. Each folder becomes a Home Assistant device, connected via the Flipper:

```
/ext/subghz/
├── Fireplace/              → device "Fireplace"
│   ├── Flame Up.sub        → button "Flame Up" + switch "Flame Up hold"
│   └── Flame Down.sub      → button "Flame Down" + switch "Flame Down hold"
├── Stairs Fan/             → device "Stairs Fan"
│   ├── Light.sub
│   ├── Speed 1.sub
│   └── Stop.sub
└── Garage door.sub         → button on the Flipper's own device
```

Folder and file names become device and entity names (`_` and `-` turn into spaces, and spaces are fine). Files outside a folder go on the Flipper's own device, next to its battery and status.

**2. Set the options you need.** Most setups only need these:

| Option | When to set it |
|---|---|
| MQTT url, username, password | Your broker is not the Mosquitto add-on. For the EMQX add-on: `mqtt://a0d7b954-emqx:1883` plus its credentials. |
| Include / Exclude | To expose only some files. Globs match the path including the folder, e.g. `Fireplace/**`. Empty Include exposes everything. |
| Maximum hold | To change the safety limit on any transmission (30 s). |
| Serial port | Only if more than one Flipper is plugged in. |

**3. Start the add-on.** After changing files on the SD card, press the Flipper device's **Rescan files** button. A renamed or moved file becomes a new entity, and the old one is removed.

## Requirements

- Home Assistant with the MQTT integration (and discovery enabled, the default).
- A Flipper Zero connected by USB. Close qFlipper and the Flipper mobile app's USB connection: only one program can use the Flipper at a time.
- The `.sub` files in `/ext/subghz` on the Flipper's SD card (where the Flipper saves them).

## Install

In Home Assistant, go to **Settings → Add-ons → Add-on store**, open the ⋮ menu, choose **Repositories** and add `https://github.com/gordlea/home-assistant-addons`. Then install **Flipper Zero 2 MQTT**.

The same repository has an "(edge)" version built from every commit, for testing fixes before release. Run only one of the two: they share the Flipper and the MQTT topics.

## Configure

The defaults work for most setups: the add-on finds the Flipper by itself and uses Home Assistant's MQTT broker.

| Option | Default | |
|---|---|---|
| Serial port | auto | The Flipper's serial device. Set it if you have several Flippers. |
| Include / Exclude | – / `assets/**` | Globs relative to `/ext/subghz` that choose which files to expose, e.g. include `Fan_*` and `fireplace/**`. |
| Tap duration | 500 ms | How long a button press transmits a *protocol* file (Princeton, CAME, ...). RAW recordings always play through once. |
| Maximum hold | 30 s | Safety limit: every transmission stops after this long, even if a switch is left on. |
| Restart interval | 2000 ms | While held, protocol files restart this often (see below). |
| Close Sub-GHz app after | 60 s | The Flipper's screen shows the Sub-GHz app while in use. It is closed after this long idle. `0` keeps it open, so the next press does not wait for the app to start. |
| Rescan interval | 0 | Rescan the SD card every N minutes. The **Rescan files** button does it on demand. |
| Log memory use every | 0 | Log the add-on's memory use every N minutes (off at 0), to help spot leaks. |

MQTT options work as in the other add-ons of this repository: by default the add-on follows Home Assistant's MQTT service, including its TLS setting. `override_mqtt_url` (`mqtt://` or `mqtts://`) and the credential options point it elsewhere. Only the Mosquitto add-on provides that service: with another broker, such as the EMQX add-on, set `override_mqtt_url` (for EMQX, `mqtt://a0d7b954-emqx:1883`) and the credentials. For a broker with a private CA, put the CA certificate in `/ssl` and set `mqtt_tls_ca_file`.

## How holding works

The Flipper's firmware does not repeat a recording for as long as a button is held. A RAW recording plays once; a protocol file sends a fixed number of repeats. So while a hold is on, the add-on restarts the transmission whenever it would run out: RAW recordings right after they finish (their length is read from the file), protocol files every *restart interval*. The gap is three quick USB round trips (release, load, press).

A press that is released very quickly still sends one complete signal, so a short click never sends half a recording.

Holds always end: when switched off, after the *maximum hold* time, when the sidebar panel stops sending heartbeats (closed tab, lost connection), and when the add-on stops.

## Examples

Hold the fireplace "up" signal while a Zigbee remote's button is held (Zigbee2MQTT action sensor):

```yaml
automation:
  - alias: Fireplace up while the remote is held
    mode: restart
    triggers:
      - trigger: state
        entity_id: sensor.living_room_remote_action
        to: brightness_move_up
        id: start
      - trigger: state
        entity_id: sensor.living_room_remote_action
        to: brightness_stop
        id: stop
    actions:
      - action: "switch.turn_{{ 'on' if trigger.id == 'start' else 'off' }}"
        target:
          entity_id: switch.flipper_myflipper_fire_up_hold
```

Hold a signal for a fixed time from a script (the topic uses your Flipper's id, shown in the add-on log and the entity's MQTT info):

```yaml
script:
  fireplace_up_3s:
    sequence:
      - action: mqtt.publish
        data:
          topic: f02mqtt/<flipper-id>/cmd/fire_up/hold_for
          payload: "3000"
```

## Entities

Every file gets a button and a hold switch. Which device they belong to depends on where the file is on the SD card:

- **Folders are devices.** Put the files of one remote in a folder, such as `/ext/subghz/Ceiling_fan/`, and they show up as a "Ceiling fan" device, connected via the Flipper. A file belongs to the folder it is directly in, so `Ceiling_fan/Light/On.sub` is on a "Light" device. Two folders with the same name are named after their whole path instead (`Bedroom Fan`, `Kitchen Fan`).
- **The Flipper is a device too**, named after the Flipper. It holds the files that are directly in `/ext/subghz`, plus battery level, charging, connection status, what is being transmitted right now, a **Stop transmitting** button and a **Rescan files** button.

After moving files around on the SD card, press **Rescan files**. Each entity's id comes from its file's path, so a moved file becomes a new entity and the old one is removed.

[aarch64-shield]: https://img.shields.io/badge/aarch64-yes-green.svg
[amd64-shield]: https://img.shields.io/badge/amd64-yes-green.svg
