# Energy monitoring over LoRa

**ESP32 · LoRa · ThingSpeak · GSM**

How can several measurement points share one monitoring dashboard? This prototype splits the work between distributed ESP32 sensor nodes and a central receiver. LoRa carries readings to the receiver, which processes them for cloud visualization and alerts.

## From sensor to dashboard

```mermaid
flowchart LR
  A[Sensor nodes] -->|LoRa| B[Central receiver]
  B --> C[ThingSpeak dashboard]
  B --> D[GSM alerts]
```

| Stage | Responsibility |
| --- | --- |
| Measure | ESP32 nodes collect readings at each monitoring point. |
| Transmit | LoRa carries measurements between the nodes and receiver. |
| Process | The receiver handles incoming readings. The system uses SPI and UART for peripheral communication. |
| Monitor | ThingSpeak displays the readings over time. GSM provides an alert channel. |

## Project files

[Browse the original project folder](./github%20uplode/)

## Validation checklist

- Compare a sensor reading with a reference measurement.
- Match the transmitted value against the receiver output and dashboard entry.
- Test alert delivery and observe what happens when a node goes offline.

Range, accuracy and alert latency still need documented measurements before they can be quoted as performance figures.
