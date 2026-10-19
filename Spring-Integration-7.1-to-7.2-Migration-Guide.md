
## Paho-based MQTT support

The `spring-integration-mqtt` module and its types are deprecated for removal in Spring Integration 7.2.
Use the `spring-integration-mqtt-client` module, which is based on the HiveMQ MQTT client, for new MQTT integrations.

When migrating an existing integration, replace the `org.springframework.integration:spring-integration-mqtt` dependency with `org.springframework.integration:spring-integration-mqtt-client`.
Update the Spring Integration MQTT components to use the `org.springframework.integration.mqtt.client` packages and adapt client configuration to the HiveMQ API.
For example, the new module provides `Mqtt3ClientManager` and `Mqtt5ClientManager` instead of `Mqttv3ClientManager` and `Mqttv5ClientManager`.
It also provies `Mqtt3MessageDrivenChannelAdapter` and `Mqtt5MessageDrivenChannelAdapter` for inbound adapters.
Paho connection options and callback implementations need to be adapted to the corresponding HiveMQ APIs.