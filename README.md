# IoT Sensor Dashboard

## Week 1 – MQTT Basics

### Project Overview

The IoT Sensor Dashboard is a project designed to understand IoT communication using the MQTT protocol.

During Week 1, MQTTX Web and a public MQTT broker were used to understand publish-subscribe communication.

### Technologies Used

- MQTT Protocol
- MQTTX Web
- EMQX Public MQTT Broker
- GitHub

### 1. MQTT Architecture

MQTT follows a publish-subscribe communication model.

**Publisher → MQTT Broker → Subscriber**

- Publisher: Sends sensor data.
- Broker: Receives and forwards messages.
- Subscriber: Receives messages from subscribed topics.

### 2. MQTT Concepts

**MQTT:** A lightweight messaging protocol used in IoT applications.

**Broker:** A central server that manages MQTT messages.

**Topic:** A communication channel used to organize messages.

**QoS:** Quality of Service defines message delivery reliability.

### 3. Broker Configuration

| Parameter | Value |
|---|---|
| Broker | broker.emqx.io |
| Protocol | Secure WebSocket |
| Port | 8084 |
| Path | /mqtt |
| Client | MQTTX Web |

### 4. MQTT Topic Structure

The following topics were designed for the IoT Sensor Dashboard.

| Sensor | Topic |
|---|---|
| Temperature | altrion/praveen/iot-dashboard/temp |
| Humidity | altrion/praveen/iot-dashboard/humidity |
| Light | altrion/praveen/iot-dashboard/light |

### 5. Practical Implementation

Three sensor messages were published using MQTTX Web.

**Temperature Sensor**

```json
{
  "sensor": "temperature",
  "value": 29.5,
  "unit": "C"
}
```

**Humidity Sensor**

```json
{
  "sensor": "humidity",
  "value": 65,
  "unit": "%"
}
```

**Light Sensor**

```json
{
  "sensor": "light",
  "value": 450,
  "unit": "lux"
}
```

All three messages were successfully published and received through their respective subscriptions.

### 6. QoS Levels

- QoS 0 – At most once.
- QoS 1 – At least once.
- QoS 2 – Exactly once.

QoS 0 was used during the initial experiments.

### 7. Wildcard Subscription

A wildcard subscription was tested using:

`altrion/praveen/iot-dashboard/#`

The `#` wildcard allows a subscriber to receive messages from multiple nested topics under the specified topic prefix.

### 8. Results

Successfully established MQTT communication using MQTTX Web and a public MQTT broker.

Tested temperature, humidity and light sensor messages using the publish-subscribe model.

### 9. Screenshots

The following screenshots demonstrate the MQTT publish-subscribe experiments.

**Temperature Sensor**

![Temperature MQTT Test](screenshots/01-temperature-publish-receive.png)

**Humidity Sensor**

![Humidity MQTT Test](screenshots/02-humidity-publish-receive.png)

**Light Sensor**

![Light MQTT Test](screenshots/03-light-publish-receive.png)

### 10. Future Work

- Week 2: Device publishes sensor readings.
- Week 3: Develop the IoT dashboard and device control.
- Week 4: Implement security and prepare the final demonstration.
