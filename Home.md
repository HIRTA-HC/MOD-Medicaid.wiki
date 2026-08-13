# MOD-Medicaid

<!-- Improved compatibility of back to top link: See: https://github.com/othneildrew/Best-README-Template/pull/73 -->
<a name="readme-top"></a>

<!-- PROJECT LOGO -->
<br />
<div align="center">

  <h3 align="center">MOD-Medicaid</h3>

  <p align="center">
    Documentation for Health Connector's MOD-Medicaid middleware product.
  </p>
</div>



<!-- TABLE OF CONTENTS -->
<details>
  <summary>Table of Contents</summary>
  <ol>
    <li>
      <a href="#about-the-project">Product Overview</a>
      <ul>
        <li><a href="#focus-of-the-product">Focus of the Product</a></li>
        <li><a href="#dev-community">Dev Community</a></li>
        <li><a href="#stakeholders">Project Stakeholders</a></li>
      </ul>
    </li>
    <li>
      <a href="#product-design">Product Design</a>
      <ul>
        <li><a href="#data-access">Data Access</a></li>
        <li><a href="#data-management">Data Management</a></li>
        <li><a href="#data-storage">Data Storage</a></li>
        <li><a href="#user-interface">User Interface</a></li>
      </ul>
    </li>
    <li><a href="#tech-stack">Tech Stack</a></li>
    <li><a href="#deployment">Deployment</a></li>
      <ul>
        <li><a href="#hardware">Hardware</a></li>
        <li><a href="#cloud-infrastructure">Cloud Infrastructure</a></li>
        <li><a href="#software-environment">Software Environment</a></li>
      </ul>
    <!-- <li><a href="#contributing">Contributing</a></li>
    <li><a href="#license">License</a></li> -->
    <li><a href="#reference-links">Reference Links</a></li>
    <li><a href="#acknowledgments">Acknowledgments</a></li>
  </ol>
</details>


<div align="left">
<!-- ABOUT THE PROJECT -->

## Product Overview

