# 📡 HA is Too Far from Aira

If your Home Assistant machine is too far from the heat pump to maintain a stable Bluetooth connection, there are two solutions.

---

## 🔌 External Bluetooth Adapter

The quickest option is to swap your host's built-in adapter with a **better external USB Bluetooth dongle**. HA maintains a list of [known working high-performance adapters](https://www.home-assistant.io/integrations/bluetooth#known-working-high-performance-adapters).

**Placement matters as much as the adapter itself.** Don't just plug it directly into the back of your host — plug it into a short **USB extension cable** and position it somewhere with a clearer path to the heat pump. The host's case (especially metal) and surrounding hardware can actively interfere with the signal.

> [!TIP]
> USB 3.0 ports are a well-known source of 2.4GHz interference that affects both Bluetooth and Wi-Fi. If your host has USB 2.0 ports available, use one of those for the dongle. If not, a shielded USB extension cable to move the dongle away from the USB 3.0 ports can help.

> [!WARNING]
> When you plug in an external dongle, Home Assistant may keep using the internal adapter instead of the new one. To avoid this, disable the built-in adapter by navigating to `Settings → Devices & Services → Bluetooth`, find the entry for the **internal adapter**, and click its `⋮` menu → **Disable**.

**Keep in mind that this solution has limits.** If the distance is large or there are thick walls between the host and the heat pump, even a high-quality dongle won't be enough — the physics just don't work out. In that case, an ESPHome proxy (below) is the right answer.

> [!NOTE]
> In theory, you could also place the dongle physically close to the heat pump using a **USB-over-IP device** or a very long USB cable, effectively decoupling the adapter's position from the host. This hasn't been tested by other users before, so proceed with caution — but it's worth knowing the option exists.

---

## 🛜 ESPHome Bluetooth Proxy

> [!IMPORTANT]
> Before buying anything, read this entire section — the choice of board and whether you need ethernet or Wi-Fi depends on your specific situation, and there are cheaper alternatives to running a cable that are worth knowing about first.

