# BSCI-BTP-POC — Globe Work Order

Proof of concept for Globe Work Order management on SAP BTP ABAP Cloud (RAP), with on-prem S/4 (DS4) integration via OData and RFC.

## Architecture

```
UI5 / Fiori (app/managegwo)
        │  OData V2 via proxy / approuter
        ▼
Cloud ABAP RAP (src/) — ZUI_RAP_MANAGEGWO
        │  RefAppsBackend_DS4_100 destination
        ▼
On-prem S/4 (DS4) — ZUI_RAP_MANAGEWORKORDER_V2
```

## Repository layout

| Path | Purpose |
|------|---------|
| `src/` | ABAP Cloud RAP objects (abapGit) |
| `app/managegwo/` | UI5 Fiori Elements app |
| `app/router/` | Approuter for BTP deployment |
| `mta.yaml` | MTA descriptor connecting UI5 + ABAP backend |

## Connect UI5 dev server to Cloud ABAP backend

### Prerequisites

1. Activate and publish `ZUI_RAP_MANAGEGWO` in your BTP ABAP environment.
2. Create a communication arrangement for the IWSG inbound services (`ZUI_RAP_MANAGEGWO_IWSG`).
3. Note your ABAP instance URL, e.g. `https://<instance>.abap.<region>.hana.ondemand.com`.

### Local development

```bash
cd app/managegwo
npm install
cp default-env.json.example default-env.json
# Edit default-env.json with your BTP ABAP URL and credentials
export BTP_ABAP_URL="https://<instance>.abap.<region>.hana.ondemand.com"
npm run start-local
```

The UI5 dev server (default port 8080) proxies OData calls to your Cloud ABAP backend via `fiori-tools-proxy` in `ui5-local.yaml`.

For destination-based auth during local dev, use `ui5.yaml` with `default-env.json` and run:

```bash
npm start
```

### OData service

- **Service**: `ZUI_RAP_MANAGEGWO`
- **URL**: `/sap/opu/odata/sap/ZUI_RAP_MANAGEGWO/`
- **Entities**: `ZCE_SO_DS4`, `ZCE_DEL_DS4`, `ZCE_HU_DS4`, `ZC_RAP_WORKORDER_H`

## Deploy to BTP Cloud Foundry

1. Create a user-provided service for the ABAP backend:

```bash
cf create-user-provided-service BTP_ABAP_BACKEND \
  -p '{"url":"https://<instance>.abap.<region>.hana.ondemand.com"}'
```

2. Build and deploy:

```bash
mbt build
cf deploy mta_archives/globe-poc-ui5-abap_*.mtar
```

The approuter routes `/sap/*` to the ABAP backend and serves the UI5 app from the HTML5 Application Repository.

## On-prem connectivity (ABAP Cloud → S/4)

Configure in BTP (not in this repo):

1. SAP Cloud Connector to DS4
2. Destination `RefAppsBackend_DS4_100` (referenced in OData/RFC classes)
3. On-prem OData service `ZUI_RAP_MANAGEWORKORDER_V2`

See `src/zcl_consume_onprem_odata.clas.abap` for the OData consumption pattern.
