# 🛠️ Useful Dashboard Components

A collection of community-contributed cards and graphs to get the most out of your AiraHome data in Home Assistant.

---

## 📈 Heating/Cooling Curves Graph

> [!WARNING]
> Requires the external card [plotly-graph-card](https://github.com/dbuezas/lovelace-plotly-graph-card). Install it via HACS by [clicking here](https://my.home-assistant.io/redirect/hacs_repository/?owner=dbuezas&repository=lovelace-plotly-graph-card&category=integration).

Displays the heating or cooling curve for a zone, plotting the calculated supply temperature against the outdoor ambient temperature. Also shows the current actual supply temperature as a live data point for comparison.

Replace `HEATING_CURVE_SENSOR`, `OUTDOOR_TEMPERATURE_SENSOR`, and `OU_SUPPLY_SENSOR` with your actual sensor names. You can find the expected sensor IDs in [Features & Entities](https://github.com/Invy55/ha-airahome/wiki/Features-and-Entities).

```yaml
type: custom:plotly-graph
title: Zone 1 Heating Curve
layout:
  margin:
    t: 20
    l: 60
    r: 30
    b: 70
  xaxis:
    title: Ambient °C
    autorange: true
  yaxis:
    title: Supply °C
    autorange: true
  legend:
    x: 1
    xanchor: right
    "y": 1
  hovermode: closest
config:
  modeBarButtonsToRemove:
    - lasso2d
    - select2d
entities:
  - entity: ""
    x: |
      $ex hass.states['sensor.HEATING_CURVE_SENSOR'].attributes.ambient
    "y": |
      $ex hass.states['sensor.HEATING_CURVE_SENSOR'].attributes.supply
    showlegend: false
    hovertemplate: "%{x}, %{y:.1f}"
  - entity: ""
    x: |
      $ex [ hass.states['sensor.OUTDOOR_TEMPERATURE_SENSOR'].state ]
    "y": |
      $ex [ hass.states['sensor.HEATING_CURVE_SENSOR'].state ]
    hovertemplate: "%{x}, %{y:.1f}"
    name: Calculated Supply
    marker:
      symbol: o
      size: 10
  - entity: ""
    x: |
      $ex [ hass.states['sensor.OUTDOOR_TEMPERATURE_SENSOR'].state ]
    "y": |
      $ex [ hass.states['sensor.OU_SUPPLY_SENSOR'].state ]
    hovertemplate: "%{x}, %{y:.1f}"
    name: Current Supply
    showlegend: true
raw_plotly_config: true
ha_theme: true
```

*Thanks to @jam3sward and @pavlick*
