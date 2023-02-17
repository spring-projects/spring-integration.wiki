- [Removal of MQTT `ConsumerStopAction`](#removal-of-mqtt-consumerstopaction)

## Removal of MQTT `ConsumerStopAction`

Previously deprecated `org.springframework.integration.mqtt.core.ConsumerStopAction` and its functionality has been removed in favor of existing `org.eclipse.paho.client.mqttv3.ConnectionOptions.cleanSession` option.