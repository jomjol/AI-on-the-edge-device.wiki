# Integration into Home Assistant
There are 3 ways to get the data into your Home Assistant:
1. Using MQTT (Automatically Setup Entities using Homeassistant Discovery)
1. Using MQTT (Manually Setup Entities)
2. Using REST calls

The first one is the easier way if you already have MQTT in use for other sensors.

## Using MQTT (Automatically Setup Entities using Homeassistant Discovery)
Starting with Version `>12.0.1`, AI-on-the-edge-devices support Homeassistant Discovery. Check [here](https://www.home-assistant.io/docs/mqtt/discovery/) to learn more about it and how to enable it in Homeassistant.

You also have to enable it in the MQTT settings of your device:

![grafik](https://user-images.githubusercontent.com/1783586/199350781-e2a59eeb-b5bb-407b-9c0d-2aafab50daab.png)

Make sure to select the right Meter Type to get the right units!
On the next start of the device, it will send discovery topics and Homeassistant should pick them up and show them under `Settings > Integrations > MQTT`:

![grafik](https://user-images.githubusercontent.com/1783586/199352538-ddcc3484-39ef-44f4-a853-53286807d30b.png) 
![grafik](https://user-images.githubusercontent.com/1783586/199352565-9b0ade28-cb43-47b4-821f-7909cad41a73.png)
![grafik](https://user-images.githubusercontent.com/1783586/199352619-217df627-4b87-4fa0-86a2-f5347c452fdb.png)








### Using MQTT (Manually Setup Entities)
First make sure with an MQTT client (for example [MQTT Explorer](http://mqtt-explorer.com/)) that MQTT works as expected and to get a list of the available topics!

Then add a sensor for each property:
```yaml
- platform: mqtt
  name: "Gasmeter Value"
  unique_id: gasmeter_value
  state_topic: "gaszaehler/main/value"
  unit_of_measurement: 'm³'
  state_class: total_increasing
  device_class: gas
  icon: 'mdi:fire'

- platform: mqtt
  name: "Gasmeter Rate"
  unique_id: gasmeter_rate
  state_topic: "gaszaehler/main/rate"
  unit_of_measurement: 'm³/h'
  state_class: measurement
  device_class: gas
  icon: 'mdi:fire'

- platform: mqtt
  name: "Gasmeter Uptime"
  unique_id: gasmeter_uptime
  state_topic: "gaszaehler/uptime"
  unit_of_measurement: "s"
  state_class: measurement
  device_class: duration

  
# Watermeter
- platform: mqtt
  name: "Watermeter Value"
  unique_id: watermeter_value
  state_topic: "wasserzaehler/main/value"
  unit_of_measurement: 'm³'
  state_class: total_increasing
  device_class: gas # There is no class for water, use 'gas' instead
  icon: 'mdi:fire'

- platform: mqtt
  name: "Watermeter Rate"
  unique_id: watermeter_rate
  state_topic: "wasserzaehler/main/rate"
  unit_of_measurement: 'm³/h'
  state_class: measurement
  device_class: gas # There is no class for water, use 'gas' instead
  icon: 'mdi:fire'

- platform: mqtt
  name: "Watermeter Uptime"
  unique_id: watermeter_uptime
  state_topic: "wasserzaehler/uptime"
  unit_of_measurement: "s"
  state_class: measurement
  device_class: duration
```

If you want to convert the `m³` to `l`, use a template sensor:
```yaml
template:
  sensor:
  - name: "Watermeter in l"
    unique_id: watermeter_in_l
    state: "{{ states('sensor.watermeter_value')|float(default=0) * 1000 }}" # Convert 1 m3 => 1000 l
    unit_of_measurement: l
    availability: "{{ states('sensor.watermeter_value') not in ['unknown', 'unavailable', 'none'] }}"
```

If you you want to have the consumption per day, you can use an [Utility Meter](https://www.home-assistant.io/integrations/utility_meter/).
it is a helper and can be used to reset the total increasing values once a day

```yaml
utility_meter:
  utility_meter_gas_per_day:
    source: sensor.gasmeter_value
    cycle: daily

  utility_meter_water_per_day:
    source: sensor.watermeter_value
    cycle: daily
```

Note that you also can add it using the UI.

### Examples
![grafik](https://user-images.githubusercontent.com/1783586/193472069-4135736e-e63a-4afb-8009-5b97aa5c9ac5.png)

![grafik](https://user-images.githubusercontent.com/1783586/193472091-1484aac4-ddc2-48ba-896c-28370963fc2d.png)

### Statistics Graph
Creating Statistics Graphs (eg. usage per day) is easy using the [Energy Dashboard](https://www.home-assistant.io/home-energy-management/):
![grafik](https://user-images.githubusercontent.com/1783586/193471893-d8ab8f5f-0906-4076-8926-8b5a69a24bce.png)

Note that you need to add following entry to each MQTT sensor for this to work:
```yaml
last_reset_value_template: '1970-01-01T00:00:00+00:00'
```

However currently it only supports energy like gas and electricity, but not water.
To have similar statistics for water is a bit tricky, you need to use an Statistics Diagram Card (Use the UI to add it).

The Statistics Graph needs to have the `state_class` set to `measurement`, see https://community.home-assistant.io/t/statistics-graph-just-keeps-going-up/335516/5, so you have to create template sensors for this:
```yaml
  - name: "Watermeter in l 2"
    unique_id: watermeter_in_l_2
    state: "{{ states('sensor.watermeter_in_l') }}"
    unit_of_measurement: l
    state_class: measurement
```

Note that there seems to be a bug in the graph, see https://github.com/home-assistant/frontend/issues/13995!


### InfluxDb Graphs
If you have setup InfluxDB already, it might be easier to fetch statistics from there, eg. daily usage:
```
from(bucket: "HomeAssistant")
|> range(start: v.timeRangeStart, stop: v.timeRangeStop)
  |> filter(fn: (r) => r["entity_id"] == "wasserverbrauch_tag")
  |> filter(fn: (r) => r["_field"] == "value")
  |> timeShift(duration: -1d)
  |> aggregateWindow(every: 1d, fn: max, createEmpty: false)
  |> yield(name: "mean")
```

![grafik](https://user-images.githubusercontent.com/1783586/193473347-c81fc301-c52f-4af0-9fcb-56fab12cacac.png)


## Using REST
When using REST, Home Assistant has to periodically call an URL on the ESP32 which in return provides JSON formated data:
`http://<IP>/json`
This would return:
```JSON
{
"main":
  {
    "value": "512.3020",
    "raw": "0512.3020",
    "error": "no error",
    "rate": 0.000000,
    "timestamp": "2022-10-02T20:32:06"
  }
}
```

Instead of getting JSON, you can also access plain values using the following URLs:
 - `http://<IP>/value.html?all=true&type=value`
 - `http://<IP>/value.html?all=true&type=raw`
 - `http://<IP>/value.html?all=true&type=error`
 - `http://<IP>/value.html?all=true&type=prevalue`


To do such a REST call, you need to create a REST sensor:
```yaml
sensor:
- platform: rest
  name: "Gasmeter JSON" 
  resource: http://<IP>/json
  json_attributes:
    - main
  value_template: '{{ value_json.value }}'
  headers:
    Content-Type: application/json
  scan_interval: 60

template:
  sensor:
  - name: "Gasmeter Value from JSON"
    unique_id: gas_meter_value_from_json
    state: "{{ state_attr('sensor.gasmeter_json','main')['value'] }}"
    unit_of_measurement: 'm³'

```
See also https://community.home-assistant.io/t/rest-sensor-nested-json/243420/9


#### Photo
REST can also be used to show the photo the last ran:
![grafik](https://user-images.githubusercontent.com/1783586/193546075-b247942f-9106-47a4-a64b-42ff96dd9078.png)

To access it, use `http://<IP>/img_tmp/alg_roi.jpg` resp `http://<IP>/img_tmp/raw.jpg`.

***


# old
To add Mqtt fields to Home Assistant you have to add those into your `configuration.yaml`. I use this project for electricity meter there for I put `unit_of_measurement` "kWh". Don't forget to update your Mqtt topic instead of mines `powermeter`. In the same way you can add others if you use multiple rows reading.

```yml
mqtt:
  sensor:
    - name: "Main meter AIOE"
      state_topic: "powermeter/main/value"
      value_template: "{{ value }}"
      unit_of_measurement: "kWh"
      icon: "mdi:flash"
    - name: "Main rate meter AIOE"
      state_topic: "powermeter/main/rate"
      value_template: "{{ value }}"
      icon: "mdi:swap-vertical"
    - name: "Main timestamp meter AIOE"
      state_topic: "powermeter/main/timestamp"
      value_template: "{{ value }}"
      icon: "mdi:clock-outline"
  binary_sensor:
    - name: "Main error meter AIOE"
      state_topic: "powermeter/main/error"
      value_template: "{%if value != 'no error' -%}ON{%-else-%}OFF{%-endif%}"
      json_attributes_topic: "powermeter/main/json"
      icon: "mdi:alert-circle"
```

### With REST

Without using mqtt you can set a sensor in hassio to read the value: 

```yml
- platform: rest
  resource: http://###IP###/wasserzaehler.html
  name: cold_water 
  unit_of_measurement: "l"
```