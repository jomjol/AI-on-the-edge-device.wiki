# Frequently Asked Questions



##### My device is reboot frequently. What can I do?

There are several reasons for the reboot:

* Frequent HTML requests
* Wrong configuration, missing configuration files
* Unstable hardware - see [[Hardware Compatibility]]

There is a dedicated Wiki page about this: [[Frequent Reboots]]



##### My numbers are not corrected detected. What can I do?

* There is a dedicated Wiki page about the correct setting [[ROI Configuration]]
* This page also includes the instructions for gathering new images for the training.



##### Even after I have setup everything perfect there is a false reading - especially around the zero crossing (roll over to next number)
* The roll over behavior is different for the different meters. E.g.:
  * Rolling over start with different previous position (e.g. at 7, 8 or 9)
  * The neutral position (no rolling) is not perfectly at zero, but rather at something like 7.9 or 8.1, even if it should be exactly 8

* The "PostProcessingAlgo" is trying to judge out of the individual readings, what number it should be. 
  * For example if the previous number is a "1", but the next number seems to be a "8.9", mos probably there was a "zero crossing" and the number is a "9" and not still an "8"

* Currently the setting of the algorithm is set to fit most of the meters and cases. But the parameters do not fit perfectly for all situations. Therefore there might be intermediate states, where the reading is false. 
  This is especially the case, at the positions, where the roll over (zero crossing) is just starting.
* To prevent a sending of false parameters, there is the possibility to limit the maximum allowed change (MaxRateChange).
  Usually after some time and movement of the counters a bit further, the reading is getting back to a stable reading.
* To handle this, a parametrized setting would be needed. This is rather complicated to implement as subtle changes make a relevant difference. Currently this is not implemented. 
  So please be a bit patient with your meter :-)





