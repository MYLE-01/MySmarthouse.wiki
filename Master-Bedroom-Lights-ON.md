Want to have my Side bed lights come on base on who in bed

Shopping List
* [MAT Alarms](https://www.idealinc.com/en/home-monitoring/sensors/other-accessories/sk630-pressure-mat-alarm-with-chime)
* [Sonoff Basic](https://www.itead.cc/sonoff-wifi-wireless-switch.html)

Flash the Sonoff with Tasmota

wire one to the RX and the other to TX of the sonoff

![](https://github.com/MYLE-01/MySmarthouse/blob/master/images/Sonoff-master.PNG)

set the the SwitchMode 2
Turn on the SwitchTopic 1

Check to see if I stand on then do I see any thing

![](https://github.com/MYLE-01/MySmarthouse/blob/master/images/log%20master.PNG)

place under the mattress NOT to close to the side and about where you bum is ok

binarysensor.yaml
```
#=======================================================================
#
#=======================================================================
  - platform: mqtt
    name: "In bed her side"
    state_topic: "cmnd/bed/POWER2"
    qos: 1
    retain: true
    device_class: motion 
#=======================================================================
#
#=======================================================================
  - platform: mqtt
    name: "In bed his side"
    state_topic: "cmnd/bed/POWER3"
    qos: 1
    retain: true
    device_class: motion
#=======================================================================
#
#=======================================================================  
```
light.yaml
```
#=======================================================================
#
#=======================================================================
  - platform: mqtt
    entity_id: "Bedroom"
    name: "Master Bedroom"
    state_topic: "stat/MasterLight/POWER"
    command_topic: "cmnd/MasterLight/POWER1"
    payload_on: "ON"
    payload_off: "OFF"
    optimistic: false
    qos: 0
    retain: true
#=======================================================================
#
#=======================================================================
  - platform: mqtt
    name: "Her Side"
    state_topic: "stat/herSide/POWER"
    command_topic: "cmnd/herSide/POWER"
    payload_on: "ON"
    payload_off: "OFF"
    optimistic: false
    qos: 0
    retain: true
#=======================================================================
#
#=======================================================================
  - platform: mqtt
    name: "His Side"
    state_topic: "stat/hisSide/POWER"
    command_topic: "cmnd/hisSide/POWER"
    payload_on: "ON"
    payload_off: "OFF"
    optimistic: false
    qos: 0
    retain: true
#=======================================================================
#
#=======================================================================
```


![](https://github.com/MYLE-01/MySmarthouse/blob/master/images/master.PNG)


