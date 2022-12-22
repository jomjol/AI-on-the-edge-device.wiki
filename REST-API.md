Various information is directly accessible over specific REST calls.

For an up-to-date list search the Github repository for [register_server_tflite_uri](https://github.com/jomjol/AI-on-the-edge-device/search?q=httpd_register_uri_handler)

# Often used APIs
Just append them to the IP, separated with a `/`, eg. `http://192.168.1.1/json`

- json
- value
- statusflow
- rssi
- cpu_temperature
- sysinfo
- starttime
- reboot
- lighton
- lightoff
- capture
- capture_with_flashlight
- save
- log (Last part of todays log)
- logfileact (Full log of today)
- ota_page.html
- log.html
- img_tmp/alg_roi.jpg

The `value` entrypoint also support parameters:
 - `http://<IP>/value?all=true&type=value`
 - `http://<IP>/value?all=true&type=raw`
 - `http://<IP>/value?all=true&type=error`
 - `http://<IP>/value?all=true&type=prevalue`

The `save` entrypoint also support parameters:
 - `http://<IP>/save?filename=test.jpg&delay=3`

To trigger a flow start the follwoing API can be called:
- flow_start