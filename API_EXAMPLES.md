# API examples

Health:
```http
GET /health
```

MT4 heartbeat:
```http
POST /v1/mt4/heartbeat
X-AstraTrade-Key: YOUR_SECRET
Content-Type: application/json

{"terminal":"MT4","ea_version":"0.1.0","account_mode":"demo","connected":true}
```

Demo account telemetry:
```http
POST /v1/mt4/account
X-AstraTrade-Key: YOUR_SECRET
Content-Type: application/json

{"account_mode":"demo","balance":750.00,"equity":750.00,"currency":"GBP"}
```
