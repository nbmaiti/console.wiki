This document describes the architecture introduced by the wireless profile
management feature in Console. It lets an operator perform CRUD operations on the
WiFi profiles stored on an Intel® AMT managed device.

---

## 1. High-level architecture

Two **physically separate** systems are involved:
- ☁️ **Console** (the management application running in cloud/data center)
- 🖥️ **AMT Device** (the physical Intel vPro hardware at customer site)

Console exposes a user-facing REST API on one side and talks to the device over WS-Management (WSMAN) on the other, using the **Intel® AMT SDK semantics implemented by the `go-wsman-messages` library**.

### System Architecture Overview

```mermaid
flowchart TD
    subgraph External[External Clients]
        WEB[Web UI]
        CLI[curl / CLI]
        AUTO[Automation Scripts]
    end
    
    subgraph Console_Stack["☁️ Console Application Stack<br/>(Cloud/Data Center Infrastructure)"]
        direction TB
        
        subgraph API_Layer[REST API Layer]
            GET_PROF[GET /wireless/profile/:guid]
            POST_PROF[POST /wireless/profile/:guid]
            PATCH_PROF[PATCH /wireless/profile/:guid]
            DELETE_PROF[DELETE /wireless/profile/:guid/:name]
        end
        
        subgraph Controller[HTTP Controllers]
            HANDLER[wifiprofile.go]
            VALIDATOR[Wireless Profile Validator]
            BINDER[Request Binding]
        end
        
        subgraph UseCase[Devices Use Case]
            GET_UC[GetWirelessProfiles]
            ADD_UC[AddWirelessProfile]
            UPDATE_UC[UpdateWirelessProfile]
            DELETE_UC[DeleteWirelessProfile]
            CERT_ORCH[Certificate Orchestration]
            UNIQ_CHECK[Uniqueness Validation]
        end
        
        subgraph WSMAN_Adapter[WSMAN Management Layer]
            CLIENT[WSMAN Client Setup]
            WIFI_OPS[WiFi Operations]
            CERT_OPS[Certificate Operations]
        end
    end
    
    subgraph Device["🖥️ Physical Intel® AMT Device<br/>(Customer Site Hardware)"]
        direction TB
        
        subgraph WiFi_Service[WiFi Port Configuration Service]
            WPCS[AMT_WiFiPortConfigurationService]
            ADD_WIFI[AddWiFiSettings]
            UPDATE_WIFI[UpdateWiFiSettings]
        end
        
        subgraph WiFi_Data[WiFi Configuration Data]
            WES[CIM_WiFiEndpointSettings<br/>SSID, Priority, Auth/Encryption]
            IEEE8021X[CIM_IEEE8021xSettings<br/>EAP Method, Username]
            DEPEND[CIM_ConcreteDependency<br/>Links WiFi to 802.1x]
        end
        
        subgraph Cert_Service[Certificate Management on Device]
            PKMS[AMT_PublicKeyManagementService]
            PRIV_KEY[Private Keys]
            CLIENT_CERT[Client Certificates]
            CA_CERT[Trusted Root CA Certs]
        end
    end
    
    WEB --> GET_PROF
    WEB --> POST_PROF
    WEB --> PATCH_PROF
    WEB --> DELETE_PROF
    
    CLI --> GET_PROF
    CLI --> POST_PROF
    AUTO --> POST_PROF
    
    GET_PROF --> HANDLER
    POST_PROF --> HANDLER
    PATCH_PROF --> HANDLER
    DELETE_PROF --> HANDLER
    
    HANDLER --> VALIDATOR
    HANDLER --> BINDER
    VALIDATOR --> GET_UC
    VALIDATOR --> ADD_UC
    VALIDATOR --> UPDATE_UC
    VALIDATOR --> DELETE_UC
    
    ADD_UC --> UNIQ_CHECK
    UPDATE_UC --> UNIQ_CHECK
    ADD_UC --> CERT_ORCH
    UPDATE_UC --> CERT_ORCH
    
    GET_UC --> CLIENT
    ADD_UC --> CLIENT
    UPDATE_UC --> CLIENT
    DELETE_UC --> CLIENT
    
    CLIENT --> WIFI_OPS
    CERT_ORCH --> CERT_OPS
    
    WIFI_OPS -->|WSMAN SOAP/XML| WPCS
    CERT_OPS -->|WSMAN SOAP/XML| PKMS
    
    WPCS --> ADD_WIFI
    WPCS --> UPDATE_WIFI
    ADD_WIFI --> WES
    ADD_WIFI --> IEEE8021X
    UPDATE_WIFI --> WES
    UPDATE_WIFI --> IEEE8021X
    
    IEEE8021X --- DEPEND
    WES --- DEPEND
    
    PKMS --> PRIV_KEY
    PKMS --> CLIENT_CERT
    PKMS --> CA_CERT
    
    classDef externalstyle fill:#e6f7ff,stroke:#333,stroke-width:2px
    classDef consolestyle fill:#cce6ff,stroke:#0066cc,stroke-width:3px
    classDef apistyle fill:#b3d9ff,stroke:#0066cc,stroke-width:2px
    classDef usecasestyle fill:#99ccff,stroke:#0066cc,stroke-width:2px
    classDef wsmanstyle fill:#80bfff,stroke:#0066cc,stroke-width:2px
    classDef devicestyle fill:#ffcccc,stroke:#cc0000,stroke-width:3px
    
    class WEB,CLI,AUTO externalstyle
    class Console_Stack consolestyle
    class GET_PROF,POST_PROF,PATCH_PROF,DELETE_PROF,HANDLER,VALIDATOR,BINDER apistyle
    class GET_UC,ADD_UC,UPDATE_UC,DELETE_UC,CERT_ORCH,UNIQ_CHECK usecasestyle
    class CLIENT,WIFI_OPS,CERT_OPS wsmanstyle
    class Device devicestyle
    class WPCS,ADD_WIFI,UPDATE_WIFI,WES,IEEE8021X,DEPEND,PKMS,PRIV_KEY,CLIENT_CERT,CA_CERT devicestyle
```

