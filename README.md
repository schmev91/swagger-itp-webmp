# ITP-WebMP API Documentation

Complete OpenAPI 3.0.0 specification for the ITP-WebMP (Intelligent Transportation Platform - Web Management Platform) fleet management API.

## API Summary

| Metric | Count |
|--------|-------|
| **API Endpoints** | 24 |
| **API Groups/Categories** | 7 |
| **Data Schemas** | 46 |
| **Specification Lines** | 1,871 |
| **API Version** | 1.5 |

## 🚀 Get Started

Run locally with Python:
```bash
cd /root/harbor/swagger-itp-webmp
python3 -m http.server
```

Then visit:
- **Home:** http://localhost:8000/docs/
- **Swagger UI:** http://localhost:8000/docs/swagger.html
- **ReDoc:** http://localhost:8000/docs/redoc.html

## 📋 Project Structure

```
swagger-itp-webmp/
├── openapi.yml              # Full OpenAPI specification (1,871 lines)
├── docs/
│   ├── index.html           # Landing page with navigation
│   ├── swagger.html         # Swagger UI interactive viewer
│   ├── redoc.html           # ReDoc responsive viewer
│   └── GITHUB_PAGES_SETUP.md # Setup & troubleshooting guide
└── README.md                # This file
```

## 🔐 API Features

- **OAuth 2.0** Authentication (2-legged, password grant flow)
- **27 Functional Chapters** organized into 7 API categories
- **24 REST Endpoints** with full request/response schemas
- **46 Data Models** with comprehensive property definitions
- **Japanese Geodetic System** coordinate support
- **HTTPS Only** for secure communications
- **Rate Limiting** protection (HTTP 429)

## 📊 API Overview

### API Categories

1. **Authentication** (1 endpoint)
   - OAuth 2.0 token exchange

2. **Master Data** (2 endpoints)
   - Office information lookup
   - Driver information queries

3. **Vehicle Status & Dynamics** (5 endpoints)
   - Real-time GPS/telemetry
   - Vehicle status tracking
   - Sensor data collection
   - Batch vehicle queries

4. **Operational Logs & Reports** (4 endpoints)
   - Daily operational reports
   - Violation tracking
   - Movement history

5. **Specialized Data Tracking** (4 endpoints)
   - Sensor data export (CSV/JSON)
   - Video clip retrieval
   - Trajectory trace analysis

6. **Safety & Performance** (4 endpoints)
   - Driver safety rankings
   - Safety score distribution
   - Expense tracking

7. **System Settings & Utilities** (4 endpoints)
   - System configuration
   - Message delivery management
   - CSV export operations

## 🔍 Key Specifications

| Property | Value |
|----------|-------|
| **Base URL** | `https://api-service.transtron.fujitsu.com/` |
| **API Version** | 1.5 |
| **OpenAPI Version** | 3.0.0 |
| **Content-Type** | `application/json` |
| **Authentication** | OAuth 2.0 (password grant) |
| **Coordinates** | Japanese Geodetic System (DMS format) |
| **Distance Units** | 10m increments |

## 📖 Usage Examples

### 1. Get API Token
```bash
curl -X POST https://api-service.transtron.fujitsu.com/oauth2/token \
  -H "Content-Type: application/x-www-form-urlencoded" \
  -d "grant_type=password&username=USER&password=PASS&client_id=CLIENT_ID&client_secret=CLIENT_SECRET"
```

### 2. Query Vehicle List
```bash
curl -X POST https://api-service.transtron.fujitsu.com/openapi/v1/dynamic/vehiclelist \
  -H "Authorization: Bearer {ACCESS_TOKEN}" \
  -H "Content-Type: application/json" \
  -d '{"cond_driver_id": "DRV001"}'
```

### 3. Get Real-time Vehicle Status
```bash
curl -X GET "https://api-service.transtron.fujitsu.com/openapi/v1/dynamic/status?vehicle_code=VEH001" \
  -H "Authorization: Bearer {ACCESS_TOKEN}"
```

## 🛠️ Development

### Local Testing

To validate your OpenAPI specification locally:

```bash
# Using Python
python3 -c "import yaml; yaml.safe_load(open('openapi.yml'))"

# Using Node.js
npx swagger-cli validate openapi.yml
```

### Updating the Specification

1. Edit `openapi.yml`
2. Push changes to GitHub
3. Documentation auto-updates within seconds

## 📚 Documentation Files

- **[GITHUB_PAGES_SETUP.md](docs/GITHUB_PAGES_SETUP.md)** - Complete setup and troubleshooting guide
- **[openapi.yml](openapi.yml)** - Full OpenAPI specification
- **[docs/index.html](docs/index.html)** - Landing page with navigation
- **[docs/swagger.html](docs/swagger.html)** - Swagger UI viewer
- **[docs/redoc.html](docs/redoc.html)** - ReDoc viewer

## 🔗 Related Resources

- [OpenAPI Specification 3.0.0](https://spec.openapis.org/oas/v3.0.3)
- [Swagger UI Documentation](https://swagger.io/tools/swagger-ui/)
- [ReDoc Documentation](https://redoc.ly/)
- [GitHub Pages Documentation](https://docs.github.com/en/pages)

## 📝 License

This OpenAPI specification and documentation are part of the ITP-WebMP project.

## ❓ Support

For questions or issues with the API documentation:

1. Check the [GITHUB_PAGES_SETUP.md](docs/GITHUB_PAGES_SETUP.md) troubleshooting section
2. Review the API endpoints in Swagger UI or ReDoc
3. Contact the API development team

---

**Last Updated:** 2024  
**API Version:** 1.5  
**Specification Lines:** 1,871  
**Total Endpoints:** 24  
**Total Schemas:** 46
