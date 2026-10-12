# ADR: Centralize secret storage and harden admin credentials

Date: 2026-10-12

Related issue: https://github.com/device-management-toolkit/console/issues/1067

## Status: Accepted

## Context

Standalone (non-OAuth2) Console deployments stored the administrator
username, password, and JWT signing key in plaintext in `config.yml` or the
corresponding environment variables, and compared the submitted login
password with a plain `==`. There was no supported workflow to bootstrap
administrator credentials securely, no way to remove plaintext values from
`config.yml`, and secret handling was split across startup and login code.

This ADR covers, for deployments that do not use OAuth2/OIDC:

* first-run administrator credential bootstrap
* secure storage of those credentials in the OS keyring
* password hashing
* migration of any legacy plaintext `config.yml`/environment values
* a credential reset and recovery workflow

OAuth2/OIDC deployments are unaffected: when `AUTH_CLIENT_ID` is configured,
Console never loads or stores standalone admin credentials.

## Decision

### Authentication mode selection

OAuth2/OIDC takes precedence in every deployment topology. When
`AUTH_CLIENT_ID` is non-empty, Console uses the OAuth2/OIDC path and does not
load or use standalone admin credentials from the keyring, `.env`,
environment, or `config.yml`. This keeps an OAuth2 deployment deterministic
and prevents a standalone credential source from silently overriding its
configured identity provider.

### Administrator credential storage

This workflow applies only when `AUTH_CLIENT_ID` is empty. Credentials are
stored in the OS keyring using `github.com/zalando/go-keyring`, under the
dedicated service name `dmt-console`. Console maintains three logical
entries under that service:

* `admin-username`
* `admin-password-hash`
* `jwt-signing-key`

The existing encryption-key service (`device-management-toolkit`) is
unchanged and is not reused for administrator credentials.

The password is hashed with **PBKDF2-HMAC-SHA256** before storage. The
credential provider stores the username, PBKDF2 password hash, and JWT
signing key; it never stores the plaintext password.

PBKDF2-HMAC-SHA256 was chosen instead of bcrypt because this repository has
no existing bcrypt usage, so adopting it here would add a new non-stdlib
cryptographic dependency for a single feature. Go's standard library
provides `crypto/pbkdf2` directly. PBKDF2-HMAC-SHA256 with a modern
iteration count meets the same goal bcrypt would: the original password
cannot be recovered from the stored hash, and verification is deliberately
slow to resist offline guessing.

Hash format, implemented in `pkg/secrets/pbkdf2.go`:

```
$pbkdf2$<iterations>$<hex(salt)>$<hex(hash)>
```

* Algorithm: PBKDF2-HMAC-SHA256.
* Iterations: 600,000 (current OWASP minimum for PBKDF2-HMAC-SHA256).
* Salt: 16 random bytes, unique per hash.
* Hash: 32 bytes.
* Comparison: `crypto/subtle.ConstantTimeCompare`, to avoid leaking timing
  information about how much of the hash matched.

`GeneratePBKDF2Hash`, `VerifyPBKDF2Hash`, and `IsPBKDF2Hash` implement
generation, verification, and format detection.

Parsing rejects any hash whose iteration count falls outside
`[600,000, 10,000,000]`, not just `<= 0`:

* **Floor:** without it, a forged or corrupted hash with a low iteration
  count would be accepted and verified far more cheaply than the configured
  work factor intends.
* **Ceiling:** without it, an attacker-influenced value could force an
  arbitrarily expensive PBKDF2 computation on every login attempt — a
  CPU-exhaustion vector.

The OS keyring is user and session scoped:

| Operating system | Keyring backend through `github.com/zalando/go-keyring` |
| --- | --- |
| Windows | Windows Credential Manager |
| macOS | Keychain |
| Linux | Secret Service API, typically GNOME Keyring or KWallet |

### First-run standalone bootstrap

On first standalone startup, Console checks the `dmt-console` keystore for
the administrator username, password hash, and JWT signing key.

If all three values are absent, Console:

1. Sets the administrator username to `standalone`.
2. Generates a cryptographically random password and a cryptographically
   random JWT signing key.
3. Displays the username, plaintext password, and JWT key once on the
   interactive CLI with a warning that they are sensitive.
4. Asks the operator to copy and retain the values.
5. Pauses until the operator presses a key to acknowledge the values have
   been recorded.
6. Hashes the password with PBKDF2 and stores the username, hash, and JWT
   key in the `dmt-console` keystore.
