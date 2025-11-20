## Heating/Cooling curves graph
> [!WARNING]
> Requires external component [plotly-graph-card](https://github.com/dbuezas/lovelace-plotly-graph-card). You can install it in HACS by [clicking here](https://my.home-assistant.io/redirect/hacs_repository/?owner=dbuezas&repository=lovelace-plotly-graph-card&category=integration).

To display the heating/cooling curves you can use the following graph. Replace `HEATING_CURVE_SENSOR` and `OUTDOOR_TEMPERATURE_SENSOR` accordingly.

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
  - entity: sensor.ah_224_ou_supply_temperature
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