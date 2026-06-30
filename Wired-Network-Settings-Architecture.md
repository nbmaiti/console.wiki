This document describes the architecture introduced by the wired network settings
feature in Console. It lets an operator read and update the IPv4 configuration
(DHCP or static IP) of the wired Ethernet port on an Intel® AMT managed device
without having to read or rewrite the combined `networkSettings` payload.

## 1. High-level architecture

Two **physically separate** systems are involved:
- ☁️ **Console** (the management application running in cloud/data center)
- 🖥️ **AMT Device** (the physical Intel vPro hardware at customer site)

Console exposes a user-facing REST API on one side and talks to the device over WS-Management (WSMAN) on the other, using the Intel® AMT SDK semantics implemented by the `go-wsman-messages` library.

### Architecture Overview

```mermaid
flowchart TD
    subgraph External[External Clients]
        WEB_UI[Web UI]
        CURL[curl / REST Client]
        SCRIPTS[Automation Scripts]
    end
    
    subgraph Console_API["☁️ Console REST API Layer<br/>(Cloud/Data Center)"]
        GET_EP[GET /api/v1/amt/networkSettings/wired/:guid]
        PATCH_EP[PATCH /api/v1/amt/networkSettings/wired/:guid]
        HANDLER[network.go Handler]
        VALIDATOR[Request Validator]
    end
    
    subgraph UseCase_Layer["☁️ Use Case Layer - Business Logic<br/>(Console)"]
        GET_UC[GetWiredNetworkSettings]
        PATCH_UC[PatchWiredNetworkSettings]
        VALIDATE_UC[validateWiredNetworkConfig]
        BUILD_REQ[buildWiredSettingsRequest]
    end
    
    subgraph WSMAN_Layer["☁️ WSMAN Management Layer<br/>(Console)"]
        SETUP[SetupWsmanClient]
        GET_WSMAN[GetEthernetPortSettings]
        PUT_WSMAN[PutEthernetPortSettings]
    end
    
    subgraph Device["🖥️ Physical Intel® AMT Device<br/>(Customer Site Hardware)"]
        ETH_PORT[AMT_EthernetPortSettings]
        DHCP_CONF[DHCP Configuration]
        STATIC_CONF[Static IP Configuration]
        SYNC_CONF[IP Sync with Host OS]
    end
    
    WEB_UI --> GET_EP
    WEB_UI --> PATCH_EP
    CURL --> GET_EP
    CURL --> PATCH_EP
    SCRIPTS --> GET_EP
    SCRIPTS --> PATCH_EP
    
    GET_EP --> HANDLER
    PATCH_EP --> HANDLER
    HANDLER --> VALIDATOR
    
    VALIDATOR --> GET_UC
    VALIDATOR --> PATCH_UC
    
    GET_UC --> SETUP
    PATCH_UC --> SETUP
    PATCH_UC --> VALIDATE_UC
    PATCH_UC --> BUILD_REQ
    
    SETUP --> GET_WSMAN
    BUILD_REQ --> PUT_WSMAN
    
    GET_WSMAN -->|SOAP/XML over HTTPS| ETH_PORT
    PUT_WSMAN -->|SOAP/XML over HTTPS| ETH_PORT
    
    ETH_PORT --> DHCP_CONF
    ETH_PORT --> STATIC_CONF
    ETH_PORT --> SYNC_CONF
    
    classDef externalstyle fill:#e6f7ff,stroke:#333,stroke-width:2px
    classDef consolestyle fill:#cce6ff,stroke:#0066cc,stroke-width:3px
    classDef apistyle fill:#b3d9ff,stroke:#0066cc,stroke-width:2px
    classDef usecasestyle fill:#99ccff,stroke:#0066cc,stroke-width:2px
    classDef wsmanstyle fill:#80bfff,stroke:#0066cc,stroke-width:2px
    classDef devicestyle fill:#ffcccc,stroke:#cc0000,stroke-width:3px
    
    class WEB_UI,CURL,SCRIPTS externalstyle
    class Console_API,UseCase_Layer,WSMAN_Layer consolestyle
    class GET_EP,PATCH_EP,HANDLER,VALIDATOR apistyle
    class GET_UC,PATCH_UC,VALIDATE_UC,BUILD_REQ usecasestyle
    class SETUP,GET_WSMAN,PUT_WSMAN wsmanstyle
    class Device devicestyle
    class ETH_PORT,DHCP_CONF,STATIC_CONF,SYNC_CONF devicestyle
```

