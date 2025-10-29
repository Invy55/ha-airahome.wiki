If your homeassistant machine is far from the heatpump there are two solutions:

### 🪂 External bluetooth adapter
First one is to get a **better external bluetooth adapter** like the ones from [this list](https://www.home-assistant.io/integrations/bluetooth#known-working-high-performance-adapters)

### 🛜 ESP-Home Proxy
The second solution is to use a **BLE Proxy**. This is achievable with either a generic esp-32 or a specific board. In this short guide I will be focusing on the generic esp, but there are plenty of already made solutions like the [gl-s10](https://www.gl-inet.com/products/gl-s10/).

If you already feel confortable with esphome, you can do this on your own. However you should **check the suggested tweaks** to improve the proxy performance according to my testing:
<details>
  <summary>PLEASE CHECK THIS IF YOU SETUP THE PROXY WITHOUT FOLLOWING THE GUIDE</summary>

In order to **prevent service caching** that breaks reconnection attemps and to keep the esp from dropping the connection, edit the config as follows

```yaml
esp32_ble_tracker:
  scan_parameters:
    # disable active scanning
    active: false

bluetooth_proxy:
  active: true
  # disable service caching that break the integration on restarts
  cache_services: false
  # lower connection slots from 5 to 2 (1 is highly likely to cause
  # issues since it could not be already empty upon reconnection)
  connection_slots: 2
```

</details>

***

> [!WARNING]
> This part is work in progress, should be already complete enough to be followed tho...

I can't fit the entire process of installing esphome on this guide, so I suggest you [look here](https://esphome.io/guides/getting_started_hassio/). From this point I will consider that you have installed esphome and that you can access the web interface from you homeassistant installation.

### To get started `+ NEW DEVICE`

### Choose `CONTINUE`

### Select `New Device Setup`:

**Write your device name, if you are not sure you can call it ble-proxy.**

> [!TIP]
> Avoid using underscores since it will throw a warning

Add your wifi name and password here. This will be the wifi the esp connects to.

> [!TIP]
> Make sure the wifi is reachable from the place were you will be placing the ESP.

### Click `NEXT`

### Select the correct device.
If you are not sure try reading on the ESP metal casing the name of the chip, go for ESP32 if nothing specific is written on it.

### Done. Now let's configure it. Click `EDIT` in you device box

You want to add to the bottom of the configuration this lines:

```yaml

esp32_ble_tracker:
  scan_parameters:
    # disable active scanning
    active: false

bluetooth_proxy:
  active: true
  # disable service caching that break the integration on restarts
  cache_services: false
  # lower connection slots from 5 to 2 (1 is highly likely to cause
  # issues since it could not be already empty upon reconnection)
  connection_slots: 2
```

### `SAVE` and then click `INSTALL`

You will be prompted to chose an installation method. Since I think you are hosting homeassistant locally without a secure connection I suggest you choose `Manual download`. Once compiling end simply click `Factory format (Previously Modern)` to download the firmware.

## Flashing
To flash the firmware for the first time head to https://web.esphome.io/ on a browser like chrome. There you can follow the given instructions to connect the device and `INSTALL` the previously downloaded firmware.

## Homeassistant
Once you have flashed the firmware, put the ESP in the correct place and head to homeassistant. It should have automatically detected the ESP, so you can click add. You should now be ready to re-test the airahome integration.