<!-- [![Medicaid][medicaid-diagram](https://example.com) -->


### Focus of the Product

The Heart of Iowa Regional Transit Agency (HIRTA) was awarded a Phase 2 and Phase 3 agreement of the ITS4US Program for its proposed concept “Health Connector: Bridging the Gap Between Healthcare and Transportation” (Health Connector) by the United States Department of Transportation (USDOT). The goal of this project was to implement a scalable and replicable solution that enables inclusive access to non-emergency medical transportation for all populations and their caregivers by resolving transportation access barriers with the use of advanced technologies

Health Connector is an innovative solution that addresses various bottlenecks associated with transportation access to healthcare for HIRTA communities. Some of these challenges are key reasons behind missed appointments or the unacceptable level of preventive or as-needed healthcare in the HIRTA service area. 

The MOD-Medicaid Middleware is an open-source middleware product developed as part of Health Connector that allows data exchange between the HIRTA's transportation management system (MOD Platform TMS, also referred to as the Via Operations Center (VOC)) and the State of Iowa Medicaid broker system. The Medicaid broker system used at the time of development was Access2Care, which provided Non-Emergency Medical Transportation (NEMT) services to Medicaid and Medicare members. Access2Care was acquired by MTM who now acts as the State of Iowa Medicaid Broker. Access2Care's APIs are no longer supported. The original middleware design utilized bi-directional APIs provided by Via in the MOD Platform TMS and the Medicaid broker through Access2Care, who’s data was accessible via an API provided by Lyft. A translation engine is used at both API end points to translate data available from the APIs to a standardized data schema, enabling the data exchange by the middleware application.

Further documentation on the design of this system and deployment will continue to be published on the [USDOT's ITS4US Publications webpage](https://its.dot.gov/its4us/htm/publications.htm). This repository contains code developed while Access2Care was still operating at the State of Iowa Medicaid Broker. 

<p align="right">(<a href="#readme-top">back to top</a>)</p>



### Dev Community

The following vendors were involved in the development of this product:

* [Via](https://ridewithvia.com/): Provider of the transportation management software (TMS) used by HIRTA for booking and managing ride operations.
* [Access2Care](https://www.access2care.net/): Medicaid Broker for the state of Iowa
* [Lyft](https://www.lyft.com/): TMS for Medicaid rides requested through Access2Care


<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Stakeholders

The intended audience for this middleware product includes, but is not limited to, transit operators, transit funders, healthcare providers, Medicaid, and healthcare transportation providers. While this application is specifically configured for HIRTA operations and the documentation is specific for HIRTA's deployment, it is intended to provide a general guideline for how the application could be modified for custom development or used as a basis for the development of a similar type of application for another agency or transit provider. The code and deployment instructions are specific to HIRTA's deployment with the selected vendors. Adaption of this application and/or custom development will require contractual agreements with the vendors specified above and coordination for provider-specific configurations.

<p align="right">(<a href="#readme-top">back to top</a>)</p>



<!-- GETTING STARTED -->
## Product Design

The diagram below details the exchange of data between the TMS (provided by Via)
 and the Medicaid broker's trip API (provided by Lyft).
![Medicaid](https://github.com/HIRTA-HC/MOD-Medicaid/assets/171157016/b5a7de93-c1b5-497c-a64c-8438e2d9b9d0)

### Data Access

The middleware accesses rider and trip data through two APIs provided by Lyft (Medicaid side) and Via (TMS side). Steps to access these APIs and further documentation are described below.

#### Via

The [ViaAPI](https://developer.ridewithvia.com/) is used to book and manage rides (the TMS) received via the middleware and originally from Lyft. The process for gaining access to this API includes:

1. Open a ticket with Via support for credentials for authentication for OAuth2, access to the Via Operations Center (VOC) and Via's Postman collection of the ViaAPI endpoints
2. Authenticate using OAuth2 with ViaAPI.
3. Provide secure URL for webhooks to receive status change updates and set up a listener port for the URL.
4. Get access to the VOC for testing API calls and status updates.

## Quick navigation

| Document | What it covers |
|---|---|
| [architecture.md](https://github.com/HIRTA-HC/MOD-Medicaid/blob/main/documentation/architecture.md) | System overview, component diagram, end-to-end data flows |
| [api.md](https://github.com/HIRTA-HC/MOD-Medicaid/blob/main/documentation/api.md) | All API endpoints — method, path, auth, request & response schemas |
| [data-model.md](https://github.com/HIRTA-HC/MOD-Medicaid/blob/main/documentation/data-model.md) | DynamoDB table schema, field types, JSON blob patterns |
| [backend.md](https://github.com/HIRTA-HC/MOD-Medicaid/blob/main/documentation/backend.md) | Lambda modules, credential chain, secrets_loader key mapping |
| [frontend.md](https://github.com/HIRTA-HC/MOD-Medicaid/blob/main/documentation/frontend.md) | Pages, routing, Cognito auth flow, component responsibilities, env vars |
| [deployment.md](https://github.com/HIRTA-HC/MOD-Medicaid/blob/main/documentation/deployment.md) | CDK structure, multi-env strategy, versioning, deploy commands |
| [setup.md](https://github.com/HIRTA-HC/MOD-Medicaid/blob/main/documentation/setup.md) | Fresh AWS setup from scratch (new developer onboarding) |
| [via_webhook_flow.md](via_webhook_flow.md) | Via webhook architecture, status mapping, HMAC verification |
| [via_webhook_setup.md](https://github.com/HIRTA-HC/MOD-Medicaid/blob/main/documentation/via_webhook_setup.md) | Operator guide: generate, store, and verify the HMAC shared key |

---

## Repository layout

```
MOD-Medicaid/
├── app.py                          CDK app entry point
├── config/                         Per-environment CDK config (gitignored — use *.sample.py)
├── health_connector_cdk/           CDK stack definition
├── lambda/                         Lambda function code
│   ├── health_connector.py         API handler entry point
│   ├── secrets_loader.py           Credentials from Secrets Manager
│   └── mod_medicaid/               Business logic modules
├── middleware/                     React frontend (Vite)
│   └── src/
│       ├── auth/                   Cognito auth context + fetch hook
│       ├── components/             Shared UI components
│       └── pages/                  Page components
├── documentation/                  ← you are here
├── deploy_frontend.ps1             Build + S3 sync + CloudFront invalidation
├── requirements.txt                Python CDK dependencies
└── .gitignore
```

---

## Key concepts for new developers

- **Single Lambda, multiple endpoints** — `health_connector.py` handles all routes by switching on `event['requestContext']['resourcePath']`.
- **CloudFront is the single entry point** — all API paths (`/demo_ingestion`, `/tms_settings`, `/dashboard`, `/via_webhook`) are CloudFront behaviors that proxy to API Gateway. The React app never makes cross-origin requests.
- **Credentials live in Secrets Manager** — `secrets_loader.get_credentials()` is the single source of truth for all Via and Lyft credentials. The TMS Settings page in the UI can update them at runtime.
- **`tms_*` → `via_*` key mapping** — Secrets Manager stores keys with `tms_*` prefix (set via the TMS Settings UI). `secrets_loader.py` remaps them to `via_*` names for backward compatibility with internal modules. See [backend.md](https://github.com/HIRTA-HC/MOD-Medicaid/blob/main/documentation/backend.md#credential-chain).
- **No CORS** — because all calls go through CloudFront, there are no cross-origin issues. `VITE_API_BASE_URL` in `.env` is a fallback only; in production all API calls use relative URLs.