### Component Interaction

```mermaid
flowchart LR
    Client[REST client] -->|GET / PATCH networkSettings/wired/:guid| ConsoleAPI[☁️ Console REST API]
    subgraph Console["☁️ Console (Cloud/Data Center)"]
        ConsoleAPI --> UseCase[Devices Use Case]
        UseCase --> WSMAN[wsman.Management adapter]
    end
    WSMAN -->|SOAP / XML over HTTPS<br/>Network Communication| EthPort
    subgraph Device["🖥️ Physical Intel® AMT Device<br/>(Customer Site)"]
        EthPort[AMT_EthernetPortSettings<br/>stored on device]
    end
    
    classDef consolestyle fill:#cce6ff,stroke:#0066cc,stroke-width:3px
    classDef devicestyle fill:#ffcccc,stroke:#cc0000,stroke-width:3px
    
    class Console consolestyle
    class Device devicestyle
```

## 2. Console interfaces and data

### 2.1 User-facing API (north-bound)

Console has exactly two external interfaces relevant to this feature.
- REST/JSON endpoints: 
[internal/controller/httpapi/v1/devicemanagement.go](../internal/controller/httpapi/v1/devicemanagement.go)
- handles: 
[internal/controller/httpapi/v1/network.go](../internal/controller/httpapi/v1/network.go)
- payload/response types:
[internal/entity/dto/v1/network.go](../internal/entity/dto/v1/network.go)

| Method | Path | Payload | Handler | Success response |
| --- | --- | --- | --- | --- |
| GET | /api/v1/amt/networkSettings/wired/:guid | N/A | getWiredNetworkSettings | 200 OK + wired network info |
| PATCH | /api/v1/amt/networkSettings/wired/:guid | WiredNetworkConfigRequest | patchWiredNetworkSettings | 204 No Content |

`WiredNetworkConfigRequest` fields:

| Field (JSON) | Type | Binding tag | Validation note |
| --- | --- | --- | --- |
| `dhcpEnabled` | `*bool` | `required` | Mandatory. `true` selects DHCP mode; `false` selects static IP mode. |
| `ipSyncEnabled` | `*bool` | — | Static mode only. `true` syncs IP settings with the host OS; defaults to the device's current value when omitted. |
| `ipAddress` | `string` | `omitempty,ipv4` | Required for manual static IP; must be a valid IPv4 address. |
| `subnetMask` | `string` | `omitempty,ipv4` | Required for manual static IP; must be a valid IPv4 address. |
| `defaultGateway` | `string` | `omitempty,ipv4` | Required for manual static IP; must be a valid IPv4 address. |
| `primaryDNS` | `string` | `omitempty,ipv4` | Required for manual static IP; must be a valid IPv4 address. |
| `secondaryDNS` | `string` | `omitempty,ipv4` | Optional for static IP; must be a valid IPv4 address when present. |
| `ieee8021x` | `*WiredIEEE8021xConfig` | — | Forward-looking; supplying it returns `501 Not Implemented`. |

### 2.2 Device interface (south-bound) — Intel AMT SDK

Console talks to the device through the `wsman.Management` interface in
[internal/usecase/devices/wsman/interfaces.go](../internal/usecase/devices/wsman/interfaces.go),
implemented by `ConnectionEntry` in
[internal/usecase/devices/wsman/message.go](../internal/usecase/devices/wsman/message.go).
Each method is a thin wrapper over a `go-wsman-messages` call. The
wired-relevant operations added by this feature:

| Method | Purpose | SDK / class |
| --- | --- | --- |
| GetEthernetPortSettings() | enumerate/pull ethernet port settings | AMT_EthernetPortSettings |
| GetNetworkSettings() | call `GetEthernetPortSettings()` for raw ethernet port settings and sanitize it before return | AMT_EthernetPortSettings |
| PutEthernetPortSettings(req, instanceID) | overwrite a port's settings with `ethernetport.SettingsRequest` | AMT_EthernetPortSettings.Put |

