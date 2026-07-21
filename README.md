# Public Transit Fleet Monitoring

Fog and Edge Computing assignment — **Sumalatha Kambhampati** (X25156420).

A multi-tier transit fleet monitoring system:

- **Sensors** — Java simulators for engine temperature, brake-pad wear, passenger count, fuel level, and GPS speed
- **Fog gateway** — lock-free edge intake, window aggregation, depot alerts, SQS relay
- **Cloud backend** — SQS → Lambda processor → DynamoDB; dashboard API + static UI
- **Infra** — Docker Compose + LocalStack for local end-to-end runs; AWS notes in `readme.txt`

## Quick start (local)

```bash
# Prerequisites: Docker, Java 17, Maven 3.9+
cd infra
docker compose up --build
```

See `readme.txt` for full build, test, configuration, and AWS deployment steps.

## Author

- **Name:** Sumalatha Kambhampati  
- **Student ID:** X25156420  
- **Email:** sumalathakambhampati2004@gmail.com  
