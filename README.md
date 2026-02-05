# 🚀 Working with Kong Plugins and Customization

This repository contains a hands-on lab for practicing:

- Running Kong Gateway in DB-less (declarative) mode
- Sending traffic through Kong
- Observing Kong logs in real time
- Understanding how requests flow through the gateway

Everything runs using **Docker Compose** and **Kong in DB-less mode**.

## 📁 Prerequisites

Make sure you have installed:

- Docker
- Docker Compose
- Git

---

You can verify your Docker installation with:
```bash
docker --version

docker compose version
```

## ✅ Getting Started
### 1.Create a Docker Network

Create a dedicated network for Kong:
```bash
docker network create kong-net
```

To check existing Docker networks, run:
```bash
docker network ls
```

You should see kong-net listed.

---

### 2.Start Kong Gateway

Start all services using Docker Compose:
```bash
docker compose up -d
```

Test the backend directly (bypass Kong)
```bash
curl http://localhost:3000/v1/hello
```
Expected response:
```
{"version":"v1","message":"Hello from Backend V1","request_id":"n/a"}
```

Call Through Kong Gateway (Rate Limiting):
This route is protected by the **rate-limiting** plugin
- Limit: **5 requests / second**
- Policy: **local**

```bash
for i in {1..10}; do curl -i http://localhost:8000/api/v1/hello; done
```
You should get
```
200
200
200
200
200
429
429
429
429
429
```
Expected: you should see some 429 responses

---
## 🧹 3.Cleanup (Stop and Remove Containers)

When you are done, you can stop and remove all running containers:
```bash
docker compose down
```

If you also want to remove the custom network:
```bash
docker network rm kong-net
```

---
## 📚 References
- DB-less mode (declarative config):
https://developer.konghq.com/gateway/db-less-mode/#set-up-kong-gateway-in-db-less-mode

- Kong entities (Plugin / Consumer):
https://developer.konghq.com/gateway/entities/plugin/
https://developer.konghq.com/gateway/entities/consumer/

- Key Authentication (examples + how-to):
https://developer.konghq.com/plugins/key-auth/examples/enable-key-auth/
https://developer.konghq.com/how-to/enable-key-authentication-on-a-service-with-kong-gateway/#enable-the-key-authentication-plugin-on-the-service

- Other useful plugins:
Rate Limiting: https://developer.konghq.com/plugins/rate-limiting/

- File Log: https://developer.konghq.com/plugins/file-log/