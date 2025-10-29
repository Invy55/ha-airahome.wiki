Here's the two most straightforward ways to get the integration on your homeassistant.

I highly suggest you use **HACS**, since it allows for automatic updates and it's faster.

***

### 🔵 Installation via HACS (Custom Repository)
**METHOD 1:**

Click on the button below to install it directly:


[![hacs](https://my.home-assistant.io/badges/hacs_repository.svg)](https://my.home-assistant.io/redirect/hacs_repository/?owner=invy55&repository=ha-airahome&category=integration)

Done! Now simply add an integration, you can do that from ha or by clicking here:

[![hacs](https://my.home-assistant.io/badges/config_flow_start.svg)](https://my.home-assistant.io/redirect/config_flow_start/?domain=airahome)


**METHOD 2:**

1. Open HACS → **Integrations**

2. Click on `⋮` (top right menu) → **Custom Repositories**

3. Enter the repository URL:

   ```
   https://github.com/Invy55/Ha-AiraHome
   ```

   Type: **Integration**

4. Confirm → The integration is now in HACS 

5. Find the integration in HACS → Click **Install**

6. Restart Home Assistant

   ```
   Settings → System → Restart
   ```

7. Add the integration:

   ```
   Settings → Devices & Services → ＋Add Integration → AiraHome
   ```

8. Follow the setup instructions in the UI

***

### 🔵 Manual Installation

1. Download the integration from GitHub Releases:

   [➡️ Ha-AiraHome Releases](https://github.com/Invy55/Ha-AiraHome/releases)

2. Copy the downloaded `airahome` folder to:

   ```
   /config/custom_components/airahome
   ```

3. Restart Home Assistant

   ```
   Settings → System → Restart
   ```

4. Add the integration:

   ```
   Settings → Devices & Services → ＋Add Integration → AiraHome
   ```

5. Follow the setup instructions in the UI