The table below lists every field of the `ethernetport.SettingsRequest` and where
its value translated from. Fields not driven by the request are copied verbatim from
the current `ethernetport.SettingsResponse` so the `Put` does not clobber them.

| AMT SDK request field | Source |
| --- | --- |
| `XMLName`, `ElementName`, `InstanceID` | Copied from current settings |
| `SharedMAC` | Copied from current settings |
| `DHCPEnabled` | `dhcpEnabled = true` → `true`; otherwise `false` |
| `IpSyncEnabled` | DHCP → forced `true`; static → `ipSyncEnabled` if supplied, else current settings value |
| `SharedStaticIp` | Always tracks the resolved `IpSyncEnabled` (DHCP → `false`; static → same as `IpSyncEnabled`); AMT cannot share a static IP without host sync |
| `IPAddress` | Static manual mode → request `ipAddress`; cleared when `IpSyncEnabled` or `DHCPEnabled` is set |
| `SubnetMask` | Static manual mode → request `subnetMask`; cleared when `IpSyncEnabled` or `DHCPEnabled` is set |
| `DefaultGateway` | Static manual mode → request `defaultGateway`; cleared when `IpSyncEnabled` or `DHCPEnabled` is set |
| `PrimaryDNS` | Static manual mode → request `primaryDNS`; cleared when `IpSyncEnabled` or `DHCPEnabled` is set |
| `SecondaryDNS` | Static manual mode → request `secondaryDNS` (optional); cleared when `IpSyncEnabled` or `DHCPEnabled` is set |

## 3. Business logic layer (Devices Use Case)

Implemented in
[internal/usecase/devices/network.go](../internal/usecase/devices/network.go).

GET flow — `GetWiredNetworkSettings` reuses `GetNetworkSettings` to read the
  full network settings, then returns just the `Wired` portion. If the device
  reports no wired interface it returns `ErrNotFound` (404):

```mermaid
sequenceDiagram
    participant C as REST client
    participant API as ☁️ Console API
    participant UC as ☁️ Devices Use Case
    participant W as ☁️ wsman.Management
    participant D as 🖥️ Physical AMT Device

    Note over API,W: Console (Cloud/Data Center)
    Note over D: Physical Hardware (Customer Site)

    C->>API: GET networkSettings/wired/:guid
    API->>UC: GetWiredNetworkSettings(guid)
    UC->>UC: GetNetworkSettings(guid)
    UC->>W: GetNetworkSettings()
    W->>D: Enumerate + Pull AMT_EthernetPortSettings
    Note over W,D: Network: SOAP/XML over HTTPS
    D-->>W: settings list from device
    UC->>UC: select wired port / build WiredNetworkInfo
    alt no wired interface
        UC-->>API: ErrNotFound
        API-->>C: 404 Not Found
    else wired interface found
        UC-->>API: WiredNetworkInfo
        API-->>C: 200 OK + wired network info
    end
```

PATCH flow — `PatchWiredNetworkSettings` loads the device by GUID, opens a
  WSMAN client, calls `GetEthernetPortSettings`, finds the wired port, and builds
  the Put request by overlaying the requested change onto the current settings
  (`buildWiredSettingsRequest`), then issues a single `PutEthernetPortSettings`:

```mermaid
sequenceDiagram
    participant C as REST client
    participant API as ☁️ Console API
    participant UC as ☁️ Devices Use Case
    participant W as ☁️ wsman.Management
    participant D as 🖥️ Physical AMT Device

    Note over API,W: Console (Cloud/Data Center)
    Note over D: Physical Hardware (Customer Site)

    C->>API: PATCH networkSettings/wired/:guid
    API->>UC: PatchWiredNetworkSettings(guid, req)
    UC->>UC: reject ieee8021x (501) / validate combo rules
    UC->>W: GetEthernetPortSettings()
    W->>D: Enumerate + Pull AMT_EthernetPortSettings
    Note over W,D: Network: SOAP/XML over HTTPS
    D-->>W: settings list from device
    UC->>UC: buildWiredSettingsRequest(current, req)
    UC->>W: PutEthernetPortSettings(req, instanceID)
    W->>D: AMT_EthernetPortSettings.Put
    Note over D: Settings updated on device
    D-->>W: response
    UC-->>API: nil
    API-->>C: 204 No Content
```

