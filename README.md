# Sensor Centre Global Broker

A WIS2 Sensor Centre that monitors Global Brokers. It connects to several Global Brokers at the same time, subscribes to the same topic(s) on each of them, compares what they deliver and publishes the result as Prometheus metrics.

The metrics follow the [WIS2 metric hierarchy](https://github.com/wmo-im/wis2-metric-hierarchy/blob/main/metrics/scgb.csv).

The application is a [Node-RED](https://nodered.org) flow packaged as a Docker image. It is configured only through environment variables: neither the repository nor the image contains the identity of the Sensor Centre operating it.

## How it works

1. The container connects to each configured Global Broker and subscribes to `MQTT_GB_TOPIC`.
2. Every message is counted, per Global Broker.
3. A fraction of the messages (`SAMPLE`) is selected using a hash of the message `id`. The same messages are therefore selected on all Global Brokers.
4. For each selected message, Redis records which Global Brokers delivered it within `TIMEOUT` seconds of its first reception.
5. The message metrics are updated every 30 seconds. After a start, counting begins at the first update, so messages received in the first 30 seconds may be ignored.

## Quick start

Requirements: Docker with the Compose plugin, and network access to the Global Brokers.

**1.** In an empty directory, create a `.env` file with the values specific to your centre:

```ini
SENSOR_CENTRE_ID=<your-sensor-centre-id>
MQTT_GB_USERNAME=<username>
MQTT_GB_PASSWORD='<password>'
```

**2.** Next to it, create `docker-compose.yml`:

```yaml
services:
  scgb:
    image: golfvert/scgb:2026.12.3
    restart: unless-stopped
    depends_on:
      - redis
    ports:
      - "127.0.0.1:1880:1880"
    environment:
      # Sensor Centre (values come from .env)
      SENSOR_CENTRE_ID: ${SENSOR_CENTRE_ID:?must be set in .env}
      MQTT_GB_USERNAME: ${MQTT_GB_USERNAME:?must be set in .env}
      MQTT_GB_PASSWORD: ${MQTT_GB_PASSWORD:?must be set in .env}

      # Measurement
      MQTT_GB_TOPIC: "origin/a/wis2/#,cache/a/wis2/#,monitor/a/wis2/#"
      MQTT_GB_QOS: "0"
      SAMPLE: "0.01"
      TIMEOUT: "60"
      REDIS_URL: "redis://redis:6379/0"

      # Global Brokers
      GB_1_ID: "aa-example-global-broker"
      MQTT_GB_1_BROKER: "mqtts://gb1.example.org:8883"
      MQTT_GB_1_BROKERVERSION: "5"

      GB_2_ID: "bb-example-global-broker"
      MQTT_GB_2_BROKER: "wss://gb2.example.org:443/mqtt"
      MQTT_GB_2_BROKERVERSION: "4"

  redis:
    image: redis:7-alpine
    restart: unless-stopped
    command: ["redis-server", "--save", "", "--appendonly", "no"]
```

Replace the Global Broker entries with the real ones, and choose the image version from [Docker Hub](https://hub.docker.com/r/golfvert/scgb/tags).

**3.** Start it and check the metrics:

```sh
docker compose up -d
docker compose logs -f scgb
curl http://localhost:1880/metrics
```

## Configuration

### Sensor Centre and measurement

| Variable | Required | Description |
| --- | --- | --- |
| `SENSOR_CENTRE_ID` | yes | Centre identifier of your Sensor Centre. Used as the `report_by` label of all metrics and as the prefix of the MQTT client id (a random number is appended). |
| `MQTT_GB_TOPIC` | yes | Topic to subscribe to on all Global Brokers. Separate several topics with commas. The value is used unchanged as the `topic` label. See the compliance note below. |
| `MQTT_GB_QOS` | no | QoS of the subscriptions: `0`, `1` or `2`. Default: `0`. |
| `SAMPLE` | yes | Fraction of the messages to compare between Global Brokers, from `0` to `1`. `0.01` is 1 %. |
| `TIMEOUT` | yes | Time, in whole seconds, given to the Global Brokers to deliver a message after its first reception. Later deliveries are not counted in the sample. Keep it well below 7200, as first receptions are remembered for two hours. |
| `REDIS_URL` | yes | Redis connection URL. See [Redis](#redis). |

> [!IMPORTANT]
> To be compliant with the WIS2 Guide, the Sensor Centre Global Broker must subscribe to the `origin`, `cache` and `monitor` topics:
>
> ```yaml
> MQTT_GB_TOPIC: "origin/a/wis2/#,cache/a/wis2/#,monitor/a/wis2/#"
> ```

### Global Brokers

Up to 10 Global Brokers can be declared. Replace `<n>` with a number from `1` to `10`, starting at 1 and without gaps. A Global Broker is enabled when its `MQTT_GB_<n>_BROKER` is set; omit the variables of those you do not use.

| Variable | Required | Description |
| --- | --- | --- |
| `GB_<n>_ID` | yes | Centre identifier of the Global Broker, used as the `centre_id` label. It **must** end with `-global-broker`, otherwise the sampled messages are not counted. |
| `MQTT_GB_<n>_BROKER` | yes | Full URL of the broker, including the port: `mqtt://`, `mqtts://`, `ws://` or `wss://`. TLS is enabled for `mqtts` and `wss`. |
| `MQTT_GB_<n>_BROKERVERSION` | no | MQTT protocol version: `4` for MQTT 3.1.1, `5` for MQTT 5. Default: `4`. |
| `MQTT_GB_USERNAME` | yes | Username, shared by all Global Brokers. |
| `MQTT_GB_PASSWORD` | yes | Password, shared by all Global Brokers. |

### Optional runtime settings

| Variable | Default | Description |
| --- | --- | --- |
| `PORT` | `1880` | HTTP port inside the container. Adapt `ports` if you change it. |
| `PROMETHEUS_METRICS_PATH` | `/metrics` | Path of the metrics endpoint. |
| `PROMETHEUS_COLLECT_DEFAULT_METRICS` | not set | Set to any value to also expose the metrics of the Node.js process. |

### Redis

- Use a dedicated instance and database `0`: the application listens to the key expiry events of that database only.
- At startup, the application runs `CONFIG SET notify-keyspace-events KEx`. If your Redis service forbids `CONFIG`, set this option on the server.
- The data is short-lived, so persistence is not needed.

### Volumes

No volume is required. Do not mount an empty directory on `/data`: it would hide the flow and the settings included in the image.

## Metrics

| Metric | Type | Labels | Description |
| --- | --- | --- | --- |
| `wmo_wis2_scgb_all_messages_received_total` | counter | `centre_id`, `topic`, `report_by` | All messages received from the Global Broker. |
| `wmo_wis2_scgb_messages_received_total` | counter | `centre_id`, `topic`, `report_by` | Sampled messages received from the Global Broker within `TIMEOUT`. |
| `wmo_wis2_scgb_last_message_timestamp_seconds` | gauge | `centre_id`, `topic`, `report_by` | Time of the last message received, with a precision of about 30 seconds. |
| `wmo_wis2_scgb_connected_flag` | gauge | `centre_id`, `report_by` | `1` if connected to the Global Broker, `0` otherwise. |

`centre_id` is the monitored Global Broker, `report_by` is your Sensor Centre.

Prometheus scrape configuration, for a Prometheus container on the same Docker network:

```yaml
scrape_configs:
  - job_name: scgb
    static_configs:
      - targets: ["scgb:1880"]
```

## Security

- **The Node-RED editor is available on `/admin` without authentication.** Anyone who can reach the port can change the flow and read the credentials. Keep the port on `127.0.0.1` or on a private network, and expose only `/metrics` through a reverse proxy.
- Keep the identity of your centre and its credentials in `.env`. This file is ignored by git in this repository; do not commit it or paste its content in issues.
- When you edit the flow in Node-RED, always refer to environment variables. Check `git diff` for real centre identifiers, broker addresses or credentials before committing `flows.json`.

## Building the image

```sh
docker build -t scgb:local .
```

Then use `image: scgb:local` in `docker-compose.yml`.

Published images are built for `linux/amd64` and `linux/arm64` by GitHub Actions whenever a change to the `image:tag` file is pushed. That file contains the image name and version, as `scgb:YYYY.M.patch`.

The "CI / CD" tab of the flow can update this file from a development Node-RED instance. Only this tab uses `NODE_RED_CONTAINER_NAME` (image name) and `NODE_RED_CONTAINER_DIRECTORY` (directory containing `image:tag`); they are not needed in operation.

## License

[Apache License 2.0](LICENSE)