### Component Interaction (Simplified)

```mermaid
flowchart LR
    subgraph CLIENT["API Consumer"]
        UI["Operator / Web UI / curl"]
    end

    subgraph CONSOLE["☁️ Console<br/>(Cloud/Data Center Management Application)"]
        direction TB
        API["User-facing REST API<br/>(HTTP/JSON, gin)<br/>/api/v1/amt/networkSettings/wireless/profile"]
        UC["Devices Use Case<br/>(business rules, validation,<br/>cert orchestration)"]
        WSMAN["WSMAN Management interface<br/>(ConnectionEntry adapter)"]
        API --> UC --> WSMAN
    end

    subgraph DEVICE["🖥️ Physical AMT Device<br/>(Customer Site Hardware)"]
        direction TB
        WPCS["AMT_WiFiPortConfigurationService"]
        WES["CIM_WiFiEndpointSettings"]
        X1["CIM_IEEE8021xSettings"]
        PKMS["AMT_PublicKeyManagementService<br/>(certs / private keys stored on device)"]
    end

    UI -- "HTTPS + Bearer token" --> API
    WSMAN -- "WS-Management (SOAP/XML over HTTPS)<br/>via go-wsman-messages v2 (Intel AMT SDK)" --> WPCS
    WPCS --- WES
    WPCS --- X1
    WSMAN -. "802.1x cert provisioning" .-> PKMS
    
    classDef consolestyle fill:#cce6ff,stroke:#0066cc,stroke-width:3px
    classDef devicestyle fill:#ffcccc,stroke:#cc0000,stroke-width:3px
    
    class CONSOLE consolestyle
    class DEVICE devicestyle
```

**AMT SDK in use:** `github.com/device-management-toolkit/go-wsman-messages/v2`
(pinned at `v2.47.2` in [go.mod](../go.mod)). This is the Go implementation of the
Intel® AMT WS-Management class model; the WiFi feature drives the
`AMT_WiFiPortConfigurationService` class and its associated
`CIM_WiFiEndpointSettings` / `CIM_IEEE8021xSettings` instances.

---

## 2. Console interfaces

Console has exactly two external interfaces relevant to this feature.

### 2.1 User-facing API (north-bound)