The more flexible solution is to use a **BLE Proxy**: a small ESP32 device placed close to the heat pump that relays Bluetooth traffic to Home Assistant over your network. There are purpose-built boards for this (like the [GL-S10](https://www.gl-inet.com/products/gl-s10/)), but a generic ESP32 will do the job as well and is what this guide covers.

### Ethernet vs. Wi-Fi ESP32

A standard ESP32 has to run both Wi-Fi and Bluetooth on the same chip simultaneously, which puts it under real strain and can affect both connection stability and range. If possible, opt for an **ethernet-capable ESP32 board** — with ethernet handling the network side, the chip can focus entirely on Bluetooth, resulting in a noticeably more stable proxy.

Recommended boards:

| Board | Type | Notes |
|-------|------|-------|
| [Waveshare ESP32-S3-ETH](https://www.waveshare.com/esp32-s3-eth.htm) | Ethernet | Recommended — tested and used by the developer |
| [WT32-ETH01](https://www.seeedstudio.com/Ethernet-module-based-on-ESP32-WT32-ETH01-p-4736.html) | Ethernet | Good alternative |
| [GL-S10](https://www.gl-inet.com/products/gl-s10/) | Ethernet | Purpose-built BLE proxy, no soldering needed |
| Generic ESP32 | Wi-Fi | Works, but less stable than ethernet options |

> [!TIP]
> Don't have ethernet cabling where your proxy needs to go? A practical alternative is to pair an ethernet-capable ESP32 with a **cheap Wi-Fi range extender that has an ethernet port**. The extender handles all the wireless networking, and the ESP32 connects to it via cable — you still get the full stability benefit of offloading Wi-Fi from the ESP32 chip, without needing to run cable across the house.

---

## ⚙️ Recommended Configuration Tweaks

Whether you follow the guide below or set up the proxy yourself, make sure to apply these settings to your ESPHome config. They make a significant difference in connection stability.

> [!TIP]
> It is also recommended to add a restart button regardless of the chosen configurations, allowing you to reboot the proxy remotely from Home Assistant without having to physically unplug it.

**For Wi-Fi ESP32:**

```yaml
esp32_ble_tracker:
  scan_parameters:
    # disable active scanning
    active: false

bluetooth_proxy:
  active: true
  # disable service caching that breaks the integration on hp restarts
  cache_services: false
  # lower connection slots from 5 to 2 (1 is too likely to already be
  # occupied when the integration tries to reconnect)
  connection_slots: 2

button:
  - platform: restart
    name: "Restart Device"
```

**For Ethernet ESP32 (Waveshare ESP32-S3-ETH):**

```yaml
ethernet:
  type: W5500
  clk_pin: GPIO13
  mosi_pin: GPIO11
  miso_pin: GPIO12
  cs_pin: GPIO14
  interrupt_pin: GPIO10
  reset_pin: GPIO9

esp32_ble_tracker:
  scan_parameters:
    # disable active scanning
    active: false

bluetooth_proxy:
  active: true
  # disable service caching that breaks the integration on hp restarts
  cache_services: false

button:
  - platform: restart
    name: "Restart Device"
```
---

## 🏁 Setting Up the Proxy (Step by Step)

This guide assumes you have ESPHome installed and accessible from your Home Assistant instance. If not, [start here](https://esphome.io/guides/getting_started_hassio/) first.

### 1. Create a new device

In the ESPHome dashboard, click **`+ NEW DEVICE`** → **`CONTINUE`** → **`New Device Setup`**.

Enter a name for your device — `ble-proxy` works fine.

> [!TIP]
> Avoid underscores in the name — ESPHome will throw a warning about it.

Enter your Wi-Fi network name and password. This is the network the ESP32 will connect to. *(Ethernet users: skip this — not required.)*

> [!IMPORTANT]
> Make sure the Wi-Fi network is reachable from where you plan to place the ESP32.

Click **`NEXT`**.

### 2. Select the correct board

Choose the board that matches your hardware. If nothing specific is written on the chip's metal casing, select **ESP32**.

### 3. Add the BLE proxy config

Click **`EDIT`** on your device and add the following to the bottom of the configuration:

**For Wi-Fi ESP32:**

```yaml
esp32_ble_tracker:
  scan_parameters:
    active: false

bluetooth_proxy:
  active: true
  cache_services: false
  connection_slots: 2

button:
  - platform: restart
    name: "Restart Device"
```

**For Ethernet ESP32 (Waveshare ESP32-S3-ETH):**

```yaml
ethernet:
  type: W5500
  clk_pin: GPIO13
  mosi_pin: GPIO11
  miso_pin: GPIO12
  cs_pin: GPIO14
  interrupt_pin: GPIO10
  reset_pin: GPIO9

esp32_ble_tracker:
  scan_parameters:
    active: false

bluetooth_proxy:
  active: true
  cache_services: false

button:
  - platform: restart
    name: "Restart Device"
```

> [!WARNING]
> Before saving, scroll through the full config and make sure none of the keys you're adding (e.g. `ethernet`, `esp32_ble_tracker`, `bluetooth_proxy`, `button`) are already defined elsewhere — ESPHome will refuse to compile if the same top-level key appears twice.

Click **`SAVE`**, then **`INSTALL`**.

### 4. Flash the firmware

When prompted for an installation method, choose **`Manual download`**, then click **`Factory format`** to download the firmware file.

To flash it, open [web.esphome.io](https://web.esphome.io/) in a Chromium-based browser, connect your ESP32 via USB, and follow the on-screen instructions to install the downloaded firmware.

---

## 🎉 Adding the Proxy to Home Assistant

Once flashed, place the ESP32 near the heat pump and power it on. Home Assistant should detect it automatically. Look for a notification or a new discovered device in **Settings → Devices & Services**.

Once added, reload the AiraHome integration and test the connection.
