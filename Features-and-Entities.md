# 💡 Features & Entities

This page lists every entity, sensor, and control exposed by the AiraHome integration. Entities marked as **diagnostic** are grouped in a separate section on the device page in Home Assistant. Entities marked as **disabled** are not enabled by default but can be turned on individually from the device page.

> [!NOTE]
> Some entities only appear based on your configuration (number of zones, number of phases, and whether heating/cooling is enabled on your device).

> [!IMPORTANT]
> The integration enforces the same constraints as the official Aira app: allowed temperature steps, valid setpoint values, and which modes can be changed.

---

## 🌡️ Climate

One entity per configured zone. Provides full heating and cooling control.

| Entity | Description |
|--------|-------------|
| **Zone 1** | Heating/cooling control for zone 1 |
| **Zone 2** | Heating/cooling control for zone 2 *(only if dual-zone is configured)* |

**Supported HVAC modes:** `Off`, `Heat`, `Cool`, `Heat/Cool` *(available modes depend on how your device is configured)*

**Supported features:**
- Set heating target temperature (10–30°C, step 0.5°C)
- Set cooling target temperature (10–30°C, step 0.5°C)
- Turn on / Turn off

---

## 🚿 Water Heater

| Entity | Description |
|--------|-------------|
| **DHW Tank** | Domestic hot water control |

**Supported temperatures:** 50°C, 55°C, 65°C *(or 55/60/65°C for 100L tanks)*

**Operation modes:**
| Mode | Description |
|------|-------------|
| `off` | DHW heating disabled |
| `heat_pump` | Heat pump only |
| `electric` | Inline heater only |
| `performance` | Heat pump + inline heater simultaneously |

> [!NOTE]
> Temperature cannot be set manually while the scheduler is active.

**Services:**

| Service | Description |
|---------|-------------|
| `airahome.activate_dhw_boost` | Activates DHW boost mode for 1, 2, 3, 4, 6, 8, 12, or 24 hours |
| `airahome.deactivate_dhw_boost` | Deactivates DHW boost mode |

---

## 🔘 Binary Sensors

