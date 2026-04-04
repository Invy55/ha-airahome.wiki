# 🏁 Getting Started

So you've decided to take the plunge — welcome aboard! This page walks you through everything you need to get the **AiraHome integration** up and running in Home Assistant.

---

## 💡 What Does This Integration Do?

AiraHome connects your Aira heat pump to Home Assistant **locally via Bluetooth Low Energy (BLE)** — no cloud or permanent account access required.

Once set up, you get access to:

- **Climate controls** — monitor and manage heating/cooling
- **Hot water controls** — monitor and control your domestic hot water
- **Sensors** — temperatures, operating modes, and more
- **Services & actions** — trigger operations directly from automations

> [!NOTE]
> For the full list of available entities, sensors, and controls, see the [Features & Entities](https://github.com/Invy55/ha-airahome/wiki/Features-and-Entities) page.

---

## ✅ Requirements

Before you begin, make sure you have the following in place:

- **Home Assistant** — installed, running, and fully operational
- **A Bluetooth adapter** — see the section below to choose the right one for your setup
- **An Aira heat pump** — reachable via Bluetooth from your HA host
- **Patience** — the setup is straightforward, but may take a few minutes mostly because Bluetooth thinks of itself as a lifestyle, not a protocol

---

## 🔵 Choosing a Bluetooth Adapter

The integration communicates with your heat pump via **Bluetooth Low Energy (BLE)**, so your Home Assistant instance needs a way to reach it. There are three options:

| Option | Best for |
|---|---|
| **Built-in Bluetooth** | HA hosts (e.g. Raspberry Pi) physically near the heat pump |
| **USB Bluetooth dongle** | Same as above, but your machine lacks built-in BT. Could be more stable than built-in |
| **ESPHome Bluetooth proxy** | HA host is far from the heat pump, or in a different room/floor |

> [!IMPORTANT]
> Before buying anything, read the [HA is Too Far from Aira](https://github.com/Invy55/ha-airahome/wiki/HA-is-too-far-from-Aira) guide — it covers all options in detail, including board recommendations, ethernet vs. Wi-Fi trade-offs, and cheaper alternatives that might save you money.

---

## ⚙️ Installation

The recommended way to install is via **HACS**. Click the button below to add the repository directly:

[![Open in HACS](https://my.home-assistant.io/badges/hacs_repository.svg)](https://my.home-assistant.io/redirect/hacs_repository/?owner=invy55&repository=ha-airahome&category=integration)

Once installed, **Home Assistant should detect your heat pump automatically** and prompt you to set it up — or you can add it manually:

<details>
<summary>Click here to show the manual installation button</summary>

[![Add Integration](https://my.home-assistant.io/badges/config_flow_start.svg)](https://my.home-assistant.io/redirect/config_flow_start/?domain=airahome)

</details>


> [!NOTE]
> For manual installation and alternative methods, see the full [Installation Guide](https://github.com/Invy55/ha-airahome/wiki/Installation).

---

## 🔍 Auto-Discovery

Once the integration is installed and your Bluetooth adapter is in range of the heat pump, **Home Assistant should detect the device automatically** and prompt you to set it up from the Notifications panel or the Integrations page.

> [!TIP]
> If your device is not discovered automatically, you can add it manually from **Settings → Devices & Services → Add Integration → AiraHome**.

> [!WARNING]
> Having trouble with discovery or Bluetooth connectivity? Check the [FAQ & Bluetooth Troubleshooting](https://github.com/Invy55/ha-airahome/wiki/Bluetooth-Issues) page before opening an issue — most common problems are covered there. Still stuck? Come chat with us on the [forum](https://airausersforum.com/) — someone has probably been there before you.

---

## 🎉 You're In

That's it — your Aira heat pump should now appear in Home Assistant. From here you can monitor sensors, set up automations, and explore everything the integration exposes.

A few good next steps:

- **Share your setup** — join the community at [airausersforum.com](https://airausersforum.com) and post your experience or performance reports
- **Request features** — have an idea? Start a thread on the [forum](https://airausersforum.com)
- **Found a bug?** — the [forum](https://airausersforum.com/) is a good first stop, then [GitHub Issues](https://github.com/invy55/ha-airahome/issues) if it is confirmed
