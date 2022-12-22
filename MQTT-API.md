# General Information
The device is capable to register to a MQTT broker to publish data and subscribe to specific topics.

The MQTT service has to be enabled and configured properly in the device configuration via web interface (Settings -> Configuration --> Chapter "MQTT")

The following parameters have to be defined:
* URI
* MainTopic
* ClientID
* User (optional)
* Password (optional)
* RetainFlag (optional)

# Published topics
MainTopic/{published topics}, e.g. watermeter/status

## Status
* ### Connection

* ### Interval

* ### MAC

* ### IP

* ### Hostname

* ### Uptime

* ### FreeMem

* ### WifiRSSI

* ### CPUTemp

* ### Status

## Result
* ### Value

* ### Raw

* ### Error

* ### JSON

* ### Rate

* ### Rate_per_time_unit

* ### Rate_per_digalization_round

* ### Changeabsolut

* ### Timestamp

* ### JSON
> All relevant results in JSON syntax

## GPIO
* ### GPIO/GPIO{PinNumber}
> Depending on device configuration (Settings --> Configuration --> Chapter "GPIO")


# Subscibed topics
MainTopic/{subscribed topics}, e.g. watermeter/ctrl/flow_start

## Control

* ### CTRL/flow_start
> Trigger a flow start by publishing to this topic (any character, length > 0)

* ### GPIO/GPIO{PinNumber}
> Depending on device configuration (Settings --> Configuration --> Chapter "GPIO")