| Entity | Description | Diagnostic |
|--------|-------------|:----------:|
| **Connection Status** | Whether the integration is connected to the heat pump via BLE | |
| **Manual Mode** | The user has forced a specific mode (heat or cool only), overriding the heat pump's automatic heat/cool selection | |
| **Night Mode** | Night mode is active | |
| **Away Mode** | Away mode is active | |
| **Inline Heater** | Inline (electric) heater is currently active | |
| **DHW Heating** | Domestic hot water heating is enabled | |
| **Defrosting** | Outdoor unit is currently defrosting | |
| **Weather Heating Permissive** | Whether outdoor conditions permit heating: the 24-hour average must be below 20°C, the 3-hour average below 18°C, and the 1-hour average below 16°C. Attributes expose all three averages and any condition preventing heating. [More infos](https://web.archive.org/web/20260916200137/https://www.airahome.com/en-gb/ready-your-aira-heat-pump-for-winter) | ✓ |
| **Alarms** | One or more active alarms on the device. Attributes include alarm type and error codes | |
| **OU Primary Circulator** | Outdoor unit primary circulation pump is running | ✓ |
| **Zone N Circulator** | Zone N circulation pump is running | |
| **Thermostat N Low Battery** | Zone N thermostat battery is low | |

---

## 📊 Sensors

### DHW

| Entity | Unit | Description |
|--------|------|-------------|
| DHW Temperature | °C | Current domestic hot water temperature |
| Target DHW Temperature | °C | Target hot water temperature |
| DHW Scheduled Temperature | °C | Target hot water temperature set by the active schedule. Falls back to the default target if no schedule is active. |
| DHW Boost End | — | Timestamp when the active DHW boost will end if boost is active |

### Temperatures

| Entity | Unit | Description | Diagnostic |
|--------|------|-------------|:----------:|
| Outdoor Temperature | °C | Ambient outdoor temperature | |
| Indoor Unit Supply Temperature | °C | Buffer tank temperature | |
| Calculated Supply Temperature | °C | Supply temperature calculated by the heatpump | ✓ |
| OU Supply Temperature | °C | Outdoor unit supply temperature | |
| OU Return Temperature | °C | Outdoor unit return temperature | |
| OU Evaporator Coil Temperature | °C | Evaporator coil temperature | ✓ |
| OU Gas Discharge Temperature | °C | Refrigerant discharge temperature | ✓ |
| OU Gas Return Temperature | °C | Refrigerant return temperature | ✓ |
| OU Condensing Temperature | °C | Condensing temperature | ✓ |
| OU Evaporating Temperature | °C | Evaporating temperature | ✓ |
| OU Inner Coil Temperature | °C | Inner coil temperature | ✓ |

### Per-Zone Sensors

Repeated for each configured zone (Zone 1, Zone 2).

| Entity | Unit | Description | Diagnostic |
|--------|------|-------------|:----------:|
| Zone N Temperature | °C | Current room temperature from the thermostat | |
| Zone N Humidity | % | Current humidity from the thermostat | |
| Zone N Supply Temperature | °C | Supply temperature for zone N | |
| Zone N Calculated Supply Temperature | °C | Calculated supply temperature for zone N | ✓ |
| Zone N Heating Target | °C | Active heating setpoint for zone N | |
| Zone N Cooling Target | °C | Active cooling setpoint for zone N | |
| Zone N Heating Curve | — | Heating curve data for zone N | |
| Zone N Cooling Curve | — | Cooling curve data for zone N | |
| Zone N Valve Position | % | Mixing valve calculated position — 0% means fully mixing (no heat delivered to the zone), 100% means no mixing (full heat to the zone) | ✓ |
| Zone N Signal Strength | dBm | BLE signal strength from zone N thermostat | |
| HP Zone N State | — | Current active state for zone N (Idle / Heating / Cooling) | |

### Power

| Entity | Unit | Description | Enabled |
|--------|------|-------------|:-------:|
| Instant Power Consumption | kW | Total instant electrical power draw | ✓ |
| Instant Power Consumption | W | Same, in watts | |
| DHW Instant Power Consumption | kW | Power draw during DHW heating only | ✓ |
| DHW Instant Power Consumption | W | Same, in watts | |
| H/C Instant Power Consumption | kW | Power draw during heating or cooling only | ✓ |
| H/C Instant Power Consumption | W | Same, in watts | |
| Instant Heat Production | kW | Thermal power output | ✓ |
| Instant Heat Production | W | Same, in watts | |

### Energy

| Entity | Unit | Description | Enabled |
|--------|------|-------------|:-------:|
| Total Electricity Consumption | kWh | Cumulative electrical energy consumed | ✓ |
| Total Electricity Consumption | Wh | Same, in watt-hours | |
| Total Heat Produced | kWh | Cumulative thermal energy produced | ✓ |
| Total Heat Produced | Wh | Same, in watt-hours | |
| Energy Balance | GM | Accumulated degree minutes: the heat pump's internal measure of heating demand. Calculated as the difference between the target supply temperature and the actual supply temperature, multiplied by time. We call it magic number since the heat pump uses this value to decide what to do. | ✓ |

### COP

| Entity | Description |
|--------|-------------|
| Instant COP | Coefficient of Performance calculated from current power values |
| Cumulative COP | COP calculated from cumulative energy values |
| Heatpump Reported COP | COP as reported by the device itself |

### Flow

| Entity | Unit | Description |
|--------|------|-------------|
| Primary Circuit Flow | L/min | Flow rate measured at the outdoor unit. Since the system uses a buffer tank, this reflects the primary circuit flow and may differ from the actual flow in the house heating/cooling circuit. |
| DHW Tank Inlet Flow | L/min | Flow rate at the DHW tank inlet. Not present on all installations. |

### Electrical (Outdoor Unit)

| Entity | Unit | Description | Diagnostic |
|--------|------|-------------|:----------:|
| OU Voltage | V | AC input voltage for the outdoor unit | |
| OU Current | A | AC input current for the outdoor unit | |

### Per-Phase Electrical

| Entity | Unit | Description |
|--------|------|-------------|
| Voltage Phase 0/1/2 | V | Per-phase voltage of the entire system, measured at the service panel by an Energy Transducer (e.g. ET340) |
| Current Phase 0/1/2 | A | Per-phase current, measured at the service panel by an Energy Transducer (e.g. ET340) |

### Outdoor Unit Mechanical

| Entity | Unit | Description | Diagnostic |
|--------|------|-------------|:----------:|
| OU Evaporator Pressure | — | Evaporator refrigerant pressure | ✓ |
| OU Condenser Pressure | — | Condenser refrigerant pressure | ✓ |
| OU Fan 1 Speed | RPM | Outdoor unit fan 1 speed | |
| OU Fan 2 Speed | RPM | Outdoor unit fan 2 speed. If 12kw model | |
| OU Compressor Speed | Hz | Compressor running frequency | ✓ |
| OU Compressor Frequency Limit | Hz | Maximum allowed compressor frequency | ✓ |
| OU Compressor Need Percent | % | Calculated compressor demand | ✓ |
| OU Compressor Limit Percent | % | Calculated compressor limit | ✓ |
| Electronic Expansion Valve Step | — | Opening position of the Electronic Expansion Valve, expressed in steps. The EEV controls the flow of refrigerant into the evaporator; a higher step count means more refrigerant flow. The heat pump adjusts this continuously to regulate refrigerant pressure and optimise efficiency. | ✓ |

### Status & Diagnostics

| Entity | Description | Diagnostic |
|--------|-------------|:----------:|
| HP Active State | Current operating state: Idle, Heating, Cooling, DHW, Anti-Legionella, Defrosting | |
| Operating Status | Device operating mode: Standby, Auto, User Specific | ✓ |
| LED Pattern | Current pattern displayed on the Light Cue on the device | |
| BLE Signal Strength | RSSI of the Bluetooth connection to the heat pump | |
| Software Version | Connectivity manager firmware version | ✓ |
| Outdoor Software Version | Outdoor unit firmware version | ✓ |
| Platform Version | Linux build ID of the device | ✓ |