REST/JSON endpoints registered in
[internal/controller/httpapi/v1/devicemanagement.go](../internal/controller/httpapi/v1/devicemanagement.go),
handled in
[internal/controller/httpapi/v1/wifiprofile.go](../internal/controller/httpapi/v1/wifiprofile.go):

| Method | Path | Handler | Success |
|--------|------|---------|---------|
| GET    | `/api/v1/amt/networkSettings/wireless/profile/:guid` | `getWirelessProfiles` | `200 OK` + sanitized list |
| POST   | `/api/v1/amt/networkSettings/wireless/profile/:guid` | `addWirelessProfile` | `204 No Content` |
| PATCH  | `/api/v1/amt/networkSettings/wireless/profile/:guid` | `updateWirelessProfile` | `204 No Content` |
| DELETE | `/api/v1/amt/networkSettings/wireless/profile/:guid/:profileName` | `deleteWirelessProfile` | `204 No Content` |

Request binding and validation:
- Payload type `WirelessProfileRequest` in
  [internal/entity/dto/v1/wifiprofile.go](../internal/entity/dto/v1/wifiprofile.go).
- Custom validator `wirelessprofile` (`dto.ValidateWirelessProfile`) registered in
  [internal/controller/httpapi/router.go](../internal/controller/httpapi/router.go);
  it checks profile name charset, SSID, priority range (1–255), and that the
  authentication/encryption methods and credentials are mutually consistent
  (PSK requires a password; 802.1x requires an `IEEE8021x` block).
- **Responses are sanitized**: `WirelessProfileResponse` intentionally omits
  passwords, certificates, and private keys. Only `username` and
  `authenticationProtocol` are surfaced for 802.1x profiles.

### 2.2 Device interface (south-bound) — Intel AMT SDK

Console talks to the device through the `wsman.Management` interface in
[internal/usecase/devices/wsman/interfaces.go](../internal/usecase/devices/wsman/interfaces.go),
implemented by `ConnectionEntry` in
[internal/usecase/devices/wsman/message.go](../internal/usecase/devices/wsman/message.go).
Each method is a thin wrapper over a `go-wsman-messages` call. The WiFi-relevant
operations:

| Console interface method | AMT SDK call (go-wsman-messages) | AMT class / method |
|--------------------------|----------------------------------|--------------------|
| `GetWiFiSettings()` | enumerate/pull WiFi endpoint settings | `CIM_WiFiEndpointSettings` |
| `GetCIMIEEE8021xSettings()` | enumerate/pull 802.1x settings | `CIM_IEEE8021xSettings` |
| `GetConcreteDependencies()` | enumerate associations | `CIM_ConcreteDependency` |
| `AddWiFiSettings(...)` | `AMT.WiFiPortConfigurationService.AddWiFiSettings` | `AMT_WiFiPortConfigurationService.AddWiFiSettings` |
| `UpdateWiFiSettings(...)` | `AMT.WiFiPortConfigurationService.UpdateWiFiSettings` | `AMT_WiFiPortConfigurationService.UpdateWiFiSettings` |
| `DeleteWiFiSetting(id)` | delete WiFi endpoint settings instance | `CIM_WiFiEndpointSettings` |
| `AddTrustedRootCert(...)` | `AMT.PublicKeyManagementService.AddTrustedRootCertificate` | `AMT_PublicKeyManagementService` |
| `AddClientCert(...)` | add client certificate | `AMT_PublicKeyManagementService` |
| `AddPrivateKey(...)` | add private key | `AMT_PublicKeyManagementService` |

Transport: WS-Management (SOAP/XML) over HTTPS to the device, established via
`SetupWsmanClient` before each operation.

---

## 3. Business logic layer (Devices Use Case)

### Use Case Flow Diagram

