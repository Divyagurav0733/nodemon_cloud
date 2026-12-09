# Nodemon: Real-Time Asset Tracking and Theft Prevention System

Nodemon tracks college IT assets (laptops, monitors, routers) across department zones using low-cost BLE tags and ESP32 gateways. It flags suspicious movement, sends alerts and shows live status on a web dashboard.

A joint Cloud Computing Lab and IoT Lab project
**Divya Gurav** and **Arpita Gawade**, built on Microsoft Azure.

## Features
- Zone-level tracking with entry and exit detection
- Tamper detection using a push button on the tag
- Alerts for unauthorised exits, off-hours movement, silent assets and offline gateways
- Authorised checkouts, so approved exits don't raise an exit alert
- Email alerts, plus SMS if configured, through Azure Communication Services
- Dashboard with zone status, recent activity, alert history and per-asset history
- Offline buffering on the gateway (up to 30 events)

## Architecture
```
+------------------+
|     BLE Tags     |
+------------------+
         |  Bluetooth Low Energy
         v
+------------------+
|  ESP32 Gateways  |
+------------------+
         |  MQTT over TLS
         v
+------------------+
|  Azure IoT Hub   |
+------------------+
         |
         v
+------------------+       +--------------------------------+
| Azure Functions  | ----> | Azure Communication Services   |
+------------------+       | (email / SMS alerts)           |
         |                 +--------------------------------+
         v
+------------------+
|    PostgreSQL    |
+------------------+
         ^
         |  queries
+------------------+
| Static Web Apps  |
|       API        |
+------------------+
         ^
         |  HTTP requests
+------------------+
| React Dashboard  |
+------------------+
```

## Tech stack
| Layer | Technology |
|---|---|
| Hardware and firmware | ESP32, Arduino, NimBLE, PubSubClient, ArduinoJson |
| Ingestion | Azure IoT Hub (MQTT over TLS) |
| Processing | Azure Functions (Node.js) |
| Database | Azure Database for PostgreSQL |
| Dashboard | React, Vite, Azure Static Web Apps |
| Infrastructure and deployment | Terraform, GitHub Actions |

## Project structure
```
dashboard/          React dashboard, api/ functions, Static Web Apps config
function-app/       IoT Hub processor, monitor timer, alerts, rule tests
gateway-firmware/   ESP32 gateway sketch
tag-firmware/       ESP32 tag sketch
db/                 Database extension script
terraform/          Azure infrastructure and device creation scripts
tools/              Fake gateway (send.mjs) and load test (load-sim.mjs)
docs/               Demo script and project report
.github/workflows/  Dashboard deployment
```

## How it works
1. A tag wakes about every 10 seconds (or on a button press), advertises, then sleeps.
2. The gateway ignores signals weaker than -80 dBm. Two consecutive sightings mean **entry**; 30 seconds unseen means **exit**.
3. The gateway publishes events, and a heartbeat every 2 minutes.
4. `processTelemetry` stores events, applies the rules and sends alerts.
5. `monitor` runs every 2 minutes to find offline gateways and silent assets.

| Condition | Asset status |
|---|---|
| Tamper button triggered | Alert |
| Exit without a valid checkout | Missing |
| Entry or exit outside business hours (authorised exits excluded) | Alert |
| Asset not reported for 15 minutes | Missing |
| Gateway silent for 6 minutes | Gateway marked offline |

Identical alerts are suppressed for 5 minutes.

## API
| Endpoint | Returns |
|---|---|
| `GET /api/zones` | Zones, gateway status and assets |
| `GET /api/events` | Recent events |
| `GET /api/alerts` | Anomaly events |
| `GET /api/assets/{id}/events` | One asset's history |
| `GET /api/health` | Database health check |

## Getting started

### Quick preview with sample data
Needs Node.js.
```bash
cd dashboard
npm install
```
Create `dashboard/.env.local` containing `VITE_USE_MOCK=true`, then run `npm run dev`.

### Full setup
Needs an Azure subscription, Azure CLI, Azure Functions Core Tools, Terraform 1.6+, `psql` and the Arduino IDE.

1. **Infrastructure:** in `terraform/`, copy `terraform.tfvars.example` to `terraform.tfvars`, fill it in, then run `terraform init` and `terraform apply`.
2. **Devices:** run `create-devices.sh <hub-name>` or use `create-devices.ps1`.
3. **Database:** the base tables (`zones`, `assets`, `events`, `authorized_checkouts`) must already exist; their script is not in this repository. Then run `db/002_extensions.sql`.
4. **Function app:** `cd function-app && npm install && npm test`, then `func azure functionapp publish <name>`.
5. **Dashboard:** push to `main`. The GitHub workflow needs the `AZURE_STATIC_WEB_APPS_API_TOKEN` secret.
6. **Gateways:** create `secrets.h` beside the sketch with `WIFI_SSID`, `WIFI_PASS`, `IOTHUB_HOST`, `DEVICE_ID`, `DEVICE_KEY`, `ZONE_ID` and optionally `IOTHUB_ROOT_CA`. Use NimBLE-Arduino 1.4.x.
7. **Tags:** set `TAG_ID` to match `assets.tag_id`. Connect the button between GPIO33 and GND.

### Local dashboard with real data
Set `VITE_USE_MOCK=false`, provide `DATABASE_URL` to the API, and run:
```bash
cd dashboard/api && npm install && func start --port 7072
```
Run `npm run dev` from `dashboard/` in a second terminal.

## Configuration
| Setting | Default / purpose |
|---|---|
| `DATABASE_URL` | PostgreSQL connection |
| `IOTHUB_CONNECTION`, `IOTHUB_EVENTHUB_NAME` | IoT Hub event source |
| `OFFHOURS_ENABLED` | `true` |
| `BUSINESS_TZ` | `Asia/Kolkata` |
| `BUSINESS_START_HOUR`, `BUSINESS_END_HOUR` | `8`, `18` |
| `BUSINESS_DAYS` | Monday to Saturday |
| `GATEWAY_OFFLINE_MINUTES`, `ASSET_SILENT_MINUTES` | `6`, `15` |
| `ACS_CONNECTION_STRING`, `ALERT_FROM`, `ALERT_TO` | Email alerts |
| `ACS_SMS_FROM`, `ALERT_SMS_TO` | SMS alerts |

## Testing without hardware
In `tools/`, run `npm install`, set `DEVICE_CS` to a device connection string, then:
```bash
node send.mjs exit 1
node send.mjs tamper 3
```
For load testing, see the instructions at the top of `load-sim.mjs`. See [docs/DEMO.md](docs/DEMO.md) and [docs/REPORT.md](docs/REPORT.md) for more.

## Limitations
- BLE signal strength is noisy and needs on-site tuning.
- The free IoT Hub tier allows 8,000 messages per day.
- The dashboard API is read-only and has no authentication.
- There is no accelerometer; the motion flag follows the tamper button.
- The gateway skips server certificate validation unless `IOTHUB_ROOT_CA` is set.

## Security
Never commit passwords, device keys, `secrets.h` or `terraform.tfvars`. Rotate any key that has been exposed.

## Future scope
- User login and role-based access
- Dashboard screens to manage assets and approve checkouts
- Accelerometer for true motion detection
- More precise indoor location using multiple gateways
- Mobile app with push notifications
- Reports and analytics on asset movement
- Use in offices, hospitals, warehouses and data centres
