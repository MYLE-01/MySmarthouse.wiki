I got one of these

![](https://github.com/MYLE-01/MySmarthouse/blob/master/images/Sonoff%20RF.jpg)

Put Tasmota on it

did a Backlog of

```
Backlog SSID1 wifiname; Password1 itspassword; MqttHost 192.168.1.***; mqttuser mqttuser; mqttpassword itspassword; Hostname RF_Bridge; MqttClient RF_Bridge; Topic RF_Bridge; FriendlyName1 RF_Bridge; PowerRetain 1; module 25

```

![](https://github.com/MYLE-01/MySmarthouse/blob/master/images/RF_Bridge.PNG)


got some of these

![](https://github.com/MYLE-01/MySmarthouse/blob/master/images/DetectorSensor.PNG)

_Home Security Wireless Door Window Detector Sensor for Golden Security GS-WDS07_

 I open the console
move the closer taken it a way
I see these

![](https://github.com/MYLE-01/MySmarthouse/blob/master/images/RF-code.PNG)

Codes

{"RfReceived":{"Sync":13930,"Low":460,"High":1350,"Data":"100B0A","RfKey":"None"}}

and

{"RfReceived":{"Sync":14020,"Low":450,"High":1360,"Data":"100B0E","RfKey":"None"}}


so it look like the Data is the one changing  

now lets put into HA

need to read the Data into HA
Binarysensor 

```
binary_sensor: 
  - platform: mqtt
    state_topic: "tele/RF_Bridge/RESULT"
    name: 'Garage Side Door'
    value_template: '{{value_json.RfReceived.Data}}'
    payload_on: '100B0A'
    payload_off: '100B0E'
    device_class: door
    optimistic: false
    qos: 1
```
in HA it look like this

![](https://github.com/MYLE-01/MySmarthouse/blob/master/images/sidedoor.PNG)

and 

![](https://github.com/MYLE-01/MySmarthouse/blob/master/images/overviewgsd.PNG)

NOW let make it smart

when the Door is open turn on garage Lights for 10mins and it night time only 

need a sensor but as im reading another sensor I can Use a Template
the sun has a 'above_horizon' value to hard to remember
make easy I want  it to say Night or Day

```
  - platform: template
    sensors:
      day_night:
        friendly_name: "Day/Night"
        value_template: >-
          {% if is_state('sun.sun', 'above_horizon') %} Day {% else %} Night {% endif %}
        icon_template: >-
          {% if is_state('sun.sun', 'above_horizon') %} mdi:weather-sunny {% else %} mdi:weather-night {% endif %}
```
look like this

![](https://github.com/MYLE-01/MySmarthouse/blob/master/images/day-night.PNG)

the automation look like this

```
#=======================================================================
#
#=======================================================================
- id: 'Garage Door Open Lights ON'
  alias: Garage Door Open Lights ON
  initial_state: true
  trigger:
  - entity_id: binary_sensor.garage_side_door    # when the Door
    platform: state     # its State
    to: 'on'  # to open / on
  condition:
  - condition: state      # the condition is it Night
    entity_id: sensor.day_night
    state: Night   
  - condition: state   # the condition is Garge light off DONT WANT TO TURN IF ON WHEN DOOR OPEN
    entity_id: light.garage
    state: 'off'
  action:   # WHAT AM I TO DO
  - data:
      entity_id: light.garage       # WHAT ENTITY IS IT
    service: light.turn_on          # WHAT SHOULD I DO
  - delay: 00:10:00                 # DELAY IT FOR HH:MM:SS
  - data:
      entity_id: light.garage       # WHAT ENTITY IS IT
    service: light.turn_off         # WHAT SHOULD I DO
```
DONE when the Side Door open and it Nite time the garage light come on 

HA Know if the Garage MAIN door is open

so I can add that Trigger to the above automation

```
  - entity_id: binary_sensor.garage_door
    platform: state
    to: 'on'
    for:
      seconds: 2   # the door moves in the WIND so only do it if open more than 2 seconds
```

Mark 2 yes could of added a new Automation but why not just add to what we have.


```
#=======================================================================
#
#=======================================================================
- id: 'Garage Door Open Lights ON'
  alias: Garage Door Open Lights ON
  initial_state: true
  trigger:
  - entity_id: binary_sensor.garage_door
    platform: state
    to: 'on'
    for:
      seconds: 2   # the door moves in the WIND so only do it if open more than 2 seconds
  - entity_id: binary_sensor.garage_side_door
    platform: state
    to: 'on'
  condition:
  - condition: state
    entity_id: sensor.day_night
    state: Night
  - condition: state
    entity_id: light.garage
    state: 'off'
  action:
  - data:
      entity_id: light.garage
    service: light.turn_on
  - delay: 00:10:00
  - data:
      entity_id: light.garage
    service: light.turn_off
```






