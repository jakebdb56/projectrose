# Project Rose

Raspberry Pi experiments for monitoring growing conditions and testing irrigation hardware. Each script runs independently. The planned irrigation controller in `irrigationmain.py` is still a placeholder.

## Start with a sensor reading

Connect an SHT30 on I²C bus 1 at address `0x44`. Enable I²C on the Pi and install the Python 3 `smbus` module, then run the sensor script.

```sh
python3 sht30sensor.py
```

## Other experiments

| Script | Purpose |
| --- | --- |
| [gpio.py](gpio.py) | Alternates BCM pins 23 and 24 every five seconds and displays their status on an LCD. |
| [controls.py](controls.py) | Combines sensor readings, LCD output and GPIO control. |
| [mydevicehook.py](mydevicehook.py) | Tests the Cayenne MQTT client and message callback. |
| [plantconnect.py](plantconnect.py) | Combines the Pi controls with Cayenne dashboard reporting. |

The GPIO scripts change outputs as soon as they run. Disconnect loads while checking relay polarity and pin assignments. For dashboard experiments, configure your own Cayenne credentials outside version control before connecting.
