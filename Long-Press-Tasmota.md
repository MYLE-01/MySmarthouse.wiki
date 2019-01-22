My Garage Switch is a pushbutton
its was I first thing I Tasmota so it only had 5.10.0b Had a Idea can I do a long Press and turn ON/OFF the workshop lights

1st upload New verson of tasmota [Tasmota latest](https://github.com/arendst/Sonoff-Tasmota/releases/latest)
* get the sonoff-minimal.bin and the Latest my case 6.2.1
* upload minimal first then upload the latest

Now go into the Console
![](https://github.com/MYLE-01/MySmarthouse/blob/master/images/swichmode.PNG)

we to change the switchmode

as we want to change switch1

so we just type in "SWITCHMODE1 5" = Set switch mode to PUSHBUTTON (Normally 1, 0 = toggle, Hold = hold)

now we need to change its Topic

so type in "SwitchTopic 1" = Set MQTT switch topic to Topic

and we also need to change the setoption32

I want to hold the button for 4 sec and do its thing

we just type in setoption32 4

now my log say
```
10:31:14 MQT: cmnd/SONOFF5/POWER1 = ON
10:31:14 MQT: stat/SONOFF5/RESULT = {"POWER":"ON"}
10:31:14 MQT: stat/SONOFF5/POWER = ON (retained)
10:31:17 MQT: cmnd/SONOFF5/POWER1 = OFF
10:31:17 MQT: stat/SONOFF5/RESULT = {"POWER":"OFF"}
10:31:17 MQT: stat/SONOFF5/POWER = OFF (retained)
10:31:19 MQT: cmnd/SONOFF5/POWER1 = HOLD
10:31:19 MQT: stat/SONOFF5/RESULT = {"POWER":"OFF"}
10:31:19 MQT: stat/SONOFF5/POWER = OFF (retained)
10:31:22 MQT: cmnd/SONOFF5/POWER1 = ON
10:31:22 MQT: stat/SONOFF5/RESULT = {"POWER":"ON"}
10:31:22 MQT: stat/SONOFF5/POWER = ON (retained)
10:31:25 MQT: cmnd/SONOFF5/POWER1 = OFF
10:31:25 MQT: stat/SONOFF5/RESULT = {"POWER":"OFF"}
10:31:25 MQT: stat/SONOFF5/POWER = OFF (retained)
10:31:27 MQT: cmnd/SONOFF5/POWER1 = HOLD
10:31:27 MQT: stat/SONOFF5/RESULT = {"POWER":"OFF"}
10:31:27 MQT: stat/SONOFF5/POWER = OFF (retained)
```
NOTE the cmnd/SONOFF5/POWER1  we have to change HA to this

In the light section

```
  - platform: mqtt
    entity_id: GarageLight
    name: "Garage"
    friendly_name: "Garage Lights"
    state_topic: "stat/SONOFF5/POWER"
    command_topic: "cmnd/SONOFF5/POWER1"   # was cmnd/SONOFF5/POWER
    payload_on: "ON"
    payload_off: "OFF"
```
now we add a sensor to read the command_topic

in the sensor section
```
  - platform: mqtt
    name: "Garge Light"
    state_topic: "cmnd/SONOFF5/POWER1"
    qos: 1
    expire_after: "1"  # Forget what just happen
    retain: true
```
note expire_after: this just expire the sensor value back to Unknown

Now the fun bit the Automation

```
- id: 'hold garge light'
  alias: Hold Garge Light
  initial_state: true
  trigger:
  - entity_id: sensor.garge_light
    platform: state
    to: 'HOLD'
  action:
  - data:
      entity_id: light.workshop
    service: light.toggle
```
I also have a Lamp in to workshop I want that to come when then workshop light is on and its night time

```
- id: "Workshop Lamp On"
  alias: 'Workshop Lamp On When workshop light and night'
  initial_state: true
  trigger:
  - entity_id: light.workshop
    platform: state
    to: 'on'
  condition:
  - condition: state
    entity_id: sensor.day_night
    state: Night
  action:
  - data:
      entity_id: light.workshop_lamp
    service: light.turn_on
```

```
- id: Workshop Lamp Off
  alias: 'Workshop Lamp Off When workshop light and night'
  initial_state: true
  trigger:
  - entity_id: light.workshop
    platform: state
    to: 'off'
  condition:
  - condition: state
    entity_id: sensor.day_night
    state: Night
  action:
  - data:
      entity_id: light.workshop_lamp
    service: light.turn_off
```
I could used the light.toggle when I wrote this I did not know that
it WORKS so don't fix what is not broken

NOW when I long PRESS the garage light the workshop light toggle and then if it nite time the workshop lamp toggle also