7. Clears the plaintext values from memory where practical and continues
   startup.

The generated plaintext password and JWT key are never written to logs,
shell history, `config.yml`, `.env`, or environment variables, and are not
retrievable again after the one-time display. If only some required
keystore values exist, Console does not regenerate or overwrite any value —
it fails with recovery guidance. If no interactive terminal is attached, or
the keystore write fails, Console fails with an actionable error rather than
continuing with partially persisted credentials.

**Diagram: First-run standalone bootstrap**

```mermaid
flowchart TD
	A[Console starts, AUTH_CLIENT_ID empty] --> B{All three keystore values present}
	B -->|Yes| C[Continue startup]
	B -->|Partial| D[Fail with recovery guidance]
	B -->|All absent| E[Set username to standalone]
	E --> F[Generate random password and JWT key]
	F --> G[Display values once with sensitive warning]
	G --> H[Wait for operator key press]
	H --> I[Hash password with PBKDF2]
	I --> J{Keystore write succeeds}
	J -->|Yes| K[Clear plaintext from memory]
	K --> C
	J -->|No| L[Fail with actionable error]
```

### Credential resolution

Each of username, password, and JWT key is resolved independently, in this
order:

1. OS keyring (`dmt-console`)
2. `.env` file
3. OS environment variable
4. `config.yml`
5. Interactive CLI prompt (first run only)

**Diagram: Credential resolution precedence (per value)**

```mermaid
flowchart LR
	A[Need admin username, password, or JWT key] --> B{In OS keyring}
	B -->|Yes| Z[Use keyring value]
	B -->|No| C{In .env file}
	C -->|Yes| Z
	C -->|No| D{In OS environment variable}
	D -->|Yes| Z
	D -->|No| E{In config.yml}
	E -->|Yes| Z
	E -->|No| F{First run, interactive terminal}
	F -->|Yes| G[Prompt operator]
	G --> Z
	F -->|No| H[Fail with actionable error]
```

### Legacy plaintext migration

When a legacy plaintext administrator password or JWT key is detected in
`config.yml` or environment configuration, Console hashes/stores the values
into the keyring and then scrubs the corresponding fields
(`auth.adminUsername`, `auth.adminPassword`, `auth.jwtKey`) from
`config.yml`. Unrelated configuration fields are never touched. `config.yml`
is scrubbed only after every keystore write succeeds; if any write fails,
Console rolls back the partial keystore writes and leaves `config.yml`
unchanged, reporting the error.

**Diagram: Legacy plaintext migration**

```mermaid
flowchart TD
	A[Plaintext admin password or JWT key detected] --> B[Hash password with PBKDF2]
	B --> C[Write username, hash, and JWT key to keystore]
	C --> D{All writes succeeded}
	D -->|Yes| E[Scrub adminUsername, adminPassword, jwtKey from config.yml]
	E --> F[Continue startup]
	D -->|No| G[Roll back partial keystore writes]
	G --> H[Leave config.yml unchanged]
	H --> I[Report error]
```

### Credential reset and recovery

An operator can stop Console and run `console -clean` to reset the local
credential state. After explicit confirmation, the command:

* removes `admin-username`, `admin-password-hash`, and `jwt-signing-key`
  from the `dmt-console` service, tolerating an entry that is already absent
* verifies all three entries are absent
* exits without starting Console

If any entry cannot be removed, the command reports the error without
exposing secret values and exits with failure; the operator resolves the
keystore error and reruns `console -clean`. After successful cleanup, the
next standalone start runs first-time bootstrap and generates a new
password and JWT key. Sessions signed with the old JWT key become invalid.
This is a full local reset, not an authenticated password-revocation
workflow — authenticated revocation is reserved for a future UI-driven
feature.

**Diagram: Credential reset and recovery**

```mermaid
flowchart TD
	A[Operator runs console -clean] --> B{Confirm cleanup}
	B -->|No| C[Exit without changes]
	B -->|Yes| D[Remove each dmt-console entry]
	D --> E{All entries verified absent}
	E -->|No| F[Report error without exposing secrets]
	F --> G[Resolve keystore access and rerun clean]
	E -->|Yes| H[Exit successfully]
	H --> I[Next standalone startup]
	I --> J[Run first-time bootstrap]
```

### Keystore failure handling

If the keystore is missing, locked, access is denied, or no supported
backend is available, Console reports an actionable CLI error and does not
fall back to writing or reading plaintext credentials.

## Implementation

