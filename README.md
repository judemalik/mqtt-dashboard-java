# mqtt-home

**Java-based MQTT Dashboard Application** that stores and syncs dashboard configuration directly via MQTT topics. This enables easy sharing of your dashboard setup across devices, family members, or friends without the hassle of manual configuration.

All configuration data is stored in the MQTT topic named `"workspace"`, making it simple to backup, restore, or share your dashboard state.

Originally developed for personal use, this project is now open source and actively maintained. Your feedback and contributions are highly welcome!

---

## Features

* Multiple widget types supported:

  * Section
  * Text display
  * Switch (toggle)
  * Graph for data visualization
  * Dropdown menus
  * Color picker
  * Button groups
* Configuration is fully stored in MQTT topics, no external storage needed
* Secure TLS connection support with CA certificates and client certificate authentication
* Dark mode friendly UI for comfortable night-time use
* Lightweight, free, and open-source—no ads, no hidden fees

---

## Prerequisites

Before running the application, ensure you have the following:

* **Java Runtime Environment (JRE) 11 or higher**
* Access to an **MQTT broker** such as [Eclipse Mosquitto](https://mosquitto.org/) or [HiveMQ](https://www.hivemq.com/)
* MQTT client library for Java (e.g., [Eclipse Paho MQTT Java Client](https://www.eclipse.org/paho/index.php?page=clients/java/index.php)) included in your build

---

## Installation

### Clone the repository

```bash
git clone https://github.com/yourusername/mqtt-home.git
cd mqtt-home
```

### Build the project

Depending on your build system:

* **Using Maven**:

```bash
mvn clean install
```

* **Using Gradle**:

```bash
gradle build
```

This will generate the runnable JAR file inside the `target/` (Maven) or `build/libs/` (Gradle) directory.

---

## Configuration

### MQTT Broker Settings

Before running the app, configure your MQTT connection details in the `config.properties` (or your preferred config file):

```properties
mqtt.broker.url=tcp://broker.hivemq.com:1883
mqtt.client.id=mqtt-home-client
mqtt.topic.workspace=workspace
mqtt.tls.enabled=false
mqtt.tls.ca.cert.path=path/to/ca.crt
mqtt.tls.client.cert.path=path/to/client.crt
mqtt.tls.client.key.path=path/to/client.key
```

* Replace the broker URL with your MQTT broker endpoint.
* Set `mqtt.tls.enabled` to `true` if you want to enable secure communication with TLS certificates.
* Provide appropriate paths to TLS certificate files if TLS is enabled.

---

## Usage

### Run the Application

Run the generated JAR file with:

```bash
java -jar mqtt-home.jar
```

The app will connect to your MQTT broker using the configured parameters, then load and sync dashboard configuration from the `"workspace"` topic.

### Dashboard Synchronization

* Any changes made in the dashboard configuration within the app will be published to the MQTT `"workspace"` topic.
* Other users or devices subscribed to the same topic will automatically receive updates and sync their dashboards.

### Widgets Overview

* **Section:** Organize your dashboard into sections.
* **Text:** Display static or dynamic text messages.
* **Switch:** Toggle switches to control devices or settings.
* **Graph:** Plot real-time data streams.
* **Dropdown:** Select options from a list.
* **Color picker:** Choose and send colors.
* **Button group:** Group buttons for quick actions.

---

## Contributing

Contributions are welcome! Please follow these steps:

1. Fork the repository
2. Create your feature branch (`git checkout -b feature/your-feature`)
3. Commit your changes (`git commit -m 'Add some feature'`)
4. Push to the branch (`git push origin feature/your-feature`)
5. Open a Pull Request

Please ensure your code follows the existing style and includes tests for new features.
