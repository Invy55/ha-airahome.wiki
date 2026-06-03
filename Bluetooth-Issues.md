# 📵 Bluetooth Issues

Ahh, Bluetooth... [named after a Viking king](https://www.bluetooth.com/about-us/bluetooth-origin/) famous for uniting people — ironic, given how often it refuses to work with others.

If you're here, something isn't working. Don't worry, most Bluetooth issues with this integration are well understood and have a fix. Below are the most common problems, in order of how often people run into them.

---

## 🔄 Device Keeps Disconnecting

This is the most common complaint, and it almost always comes down to **signal quality**.

**If you're using your host's built-in Bluetooth adapter:**

Built-in adapters (especially on mini PCs and Raspberry Pis) are often low-power and easily overwhelmed. Try switching to a **dedicated USB Bluetooth dongle** — it makes a surprisingly large difference. Before buying, check the full [HA is Too Far from Aira](https://github.com/Invy55/ha-airahome/wiki/HA-is-too-far-from-Aira) guide, which covers what to look for, placement tips, and whether a dongle is even the right solution for your situation. HA also maintains a list of [known working high-performance adapters](https://www.home-assistant.io/integrations/bluetooth#known-working-high-performance-adapters).

**If your host is far from the heat pump, or signal is weak:**

A good solution here is an **ESPHome Bluetooth proxy** placed closer to the heat pump. See the [HA is too far from Aira](https://github.com/Invy55/ha-airahome/wiki/HA-is-too-far-from-Aira) guide for how to set one up.

> [!IMPORTANT]
> If you already have a proxy set up, make sure you've applied the recommended configuration tweaks — they make a significant difference in connection stability. They're documented in the [HA is too far from Aira](https://github.com/Invy55/ha-airahome/wiki/HA-is-too-far-from-Aira) guide.

> [!TIP]
> If possible, use an **ethernet-capable ESP32** as your Bluetooth proxy instead of a standard Wi-Fi one. This removes an entire layer of wireless unreliability from the chain and puts less strain on the ESP32's modem, which has to juggle both Wi-Fi and Bluetooth simultaneously. More details in the [HA is too far from Aira](https://github.com/Invy55/ha-airahome/wiki/HA-is-too-far-from-Aira) guide.

---

## ⚡ Unable to Connect After a Power Cut or Random HP Restart

If the integration suddenly can't connect anymore after a power cut, a mains blip, or seemingly out of nowhere, this is likely a **BLE service cache issue**.

Here's what happens: Bluetooth Low Energy devices expose their features (characteristics) at specific internal memory addresses. When Aira loses power or receives a firmware update, these addresses can change. A well-behaved BLE device would notify connected clients about this via a standard "Service Changed" notification — but Aira doesn't always do this correctly, leaving your host holding a stale map that no longer matches reality.

The fix is **not** restarting Home Assistant — it needs to go deeper than that:

1. **Restart the entire host machine** running Home Assistant (not just HA itself — the Bluetooth stack needs a full reset to clear its cached service discovery)
2. **If you're using an ESPHome proxy, restart that too.** It could be holding its own cache of the device's services

> [!WARNING]
> READ CAREFULLY: If none of the above resolved it, a **full Bluetooth cache reset** is an option — but treat it as a last resort. It forces the host to forget the device entirely and clears its cached BLE service map. Usually not necessary unless the stack is genuinely stuck in a bad state.
>
> <details><summary>Show steps</summary>
>
> 1. **Disable the integration** in Home Assistant before doing anything
> 2. **Find your heat pump's Bluetooth MAC address**. It's on the integration's device page (the page listing all exposed entities)
> 3. On the host machine (or web-ui), open a terminal and run:
>    ```bash
>    bluetoothctl remove AA:BB:CC:DD:EE:FF
>    ```
>    Replace `AA:BB:CC:DD:EE:FF` with your heat pump's actual MAC address
> 4. **Restart the host machine**. Make sure reboot the entire system, not just HA, since the full Bluetooth stack needs to reset
> 5. Once back up, **re-enable the integration**
>
> </details>

> [!WARNING]
> Don't keep restarting repeatedly hoping it'll stick. Every restart interrupts any reconnection attempt already in progress and can make it harder for the stack to stabilise. Restart once, then give it a couple of minutes before trying again.

> [!TIP]
> Using `cache_services: false` in your ESPHome proxy config (as described in the [HA is too far from Aira](https://github.com/Invy55/ha-airahome/wiki/HA-is-too-far-from-Aira) guide) prevents the proxy from caching service data in the first place, which makes it much more resilient to exactly this kind of issue.

> [!NOTE]
> This can also happen after an Aira firmware update, for the same reason. If the integration stops working and you recently saw a bump in the firmware version on the Aira app, a host restart is the first thing to try.

---

## ❓ Something Else Is Wrong

If your issue doesn't match either of the above, it may just be a fluke. Bluetooth is flaky and occasional one-off failures are normal. Give it a few minutes and see if it recovers on its own or after an integration reload.

> [!WARNING]
> Don't keep reloading/restarting repeatedly hoping it'll stick. Every attempt interrupts any reconnection already in progress and can make it harder for the stack to stabilise. Reload/Restart once, then give it a couple of minutes before trying again.

If it doesn't, or if the same problem keeps coming back:

- Head over to the [Aira Users Forum](https://airausersforum.com/) and describe what you're seeing — someone has likely been there before
- If you can, **share your logs** (`Settings → System → Logs`, filter by `airahome` or `pyairahome`) — they make diagnosis much faster
- If it looks like a genuine bug, feel free to open an issue on [GitHub](https://github.com/Invy55/ha-airahome/issues) — checking the forum first just helps make sure it's not a known quirk