* `pkg/secrets/pbkdf2.go` — `GeneratePBKDF2Hash`, `VerifyPBKDF2Hash`,
  `IsPBKDF2Hash`, `parsePBKDF2Hash` (hash format and iteration-bounds
  validation).
* `cmd/app/secret_store.go` — `credentialStore` interface over
  `security.NewKeyRingStorage("dmt-console")`; `handleAdminCLI` /
  `handleCleanCLI` implementing `-clean`; `handleAdminCredentials` as the
  main entry point (called when `AUTH_CLIENT_ID` is empty);
  `resolveAdminCredentialsFromSources`; `normalizeAdminPasswordHash`;
  `saveAdminCredentialsToKeyring` with rollback on partial failure;
  `bootstrapAdminCredentials` for first-run generation and acknowledgment.
* `internal/controller/httpapi/v1/login.go` — `handleBasicAuth` verifies the
  submitted password with
  `secrets.VerifyPBKDF2Hash(lr.Config.AdminPassword, creds.Password)` in
  place of a plaintext comparison.

**Diagram: Login password verification**

```mermaid
flowchart TD
	A[Login submission] --> B["Load admin-password-hash: $pbkdf2$iterations$salt$hash"]
	B --> C[Parse iterations, salt, and hash out of the stored string]
	C --> D{Well-formed and iterations in 600000..10000000}
	D -->|No| G[Reject login]
	D -->|Yes| E[Compute PBKDF2 of submitted password with parsed salt and iterations]
	E --> F{Constant-time compare matches parsed hash}
	F -->|Yes| H[Issue authenticated session]
	F -->|No| G
```

The salt is not a separate keystore entry — it is embedded, hex-encoded, as a
field inside the single `admin-password-hash` value, generated fresh per
password and extracted by `parsePBKDF2Hash` at verification time.

## Out of scope

* **Login rate limiting** (failed-attempt tracking, a janitor goroutine,
  reverse-proxy-aware client IP configuration, an OpenAPI 429 response,
  Postman collection updates) — PBKDF2's deliberate per-attempt CPU cost
  motivates adding this, but it is an independent change and is deferred to
  a separate PR.
* **Managed (Docker/Kubernetes) secret-file deployments** — a platform
  secret provider model for non-OAuth2 managed deployments, distinct from
  the local OS keystore described here. Deferred to a separate PR.
* **Authenticated password revocation and update through a UI** — `console
  -clean` performs a full local reset, not a scoped, authenticated
  credential change. Deferred to a future UI-driven workflow.

## Consequences

* First-run standalone bootstrap generates the `standalone` username, a
  random password, and a random JWT signing key when all required values
  are absent; a partial credential state stops startup without overwriting
  existing values.
* The generated values are displayed once in the CLI and startup pauses
  until the operator acknowledges they have been copied.
* Console hashes the password with PBKDF2-HMAC-SHA256 and stores the
  username, hash, and JWT signing key in the `dmt-console` keystore;
  plaintext passwords are not retained.
* The stored hash format is `$pbkdf2$<iterations>$<salt>$<hash>`; any
  tooling or documentation that assumes a different hash format must be
  updated.
* Local keystore entries are tied to the OS user/session and are not a
  shared source of truth across replicas.
* Running `console -clean` while Console is stopped resets all local
  credential entries and causes the next standalone startup to run
  first-time bootstrap; sessions using the old JWT key become invalid.
* Repeated failed logins are not throttled by Console itself until login
  rate limiting is added in a separate PR.

## Issue 1067 Coverage

1. **Support secure storage and retrieval of Console credentials for
   deployments without OAuth2.** Standalone deployments use the OS
   keystore, storing the username, PBKDF2 password hash, and JWT signing
   key outside `config.yml`. **Addressed.**
2. **Provide a way to disable plaintext storage of sensitive credentials in
   `config/config.yml`.** Migration scrubs the supported fields after
   successful keystore writes. **Addressed.**
3. **Provide a customer-usable workflow for setting, updating, and removing
   stored credentials.** First-run bootstrap sets credentials and `console
   -clean` resets the complete local credential state for recovery.
   Authenticated, scoped credential update/revocation is reserved for a
   future UI workflow. **Partially addressed.**
4. **Support the deployment environments currently supported by Console.**
   This ADR covers standalone Windows, macOS, and Linux via the OS
   keystore. Managed (Docker/Kubernetes) secret-file deployments are
   deferred to a separate PR. **Partially addressed.**