```mermaid
flowchart TD
    START[API Request]
    
    subgraph Setup[Setup Phase]
        LOAD_DEV[Load Device by GUID]
        OPEN_WSMAN[Open WSMAN Client]
        CHECK_WIFI{WiFi Port<br/>Exists?}
    end
    
    subgraph Validation[Validation Phase]
        GET_EXISTING[Get Existing WiFi Settings]
        CHECK_NAME{Profile Name<br/>Duplicate?}
        CHECK_PRIORITY{Priority<br/>Duplicate?}
        VALIDATE_REQ[Validate Request Fields]
    end
    
    subgraph Cert_Provision[Certificate Provisioning - 802.1x Only]
        CHECK_8021X{Has IEEE8021x<br/>Config?}
        PROVISION_PRIV[Provision Private Key]
        PROVISION_CLIENT[Provision Client Cert]
        PROVISION_CA[Provision CA Cert]
        WAIT_AMT[Wait for AMT Cert Handling<br/>Short Pause]
    end
    
    subgraph Apply[Apply Configuration]
        BUILD_REQ[Build WiFi Settings Request]
        CALL_ADD[Call AddWiFiSettings]
        CALL_UPDATE[Call UpdateWiFiSettings]
        CALL_DELETE[Call DeleteWiFiSetting]
    end
    
    SUCCESS[204 No Content]
    ERROR_NO_WIFI[404 Not Found<br/>No WiFi Port]
    ERROR_DUP[409 Conflict<br/>Duplicate Name/Priority]
    ERROR_INVALID[400 Bad Request<br/>Invalid Fields]
    
    START --> LOAD_DEV
    LOAD_DEV --> OPEN_WSMAN
    OPEN_WSMAN --> CHECK_WIFI
    
    CHECK_WIFI -->|No| ERROR_NO_WIFI
    CHECK_WIFI -->|Yes| GET_EXISTING
    
    GET_EXISTING --> CHECK_NAME
    CHECK_NAME -->|Duplicate| ERROR_DUP
    CHECK_NAME -->|Unique| CHECK_PRIORITY
    
    CHECK_PRIORITY -->|Duplicate| ERROR_DUP
    CHECK_PRIORITY -->|Unique| VALIDATE_REQ
    
    VALIDATE_REQ -->|Invalid| ERROR_INVALID
    VALIDATE_REQ -->|Valid| CHECK_8021X
    
    CHECK_8021X -->|Yes| PROVISION_PRIV
    CHECK_8021X -->|No| BUILD_REQ
    
    PROVISION_PRIV --> PROVISION_CLIENT
    PROVISION_CLIENT --> PROVISION_CA
    PROVISION_CA --> WAIT_AMT
    WAIT_AMT --> BUILD_REQ
    
    BUILD_REQ --> CALL_ADD
    BUILD_REQ --> CALL_UPDATE
    BUILD_REQ --> CALL_DELETE
    
    CALL_ADD --> SUCCESS
    CALL_UPDATE --> SUCCESS
    CALL_DELETE --> SUCCESS
    
    classDef successstyle fill:#e6ffe6,stroke:#333,stroke-width:2px
    classDef errorstyle fill:#ffe6e6,stroke:#333,stroke-width:2px
    classDef decisionstyle fill:#fff4e6,stroke:#333,stroke-width:2px
    classDef processstyle fill:#f0e6ff,stroke:#333,stroke-width:2px
    
    class SUCCESS successstyle
    class ERROR_NO_WIFI,ERROR_DUP,ERROR_INVALID errorstyle
    class CHECK_WIFI,CHECK_NAME,CHECK_PRIORITY,CHECK_8021X decisionstyle
    class LOAD_DEV,OPEN_WSMAN,GET_EXISTING,VALIDATE_REQ,PROVISION_PRIV,PROVISION_CLIENT,PROVISION_CA,WAIT_AMT,BUILD_REQ,CALL_ADD,CALL_UPDATE,CALL_DELETE processstyle
```

Implemented in
[internal/usecase/devices/wifiprofile.go](../internal/usecase/devices/wifiprofile.go).
Responsibilities that sit between the API and the SDK:

- **Setup** — `setupWirelessProfileManagement` loads the device by GUID and
  opens a WSMAN client.
- **Uniqueness rules** — on add/update, reject duplicate profile names and
  duplicate priorities (`findWirelessSettingByProfileName`,
  `findWirelessSettingByPriority`).
- **Read assembly** — `getWirelessProfilesFromDevice` merges WiFi endpoint
  settings with their associated 802.1x settings by walking
  `CIM_ConcreteDependency` associations (with profile-name fallbacks).
