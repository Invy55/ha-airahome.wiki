# ⚙️ Installation

There are two ways to install the AiraHome integration. **HACS is strongly recommended** — it handles updates automatically and takes less than a minute.

---

## ⚙️ Installation via HACS

**Method 1 — one click:**

[![Open in HACS](https://my.home-assistant.io/badges/hacs_repository.svg)](https://my.home-assistant.io/redirect/hacs_repository/?owner=invy55&repository=ha-airahome&category=integration)

**Method 2 — manual HACS setup:**

1. Open HACS → **Integrations**
2. Click `⋮` (top right) → **Custom Repositories**
3. Enter the repository URL and set the type to **Integration**:
   ```
   https://github.com/Invy55/Ha-AiraHome
   ```
4. Confirm → find the integration in HACS → click **Install**
5. Restart Home Assistant:
   ```
   Settings → System → Restart
   ```

---

## 🔧 Manual Installation

1. Download the latest release from GitHub:

   [➡️ Ha-AiraHome Releases](https://github.com/Invy55/Ha-AiraHome/releases)

2. Copy the `airahome` folder into your config directory:
   ```
   /config/custom_components/airahome
   ```

3. Restart Home Assistant:
   ```
   Settings → System → Restart
   ```

---

## 🔍 Auto-Discovery

Once the integration is installed and your Bluetooth adapter is in range of the heat pump, **Home Assistant should detect the device automatically** and prompt you to set it up from the Notifications panel or the Integrations page.

> [!TIP]
> If your device is not discovered automatically, you can add it manually from **Settings → Devices & Services → Add Integration → AiraHome**, or click here:
>
> [![Add Integration](https://my.home-assistant.io/badges/config_flow_start.svg)](https://my.home-assistant.io/redirect/config_flow_start/?domain=airahome)

> [!WARNING]
> Having trouble with discovery or Bluetooth connectivity? Check the [FAQ & Bluetooth Troubleshooting](https://github.com/Invy55/ha-airahome/wiki/Bluetooth-Issues) page before opening an issue — most common problems are covered there. Still stuck? Come chat with us on the [forum](https://airausersforum.com/) — someone has probably been there before you.