### Configuration Modes Decision Tree

```mermaid
flowchart TD
    START[PATCH Request Received]
    CHECK_DHCP{dhcpEnabled<br/>= true?}
    DHCP_MODE[DHCP Mode]
    FORCE_SYNC[IpSyncEnabled = true<br/>Clear static fields]
    
    CHECK_SYNC{ipSyncEnabled<br/>= true?}
    SYNC_MODE[IP Sync Mode]
    SYNC_HOST[Sync IP with Host OS<br/>Clear static fields]
    
    STATIC_MODE[Static IP Mode]
    VALIDATE_STATIC{All required<br/>fields present?}
    APPLY_STATIC[Apply Static IP Config<br/>ipAddress, subnetMask,<br/>defaultGateway, primaryDNS]
    
    ERROR_MISSING[400 Bad Request<br/>Missing required fields]
    ERROR_CONFLICT[400 Bad Request<br/>Conflicting configuration]
    SUCCESS[204 No Content]
    
    START --> CHECK_DHCP
    CHECK_DHCP -->|Yes| DHCP_MODE
    CHECK_DHCP -->|No| CHECK_SYNC
    
    DHCP_MODE --> FORCE_SYNC
    FORCE_SYNC --> SUCCESS
    
    CHECK_SYNC -->|Yes| SYNC_MODE
    CHECK_SYNC -->|No| STATIC_MODE
    
    SYNC_MODE --> SYNC_HOST
    SYNC_HOST --> SUCCESS
    
    STATIC_MODE --> VALIDATE_STATIC
    VALIDATE_STATIC -->|Yes| APPLY_STATIC
    VALIDATE_STATIC -->|No| ERROR_MISSING
    APPLY_STATIC --> SUCCESS
    
    classDef successstyle fill:#e6ffe6,stroke:#333,stroke-width:2px
    classDef errorstyle fill:#ffe6e6,stroke:#333,stroke-width:2px
    classDef decisionstyle fill:#fff4e6,stroke:#333,stroke-width:2px
    
    class SUCCESS successstyle
    class ERROR_MISSING,ERROR_CONFLICT errorstyle
    class CHECK_DHCP,CHECK_SYNC,VALIDATE_STATIC decisionstyle
```

Other flows:
- **Validation** — `validateWiredNetworkConfig` enforces the DHCP/static-IP
  combination rules (Validation failure return `ErrValidationUseCase`, 
`400 Bad Request`):
  - static IP fields must not be supplied when DHCP is enabled;
  - static IP fields must not be supplied when IP sync is enabled;
  - at least one of DHCP, IP sync, or static IP settings must be requested;
  - in manual static IP mode, `ipAddress`, `subnetMask`, `defaultGateway` and
    `primaryDNS` are required (`validateStaticIPFields`); `secondaryDNS` is
    optional.
- **Not-yet-supported guard** — `PatchWiredNetworkSettings` rejects requests that
  carry an `ieee8021x` block with `ErrNotSupportedUseCase` (→ `501 Not
  Implemented`) rather than silently ignoring them, keeping behavior
  unambiguous.

## 4. Key files

| Area | File |
| --- | --- |
| HTTP handlers | internal/controller/httpapi/v1/network.go |
| Route registration | internal/controller/httpapi/v1/devicemanagement.go |
| OpenAPI / Fuego declaration | internal/controller/openapi/devicemanagement.go |
| DTOs (request/response) | internal/entity/dto/v1/network.go |
| Use case (business logic) | internal/usecase/devices/network.go |
| WS layer interface | internal/controller/ws/v1/interface.go |
| Use case interface | internal/usecase/devices/interfaces.go |
| WSMAN interface | internal/usecase/devices/wsman/interfaces.go |
| WSMAN adapter (SDK calls) | internal/usecase/devices/wsman/message.go |
| Error → HTTP status mapping | internal/controller/httpapi/v1/error.go |
| AMT SDK dependency | go.mod — go-wsman-messages/v2 v2.47.2 |
| API collection | MPS Postman collection (console_mps_apis.postman_collection.json) |
| Use case tests | internal/usecase/devices/network_test.go |