- **802.1x certificate orchestration** — when a profile carries an `IEEE8021x`
  block, `prepareWirelessProfileForApply` → `configureIEEE8021xCertificates`
  resolves or provisions the private key, client cert, and CA cert on the device
  (via `AddPrivateKey` / `AddClientCert` / `AddTrustedRootCert`), reusing existing
  handles when present. A short pause (`waitForAMTCertificateHandling`) is applied
  before the apply when new certificate material was added.

```mermaid
sequenceDiagram
    participant C as API Consumer
    participant A as ☁️ Console API (gin)
    participant U as ☁️ Devices Use Case
    participant W as ☁️ WSMAN adapter (go-wsman-messages)
    participant D as 🖥️ Physical AMT Device

    Note over A,W: Console (Cloud/Data Center)
    Note over D: Physical Hardware (Customer Site)

    C->>A: POST /wireless/profile/{guid} (JSON)
    A->>A: Bind + validate (wirelessprofile)
    A->>U: AddWirelessProfile(guid, profile)
    U->>W: GetWiFiSettings()
    W->>D: WSMAN enumerate CIM_WiFiEndpointSettings
    Note over W,D: Network: SOAP/XML over HTTPS
    D-->>W: existing settings from device
    U->>U: check duplicate name / priority
    alt profile uses 802.1x
        U->>W: AddPrivateKey / AddClientCert / AddTrustedRootCert
        W->>D: WSMAN AMT_PublicKeyManagementService
        Note over D: Certs stored on device
        U->>U: pause for cert handling
    end
    U->>W: AddWiFiSettings(wifi, 8021x, endpoint, certHandles)
    W->>D: WSMAN AMT_WiFiPortConfigurationService.AddWiFiSettings
    Note over D: WiFi profile stored on device
    D-->>W: result
    W-->>U: ok
    U-->>A: nil error
    A-->>C: 204 No Content
```

---

## 4. 🖥️ Physical AMT Device side (Customer Site Hardware)

The **physical AMT device firmware** exposes the WS-Management class model the SDK targets. All WiFi profiles and certificates are **stored on the device hardware itself**, not in Console:

- **`AMT_WiFiPortConfigurationService`** — service running on device firmware that adds/updates wireless
  profiles (`AddWiFiSettings`, `UpdateWiFiSettings`).
- **`CIM_WiFiEndpointSettings`** — one instance per wireless profile stored **on the device**
  (SSID, priority, authentication/encryption method).
- **`CIM_IEEE8021xSettings`** — the 802.1x/EAP settings stored **on the device**, linked to an endpoint
  settings instance via `CIM_ConcreteDependency`.
- **`AMT_PublicKeyManagementService`** — stores the certificates and private keys **on the device hardware**
  referenced by 802.1x profiles.

Per the Intel AMT SDK, `AddWiFiSettings` / `UpdateWiFiSettings` are gated by
**realm** (`ADMIN_SECURITY_ADMINISTRATION_REALM`,
`ADMIN_SECURITY_LOCAL_SYSTEM_REALM`) — not by control mode — so the operations
are accepted in both Admin Control Mode (ACM) and Client Control Mode (CCM) when
the caller holds an admin credential.

---

## 5. Key files

| Concern | File |
|---------|------|
| HTTP handlers | [internal/controller/httpapi/v1/wifiprofile.go](../internal/controller/httpapi/v1/wifiprofile.go) |
| Route registration | [internal/controller/httpapi/v1/devicemanagement.go](../internal/controller/httpapi/v1/devicemanagement.go) |
| Validator registration | [internal/controller/httpapi/router.go](../internal/controller/httpapi/router.go) |
| DTO + validators | [internal/entity/dto/v1/wifiprofile.go](../internal/entity/dto/v1/wifiprofile.go) |
| Use case (business logic) | [internal/usecase/devices/wifiprofile.go](../internal/usecase/devices/wifiprofile.go) |
| WSMAN interface | [internal/usecase/devices/wsman/interfaces.go](../internal/usecase/devices/wsman/interfaces.go) |
| WSMAN adapter (SDK calls) | [internal/usecase/devices/wsman/message.go](../internal/usecase/devices/wsman/message.go) |
| AMT SDK dependency | [go.mod](../go.mod) — `go-wsman-messages/v2 v2.47.2` |
