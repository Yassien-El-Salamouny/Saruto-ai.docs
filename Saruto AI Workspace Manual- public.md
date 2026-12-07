# Saruto AI Workspace — Architecture & Deployment Manual

**Version:** 2.0.0  
**Last Updated:** 2026-12-07  
**Project:** Saruto's AI Workspace  
**Owner:** Saruto  
**Publication:** Public documentation edition
**Deployment Status:** Pre-deployment; runtime verification is pending

> **Public documentation notice:** This site describes Saruto’s family-oriented workspace architecture and the current state of its implementation. The deployment source repository is private and is not distributed with this documentation. Some setup steps therefore describe the maintainer workflow rather than a turnkey public installer. Version 2.0 is a major architecture revision, not a claim of production deployment. Runtime verification remains pending.

## 1. Project Overview

### 1.1 Purpose

Saruto AI Workspace is a private, family-oriented AI workspace. It provides one authenticated interface for chatting with cloud-hosted AI models through LiteLLM, with Open WebUI as the frontend and PostgreSQL and Qdrant providing persistent application and retrieval data.

The project is designed primarily for Saruto and invited family members, with the possibility of adding a small number of trusted friends. It is not intended to be an unrestricted public AI service. The public website is a branded access portal; the actual AI application and its credentials remain in the private infrastructure environment.

### 1.2 Design principles

- **Remote inference:** model inference is performed by external API providers. The Oracle VM hosts the application and routes requests; it is not intended to run large language models locally.
- **Persistent data:** application state, chat data, and vector collections are stored in persistent Docker volumes backed by PostgreSQL and Qdrant.
- **One frontend:** Open WebUI is the main user interface. LiteLLM provides a common OpenAI-compatible model endpoint behind it.
- **Restricted access:** public signup remains disabled by default. The application must require authentication before it is exposed through a public HTTPS endpoint.
- **Secrets stay private:** real credentials belong in the untracked `.env` file on the server, never in `.env.example`, source code, screenshots, or documentation.
- **Deploy deliberately:** static validation is performed before the first Oracle deployment. Runtime, provider, database, and external-access tests remain mandatory after deployment.

### 1.3 What changed in version 2.0

Version 2.0 reflects the following changes from the 1.1 manual:

1. Public portal and private infrastructure are maintained in separate GitHub repositories.
2. The private repository now has separate GitHub Actions workflows for Gitleaks and deployment validation.
3. `.gitattributes` standardizes LF line endings for shell scripts and configuration files.
4. The Compose stack binds Open WebUI and LiteLLM to host loopback rather than publishing them to every network interface. PostgreSQL and Qdrant have no host-published ports in the current Compose file.
5. PostgreSQL is configured to hold both the Open WebUI database and a separate LiteLLM database.
6. Open WebUI is configured to use a restricted LiteLLM virtual key rather than the LiteLLM master key.
7. The installer validates environment values and Docker Compose v2, but expects Docker Engine and the Compose plugin to be installed separately.
8. The OCI helper iterates through availability domains in the currently configured OCI region and defaults to no public IP.
9. OpenClaw is represented by an example configuration, but is not yet part of the default Compose deployment.
10. The earlier automatic anti-idle installation and model-warmup scheduling were removed from the default installer.

### 1.4 Status terminology

This manual distinguishes between three states:

- **Present in repository:** the file or configuration exists in the current GitHub repository.
- **Static validation passed:** syntax or configuration parsing passed. This does not prove that containers start or services work.
- **Runtime verified:** the service has been deployed and tested against its real dependencies. No production runtime verification is claimed in this version.

> **Publication boundary:** This documentation is public, but the deployment source is private. Examples use placeholders and illustrative values. Do not submit credentials, private server logs, personal data, or internal identifiers through public issues or discussions. This documentation does not grant access to the private deployment repository.

## 2. Current System Architecture

### 2.1 Intended access path

The intended end-user route is:

```text
Family member's browser
        |
        v
https://saruto-ai.opik.net
        |
        v
GitHub Pages public portal (Saruto-ai.portal)
        |
        |  black-hole loading animation, then redirect
        v
Tailscale Funnel HTTPS endpoint
        |
        v
Oracle Cloud VM — host loopback port 3000
        |
        v
Open WebUI container — port 8080
```

The public portal is not the AI backend. It hosts the loading page, branding assets, and the custom-domain declaration. The redirect target must be set to the real Tailscale Funnel HTTPS URL before the portal can forward users to the workspace.

**Current limitation:** the public `index.html` still contains the example value `https://YOUR-TAILSCALE-FUNNEL-HOST.ts.net`. With that placeholder, the page deliberately displays a configuration message and does not redirect. The real Funnel URL has not yet been installed in the public page.

### 2.2 AI request path

```text
User
  |
  v
Open WebUI
  |
  | OpenAI-compatible API request
  v
LiteLLM (http://litellm:4000/v1 inside Docker network)
  |
  +----> Google AI Studio / Gemini API
  |
  +----> OpenRouter model routes
```

The browser communicates with Open WebUI. Open WebUI calls LiteLLM over the private Docker network. LiteLLM selects the configured provider route and applies the fallback rules in `deploy/litellm_config.yaml`.

The provider API keys are loaded from environment variables. They are not placed in the browser or in the public portal.

### 2.3 Data path

- Open WebUI uses PostgreSQL for persistent application data and chat-related state.
- Open WebUI uses Qdrant for vector storage and knowledge-base retrieval.
- LiteLLM uses its own PostgreSQL database for its database-backed features, including virtual-key management.
- Docker named volumes preserve PostgreSQL, Qdrant, and Open WebUI data across container recreation.

### 2.4 Network boundaries

The current Compose configuration is designed to expose only host-loopback access for local diagnostics and reverse-proxy/Funnel forwarding:

- Open WebUI: `127.0.0.1:3000` on the host, mapped to container port `8080`.
- LiteLLM: `127.0.0.1:4000` on the host, mapped to container port `4000`.
- PostgreSQL: no host-published port.
- Qdrant: no host-published port.
- OpenClaw: not included in the current default Compose file.

Binding a service to loopback prevents direct LAN binding through that published port; it does not by itself make an application private when a public reverse proxy or Tailscale Funnel is configured. Open WebUI authentication and access policy remain essential.

## 3. Repository Layout and Responsibilities

### 3.1 Public repository: `Saruto-ai.portal`

The public repository contains the GitHub Pages landing portal. Its current structure is:

```text
Saruto-ai.portal/
├── assets/
│   ├── Black_hole.webm
│   └── Boundless.svg
├── CNAME
├── README.md
└── index.html
```

Responsibilities:

- Serve the Saruto AI Workspace-branded landing page through GitHub Pages.
- Display the black-hole animation and progress indicator.
- Declare `saruto-ai.opik.net` in the `CNAME` file.
- Redirect to the configured HTTPS Funnel URL after the loading sequence.

The public repository must not contain provider API keys, `.env` files, database credentials, OCI credentials, or OpenClaw gateway tokens.

### 3.2 Private deployment source

The deployment implementation is maintained in a separate private infrastructure repository and is intentionally not included in this public documentation project.

At a high level, that private source contains:

- Docker Compose definitions for the application and data services.
- A sanitized environment template and an installation helper.
- LiteLLM model-routing configuration.
- Database initialization and Oracle provisioning helpers.
- GitHub Actions workflows for secret scanning and static validation.
- An example configuration for the optional OpenClaw integration.

This public repository contains documentation only. It does not publish the private installer, real environment files, provider credentials, OCI configuration, or service data. Readers who want to reproduce the architecture must provide their own infrastructure, accounts, credentials, and deployment implementation.

### 3.3 Repository separation

The public portal, public documentation, and private deployment source have different trust boundaries. Only presentation assets and sanitized documentation belong in public repositories. Real `.env` files, provider credentials, OCI credentials, private keys, and service data must remain outside public version control.

## 4. Oracle Cloud Target Infrastructure

### 4.1 Intended compute target

The current OCI helper defaults to:

| Setting | Default |
|---|---|
| Shape | `VM.Standard.A1.Flex` |
| OCPUs | `2` |
| Memory | `12 GB` |
| Instance name | `ai-workspace-arm` |
| Public IPv4 | Disabled (`false`) |
| Capacity retry interval | `60 seconds` |
| Wait for instance state | Up to `1800 seconds` per launch attempt |

These are helper defaults, not a guarantee of Always Free eligibility, regional availability, quota, or zero cost. Confirm the current account limits, image, shape availability, boot-volume size, and pricing in the Oracle Console before creating an instance.

### 4.2 OCI helper requirements

`deploy/scripts/catch_ampere.sh` requires the OCI CLI to be installed and authenticated on the machine running the script. The OCI CLI configuration in `~/.oci/config` determines the active region. Export these values before running the helper:

```bash
export TENANCY_OCID="ocid1.tenancy.oc1..REPLACE_ME"
export COMPARTMENT_OCID="ocid1.compartment.oc1..REPLACE_ME"
export SUBNET_OCID="ocid1.subnet.oc1..REPLACE_ME"
export IMAGE_OCID="ocid1.image.oc1..REPLACE_ME"
export SSH_AUTHORIZED_KEYS_FILE="$HOME/.ssh/id_ed25519.pub"
```

Optional overrides include `SHAPE`, `OCPUS`, `MEMORY_GB`, `ASSIGN_PUBLIC_IP`, `INSTANCE_NAME`, `RETRY_SECONDS`, and `WAIT_SECONDS`.

### 4.3 Capacity retry behavior

The helper obtains the availability-domain list for the configured tenancy and current region, then tries each returned availability domain. Capacity-related launch failures cause it to continue to the next availability domain. If all listed domains are unavailable, it waits for `RETRY_SECONDS` and tries again.

The helper does **not** rotate through multiple OCI regions automatically. Change the region in the OCI CLI configuration and confirm the compartment, subnet, image, quotas, and permissions for that region before retrying.

The helper defaults to no public IP. Do not enable a public IP unless the subnet, security lists/NSGs, and SSH ingress rules have been deliberately configured. Keep OCI OCIDs and private credentials out of the repository.

## 5. Services and Data Architecture

### 5.1 Default Compose services

The current `deploy/docker-compose.yml` defines four default services:

| Service | Purpose | Host exposure | Persistent data |
|---|---|---|---|
| `open-webui` | Main chat and workspace interface | `127.0.0.1:3000` → container `8080` | `openwebui_data` and PostgreSQL |
| `litellm` | OpenAI-compatible model gateway | `127.0.0.1:4000` | LiteLLM PostgreSQL database |
| `postgres` | Application and LiteLLM relational databases | No published host port | `postgres_data` |
| `qdrant` | Vector database for knowledge retrieval | No published host port | `qdrant_data` |

All four services join the internal Docker bridge network named `ai-network`.

### 5.2 Open WebUI

Open WebUI is the user-facing application. The Compose file configures it to:

- Connect to LiteLLM at `http://litellm:4000/v1` over the Docker network.
- Authenticate to LiteLLM using `OPENWEBUI_LITELLM_KEY`, which is intended to be a restricted virtual key.
- Store application data in its Docker volume and PostgreSQL.
- Use Qdrant at `http://qdrant:6333` for vector storage.
- Keep public signup disabled by default through `ENABLE_SIGNUP=false`.

On a fresh installation, create and verify the first administrator account while the application is not publicly exposed. Confirm the signup and authentication behavior in the installed Open WebUI version before enabling external access.

### 5.3 LiteLLM

LiteLLM provides a unified OpenAI-compatible API endpoint for the model aliases in `deploy/litellm_config.yaml`. It uses:

- `LITELLM_MASTER_KEY` for administrative operations.
- `OPENWEBUI_LITELLM_KEY` for regular Open WebUI requests.
- PostgreSQL through `DATABASE_URL` for database-backed LiteLLM functionality.
- Provider keys from environment variables such as `GOOGLE_API_KEY` and `OPENROUTER_API_KEY`.

Do not configure Open WebUI with the LiteLLM master key. Generate a restricted virtual key with access only to the model aliases Open WebUI needs, and store that key in the private `.env` file.

### 5.4 PostgreSQL and database initialization

The environment template defines two database names:

- `POSTGRES_DB` defaults to `openwebui`.
- `POSTGRES_LITELLM_DB` defaults to `litellm`.

`postgres-init/01-create-litellm-db.sh` is intended to run during the first initialization of a new PostgreSQL data directory. It creates the separate LiteLLM database owned by the configured PostgreSQL application user.

**Deployment blocker to correct before first startup:** the PostgreSQL initialization script bind mount does not currently match the repository’s folder layout. Docker resolves relative bind-mount paths from the Compose file’s directory ([Compose application model](https://docs.docker.com/compose/intro/compose-application-model/)). Align the source path with the actual location of the initialization script and validate the rendered Compose configuration before initializing PostgreSQL.

The PostgreSQL image's initialization scripts run only when its data directory is initialized for the first time. Adding or correcting this script later does not automatically create the second database inside an already initialized volume; that requires a separate migration or database-creation step.

### 5.5 Qdrant

Qdrant stores vector embeddings used by knowledge-base retrieval. The current Compose file mounts `qdrant_data` and does not publish ports `6333` or `6334` to the host. Other services reach Qdrant through the internal Docker network. Keep it off the public interface.

### 5.6 Resource limits

The current default Compose limits are:

| Service | Memory limit |
|---|---:|
| PostgreSQL | `1 GB` |
| Qdrant | `2 GB` |
| LiteLLM | `1 GB` |
| Open WebUI | `4 GB` |
| **Total configured service limits** | **8 GB** |

These are upper limits for the containers, not measured consumption or a performance guarantee. A 12 GB VM must also reserve memory for Ubuntu, Docker, filesystem cache, and monitoring. Observe actual usage after deployment before adjusting limits or enabling optional services.

## 6. Model Routing and Provider Configuration

### 6.1 Current model aliases

The current `deploy/litellm_config.yaml` defines these aliases:

| Workspace mode | Primary alias target | Fallback target |
|---|---|---|
| Casual | Google `gemini-3.5-flash-lite` | OpenRouter `qwen3-coder:free` |
| Thinker | Google `gemini-3.5-flash-lite` | OpenRouter `qwen3-coder:free` |
| Coder | OpenRouter `qwen3-coder:free` | Google `gemini-3.5-flash-lite` |
| Agentic alias | OpenRouter `qwen3-coder:free` | Coder route and fallback |

The aliases are defined in LiteLLM, not in Open WebUI. Open WebUI should be configured to use the relevant aliases after LiteLLM is running and its restricted key has been created.

### 6.2 Important model-quality distinction

The current Thinker profile uses the same primary and fallback routes as Casual. It is therefore a cost-oriented profile, not a separately provisioned high-reasoning model. If a stronger reasoning model is selected later, update the LiteLLM configuration, verify provider availability and cost, and revise this manual.

The `agentic-primary` alias is only a LiteLLM route in the current configuration. It does not mean OpenClaw is already deployed or connected.

### 6.3 Provider credentials

The default model list actively uses:

- `GOOGLE_API_KEY`
- `OPENROUTER_API_KEY`

`GROQ_API_KEY` and `NVIDIA_API_KEY` remain optional environment entries in the current template but are not referenced by the current default model list. Do not generate or store credentials for providers that the deployment does not use.

Free-tier availability, account eligibility, regional access, model IDs, quotas, privacy terms, and provider routing can change. Recheck them in the provider dashboards immediately before deployment. A model route marked `:free` is not a promise of continuous availability or unlimited use.

### 6.4 LiteLLM settings

The current configuration uses two retries, a 60-second request timeout, and `drop_params: true`. Fallbacks are defined for Casual, Thinker, Coder, and the Agentic alias. These settings require runtime testing with the actual providers and models; static YAML parsing alone does not test them.

## 7. Environment Files and Secret Management

### 7.1 `.env.example` versus `.env`

`deploy/.env.example` is a sanitized template intended to be committed. It contains placeholders, not working credentials. The real `deploy/.env` is created on the Oracle VM and must remain untracked and private.

The repository `.gitignore` contains:

```gitignore
.env
.env.*
!.env.example
```

The exception allows `.env.example` to be committed. It is safe only while the file contains placeholders. `.gitignore` does not automatically untrack a file that was already committed.

### 7.2 Important environment variables

| Variable | Purpose |
|---|---|
| `POSTGRES_USER` | PostgreSQL application user |
| `POSTGRES_PASSWORD` | PostgreSQL password |
| `POSTGRES_DB` | Open WebUI database name |
| `POSTGRES_LITELLM_DB` | Separate LiteLLM database name |
| `LITELLM_MASTER_KEY` | LiteLLM administrator key |
| `OPENWEBUI_LITELLM_KEY` | Restricted LiteLLM virtual key for Open WebUI |
| `GOOGLE_API_KEY` | Google AI Studio provider credential |
| `OPENROUTER_API_KEY` | OpenRouter provider credential |
| `WEBUI_SECRET_KEY` | Open WebUI application secret |
| `ENABLE_SIGNUP` | Defaults to `false` |
| `OPENCLAW_GATEWAY_TOKEN` | Reserved for the optional OpenClaw integration |
| `OPENCLAW_LITELLM_KEY` | Restricted LiteLLM key intended for OpenClaw |

### 7.3 Generate secrets safely

Generate separate random values for each secret. For example:

```bash
openssl rand -hex 32
```

Use a separate value for the PostgreSQL password, LiteLLM master key, Open WebUI secret, and OpenClaw gateway token. Prefix the LiteLLM master key with `sk-` if required by the chosen configuration. Never reuse provider API keys as application secrets.

The installer sets restrictive permissions on `.env` (`chmod 600`). Preserve those permissions and avoid copying secrets into terminal transcripts, screenshots, issue comments, documentation, or chat.

### 7.4 Git line endings and exclusions

`.gitattributes` enforces LF line endings for shell scripts and YAML/JSON files:

```gitattributes
*.sh text eol=lf
*.yml text eol=lf
*.yaml text eol=lf
*.json text eol=lf
```

The expanded `.gitignore` also excludes OCI state, SSH directories, private keys/certificates, service data, database files, backups, logs, virtual environments, and editor/OS artifacts.

## 8. Deployment and Installation

### 8.1 Deployment prerequisites

The current `deploy/install.sh` does not install Docker. Before running it on the Oracle VM, install and start:

- Docker Engine.
- Docker Compose v2 plugin (`docker compose`, not the legacy `docker-compose` command).
- Git and the basic operating-system utilities required by the chosen administration workflow.

The VM must have access to the maintainer-controlled deployment source and the selected provider APIs. The deployment source is not included in this public documentation repository. Use a secure Git authentication method; do not embed a personal access token in a clone URL or shell history.

### 8.2 Prepare the environment

From the `deploy/` directory on the Oracle VM:

```bash
cp .env.example .env
chmod 600 .env
nano .env
```

Replace every `REPLACE_ME` entry with a unique secret or the appropriate provider credential. Keep `OPENWEBUI_LITELLM_KEY` as a restricted virtual key; do not substitute the LiteLLM master key for it.

### 8.3 Initial database and LiteLLM startup

The intended first-run sequence is to start PostgreSQL, Qdrant, and LiteLLM, create a restricted LiteLLM virtual key, write that key to `.env`, and then start the full stack. The PostgreSQL init-script bind-mount path noted in Section 5.4 must be corrected before using this sequence.

Example initial start command, after that path is corrected and the `.env` values are in place:

```bash
docker compose --env-file .env -f docker-compose.yml up -d postgres qdrant litellm
```

After LiteLLM is available, create a restricted virtual key with permissions for only the required model aliases. The project README contains an example request to the LiteLLM key-generation endpoint. Treat the returned key as a secret and place it in `OPENWEBUI_LITELLM_KEY` in `.env`.

### 8.4 Run the installer

The current installer performs these actions:

1. Locates `.env`, `.env.example`, and `docker-compose.yml` relative to `install.sh`.
2. If `.env` does not exist, copies the sanitized template, applies restrictive permissions, and exits so the operator can edit it.
3. Checks required environment variables for empty values and common template placeholders.
4. Checks Docker Engine availability, using `sudo` when available and required.
5. Requires Docker Compose v2.
6. Runs `docker compose config --quiet` as a preflight check.
7. Starts the default stack using `docker compose up -d --remove-orphans`.

Run it with:

```bash
chmod +x install.sh
./install.sh
```

The installer does not install Docker, provision the Oracle VM, configure Dynu, configure Tailscale, install anti-idle software, or schedule the warmup script.

**Maintainer note:** the installer’s missing-file diagnostic should be checked against the actual Compose filename before deployment.

### 8.5 First administrator and local checks

Keep Open WebUI private during the initial setup. Create the first administrator account and verify signup settings and authentication in the installed application version. Then check container status and logs before configuring any public access.

The expected host-local addresses are:

- Open WebUI: `http://127.0.0.1:3000`
- LiteLLM diagnostics: `http://127.0.0.1:4000`

These addresses are intended for local diagnostics or a local reverse proxy/Funnel connection, not direct public exposure.

## 9. Optional OpenClaw Agentic Integration

### 9.1 Intended role

OpenClaw is intended as an optional agentic capability, surfaced through the Open WebUI experience for trusted users who need agentic coding or multi-step task execution. It is not a replacement for the normal Casual, Thinker, or Coder chat routes.

### 9.2 Current repository state

The private repository currently contains `openclaw/openclaw.json.example`. It defines a local-mode gateway on port `18789`, token authentication, an enabled OpenAI-compatible chat-completions endpoint, and a LiteLLM provider pointing at `http://litellm:4000/v1` with the `coder-primary` model.

**Important:** the current default `deploy/docker-compose.yml` defines only PostgreSQL, Qdrant, LiteLLM, and Open WebUI. The current repository tree does not contain the optional OpenClaw Compose service/overlay. Therefore, the JSON example is not sufficient to deploy OpenClaw yet. A reviewed Compose service or optional profile, persistent state/workspace volumes, startup dependencies, and a restricted access path still need to be added and tested.

### 9.3 Security boundary

An OpenClaw Gateway token is an operator-level credential. Do not expose the gateway directly to the public Internet or make a shared, operator-privileged endpoint callable by every family account. Before enabling the feature:

- Add the service as an optional, separately reviewed deployment component.
- Keep the gateway host binding on loopback or internal-only networking.
- Use a separate restricted LiteLLM virtual key for OpenClaw.
- Restrict the Open WebUI model/connection to trusted operators.
- Review OpenClaw tool permissions, workspace access, filesystem access, and container isolation.
- Verify configuration-variable expansion against the exact OpenClaw version; JSON syntax validation does not prove that the application resolves environment placeholders.

## 10. Public Portal, Dynu Domain, and Remote Access

### 10.1 Public portal repository

The public repository is `Saruto-ai.portal`. It includes the `Black_hole.webm` animation, `Boundless.svg` logo, `index.html`, `README.md`, and a `CNAME` file containing:

```text
saruto-ai.opik.net
```

The page runs a ten-second loading sequence and then redirects to the configured HTTPS destination using `window.location.replace`. It respects the browser's reduced-motion preference.

### 10.2 Configure the real Funnel destination

Before the public portal can forward users, replace the placeholder in `index.html`:

```javascript
const FUNNEL_URL = 'https://YOUR-TAILSCALE-FUNNEL-HOST.ts.net';
```

with the actual Tailscale Funnel HTTPS URL for the deployed Open WebUI host. The current page checks for placeholder hostnames and stops with a configuration message rather than redirecting to an example address.

### 10.3 Dynu and GitHub Pages

The `CNAME` file declares the custom domain for GitHub Pages. Confirm that the DNS records in Dynu match GitHub Pages' current custom-domain instructions, that domain ownership is verified, and that HTTPS is enabled successfully in GitHub Pages. The presence of a `CNAME` file alone does not prove that DNS and TLS are configured correctly.

### 10.4 Tailscale Funnel security

Tailscale Funnel provides a public HTTPS entry point. It does not make the forwarded application private. The exposed Open WebUI instance must still require authentication, public signup must remain disabled after initial administrator setup, and the host firewall must not directly expose LiteLLM, Qdrant, PostgreSQL, or the OpenClaw gateway.

The Funnel should forward only to the intended Open WebUI listener. Do not forward the LiteLLM diagnostic port or database ports.

## 11. CI, Static Validation, and Security Scanning

### 11.1 Gitleaks workflow

`.github/workflows/gitleaks.yml` runs on pushes and pull requests targeting `main` or `master`, and can be triggered manually. It uses `actions/checkout@v6` with `fetch-depth: 0` and `gitleaks/gitleaks-action@v3`.

A separate full-history Gitleaks CLI scan was also run against the locally fetched repository references on 2026-12-07. It reported no findings and exited successfully. A secret scan only covers the commits and references available to that scan; it cannot erase or certify unreachable Git objects, old forks, or third-party clones. Previously exposed credentials must remain revoked even after history rewriting.

### 11.2 Deployment validation workflow

`.github/workflows/validate-deployment.yml` runs on pushes to `main`, pull requests, and manual dispatch. It uses GitHub's Ubuntu runner and performs static checks:

- Bash syntax checks for `deploy/install.sh`, `deploy/scripts/catch_ampere.sh`, `deploy/scripts/warmup.sh`, and `postgres-init/01-create-litellm-db.sh`.
- ShellCheck on those shell scripts.
- Docker Compose rendering with `docker compose config --quiet`.
- YAML parsing for `deploy/litellm_config.yaml`.
- JSON parsing for `openclaw/openclaw.json.example`.

The workflow does not start the services or contact provider APIs. It proves that the tested configuration parses and passes the listed static checks, not that deployment or runtime integration works.

### 11.3 Development and validation workflow

Static checks are run locally where the required tools are available and in GitHub Actions on a Linux runner. The automated workflow checks Bash syntax, ShellCheck findings, Docker Compose rendering, LiteLLM YAML parsing, and OpenClaw JSON syntax. Docker Compose rendering does not start the services.

These checks are intended to catch configuration and scripting errors before a cloud deployment. They are not substitutes for testing on the target Oracle VM.

### 11.4 Static checks versus runtime tests

Static validation does not test:

- Container image downloads or container startup.
- PostgreSQL initialization and creation of the LiteLLM database.
- Qdrant readiness, collections, or embedding operations.
- LiteLLM authentication, provider connectivity, quota, fallback behavior, or response quality.
- Open WebUI login, first-admin setup, chat persistence, or RAG retrieval.
- OpenClaw startup, tools, security policy, or Open WebUI connection.
- Tailscale Funnel, Dynu DNS, GitHub Pages custom-domain TLS, or access from a family device.

All of these require the Oracle VM and a controlled runtime deployment.

## 12. Operations, Known Issues, and Deployment Readiness

### 12.1 Persistent data and backups

The current named volumes are `postgres_data`, `qdrant_data`, and `openwebui_data`. Protect them as production data once the workspace is in use. Before updating images or changing database configuration, take consistent backups and verify that the backups can be restored.

No automated backup-and-restore workflow is currently present in the repository. Define a backup schedule, off-host destination, retention policy, and restore test before treating the system as set-and-forget.

### 12.2 Legacy warmup helper

A legacy warmup helper remains in the private deployment source, but the current installer does not schedule or execute it. The helper still uses an obsolete fixed path and an overly privileged LiteLLM credential. Do not enable it as-is. If warmup is retained, refactor it to use a restricted key, a repository-relative configuration path, proper error handling, and an explicit quota/cost policy.

### 12.3 Known corrections before deployment

The following items were identified from the current repository snapshot and should be resolved or consciously accepted before runtime deployment:

| Priority | Finding | Required action |
|---|---|---|
| Blocker | PostgreSQL initialization-script bind mount does not match the current repository folder layout. | Align the bind-mount source with the script location and re-run Compose validation. |
| Blocker for public redirect | Public `index.html` still uses the example Funnel hostname. | Set the actual production HTTPS Funnel URL after deployment. |
| OpenClaw pending | OpenClaw JSON example exists, but no OpenClaw service/overlay is present in the current repository tree or default Compose file. | Add and security-review the optional service before claiming the agentic tab is operational. |
| Security/operations | The legacy warmup helper uses an obsolete fixed path and an overly privileged LiteLLM credential. | Keep it disabled; refactor to use a restricted key and explicit quota policy, or remove it. |
| Minor | Installer's missing-file error text says `docker-compose.yaml`, while the actual file is `docker-compose.yml`. | Correct the diagnostic message. |
| Production hardening | LiteLLM and Open WebUI use rolling `main-latest`/`main` image tags in the current environment template. | Pin tested versions or image digests before long-term production use. |
| Documentation | The public portal README currently describes the site as a completed loading-only project, while the intended architecture uses it as a redirect to the workspace. | Update the public README so its description matches the intended version 2.0 behavior. |
| Operations | No automated backup/restore workflow is present. | Define and test backups before storing important family data. |

### 12.4 Deployment sequence

The planned deployment order is:

1. Confirm Oracle account eligibility, region, quotas, image, network, and shape settings.
2. Provision the Oracle ARM VM using the reviewed helper or Oracle Console.
3. Secure SSH access and apply operating-system updates.
4. Install Docker Engine and the Compose v2 plugin.
5. Clone the private infrastructure repository securely.
6. Correct the PostgreSQL init-script mount path and any other pre-deployment blockers.
7. Create `.env` from the sanitized template and generate unique secrets.
8. Start PostgreSQL, Qdrant, and LiteLLM; create the restricted Open WebUI LiteLLM virtual key.
9. Start the default Compose stack using `install.sh`.
10. Configure the first administrator and test local login, chat, database persistence, retrieval, provider routes, and logs.
11. Configure Tailscale Funnel and verify the public access policy.
12. Update the public portal's Funnel destination and verify `saruto-ai.opik.net` from an external device.
13. Complete backup/restore tests and document the actual deployed versions and results.
14. Add OpenClaw only after its deployment overlay, gateway security boundary, and Open WebUI access restrictions are ready.

### 12.5 Current readiness snapshot — 2026-12-07

| Area | Current status |
|---|---|
| Repository separation | Present in GitHub |
| Sanitized `.env.example` | Present in private repository |
| `.gitignore` and `.gitattributes` | Present in private repository |
| Gitleaks workflow | Present; successful run observed |
| Local full-history Gitleaks scan | No leaks reported in scanned reachable history |
| Deployment validation workflow | Present; successful run observed |
| Bash syntax and ShellCheck | Passed in the reported local checks |
| LiteLLM YAML and OpenClaw JSON parsing | Passed |
| Docker Compose config rendering | Passed in GitHub Actions |
| Oracle VM | Not yet provisioned |
| Container runtime | Not yet verified |
| Provider API calls and fallbacks | Not yet verified |
| PostgreSQL/Qdrant/Open WebUI runtime | Not yet verified |
| OpenClaw service deployment | Pending |
| Tailscale Funnel and Dynu public access | Pending |
| Automated backups and restore test | Pending |

### 12.6 Glossary

- **API:** Application Programming Interface.
- **Compose:** Docker's declarative multi-container application format and command-line tool.
- **Funnel:** Tailscale feature that exposes a local service through a public HTTPS endpoint.
- **LiteLLM:** A model gateway that provides a unified API interface to model providers.
- **OCPU:** Oracle Cloud's CPU allocation unit for supported compute shapes.
- **OCI:** Oracle Cloud Infrastructure.
- **Open WebUI:** The user-facing AI chat/workspace application.
- **Qdrant:** Vector database used for similarity search and retrieval.
- **RAG:** Retrieval-Augmented Generation.
- **Virtual key:** A restricted LiteLLM API credential with defined model access.

---

**End of Saruto AI Workspace Public Manual — Version 2.0.0**
