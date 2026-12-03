# Vii Gateway

An LTI 1.3 tool that connects **Canvas LMS** to **Vii (VAuLT)**, the Virtual/Augmented Learning Tool.

- Instructors add a Vii experience (quest) to a Canvas course as a graded assignment.
- Students open it in Canvas, scan a QR code with the VAuLT iOS app, and play. No separate Vii login is needed.
- Each finished attempt is sent back to the Canvas gradebook with the student's work, readable in SpeedGrader.

Built by BCIT COMP 4800 Group 6 (Fall 2026) with CoCo Refactoring Agency. It works together with the `bcit` branch of
[coco-refactors/vii](https://github.com/coco-refactors/vii/tree/bcit) (Vii server and iOS app).

## How it works

```text
 Canvas ──(1) LTI 1.3 launch──────────────▶ Gateway ──(2) experiences, attempt state──▶ Vii server
   ▲                                          │  ▲
   │                               (3) QR code│  │(4) redeem launch code
   │                                          ▼  │
   │                                       VAuLT iOS app ──(5) plays, records attempt──▶ Vii server
   │                                                                                        │
   └──────(7) score + submission (AGS)──── Gateway ◀──(6) signed attempt hook──────────────┘
```

1. Canvas launches the gateway (OIDC login, then a signed `id_token`). The gateway verifies it and finds the
   experience for the link: the `quest_id` custom parameter set by Deep Linking, or the experience an
   instructor chose for the link.
2. The gateway reads the experience list and the student's latest attempt from Vii (`/gateway/*`, protected
   by a shared API key).
3. The launch page shows a QR code holding a single-use launch code (valid for 10 minutes).
4. The app exchanges the code at `POST /api/launch/redeem`. The gateway logs the student into Vii as
   `canvas_<Canvas user id>` (the account is created on first use) and returns the launch reference.
5. The app starts the attempt in Vii with that launch reference.
6. When the attempt starts or finishes, Vii sends a signed hook to `POST /api/hooks/vii/attempt`.
7. The gateway posts the score (scaled to the assignment's points) and the student's work to Canvas through
   Assignment and Grade Services.

Instructors also get a roster button (Canvas Names and Role Provisioning Services). It shows user ids and
roles only.

## Requirements

- Node.js 20 or later
- A public HTTPS URL for the gateway, because Canvas only launches HTTPS tools. In development use
  [Cloudflare Tunnel](https://developers.cloudflare.com/cloudflare-one/connections/connect-networks/) (`cloudflared`) or ngrok.
- A Canvas account where you can create Developer Keys (admin)
- A running Vii server from the `bcit` branch, with the quest attempt migration applied

## 1. Run the gateway locally

```bash
npm install
cp .env.example .env
```

Start a tunnel to get the public URL (it changes every time a quick tunnel restarts):

```bash
cloudflared tunnel --url http://localhost:3000
# -> https://<generated-name>.trycloudflare.com
```

In `.env`, set at least:

| Variable | Value |
|---|---|
| `GATEWAY_PUBLIC_URL` | The tunnel URL, with no trailing slash |
| `VAULT_API_URL` | The Vii server, e.g. `http://localhost:80` |
| `VII_GATEWAY_KEY` | A new random secret (32+ characters) |
| `VII_HOOK_SECRET` | A different random secret (32+ characters) |

Generate each secret with:

```bash
node -e "console.log(require('crypto').randomBytes(32).toString('base64url'))"
```

Then start the gateway:

```bash
npm run dev     # restarts on file changes
# or
npm start
```

Check it:

- `http://localhost:3000/api/health` should return `{"status":"ok",...}`
- `https://<tunnel>/lti/config.json` should show the tool configuration with your tunnel URL

The `LTI_*` values come from Canvas in the next step. Until they are set, the start-up log and the landing
page say `Canvas platform registered: NO`.

## 2. Register the tool in Canvas

### Create the Developer Key

1. In Canvas, go to **Admin > (account) > Developer Keys > + Developer Key > + LTI Key**.
2. Set **Method** to **Enter URL**, and enter `https://<GATEWAY_PUBLIC_URL>/lti/config.json`.
3. Set **Redirect URIs** to `https://<GATEWAY_PUBLIC_URL>/lti/launch`.
4. Give the key a name and save it, then switch its **State** to **ON**.
5. Copy the **Client ID**: the number in the *Details* column of the key list.

The configuration asks for these:

- **Placements:**
  - *Assignment Selection* and *Link Selection* (Deep Linking: the instructor picks the experience)
  - *Course Navigation*
- **Scopes:** AGS line item, score and result, and NRPS membership.
- **Privacy level:** *anonymous*, so Canvas sends no names or emails.

### Install the tool and get the Deployment ID

1. Open **Settings > Apps > View App Configurations > + App** in the account or course.
2. Choose **Configuration Type: By Client ID**, paste the Client ID, and install.
3. Click the tool's gear icon, choose **Deployment Id**, and copy the value.

### Put the values in `.env` and restart

```dotenv
LTI_ISSUER=https://canvas.instructure.com
LTI_CLIENT_ID=<Client ID>
LTI_DEPLOYMENT_ID=<Deployment ID>
LTI_AUTH_LOGIN_URL=https://sso.canvaslms.com/api/lti/authorize_redirect
LTI_AUTH_TOKEN_URL=https://sso.canvaslms.com/login/oauth2/token
LTI_JWKS_URL=https://sso.canvaslms.com/api/lti/security/jwks
```

These are the Canvas Cloud values. For self-hosted Canvas, use `https://<your-canvas-host>/...` with the same
paths. If the issuer is wrong, a launch fails and the log shows `iss: ...`. Decode a real `id_token` to
confirm the issuer.

> When the tunnel URL changes, update `GATEWAY_PUBLIC_URL`, restart the gateway, and edit the Developer Key
> so it uses the new `config.json` URL and redirect URI.

### Use it in a course

- **Graded assignment (recommended):** create an assignment, set **Submission type** to **External Tool**,
  choose the tool, and pick an experience. Canvas creates the gradebook column (`DEFAULT_POINTS_POSSIBLE`
  points by default; you can change it in Canvas).
- **Course navigation link:** the first time an instructor opens it, they choose the experience for that link.
  This link has no gradebook column, so students should use an assignment for grades.

## 3. Connect Vii

Set these on the Vii server (`vault_web`, see its README for details) and recreate the `vault` container:

| Vii variable | Must equal |
|---|---|
| `GATEWAY_API_KEY` | the gateway's `VII_GATEWAY_KEY` |
| `GATEWAY_HOOK_SECRET` | the gateway's `VII_HOOK_SECRET` |
| `GATEWAY_HOOK_URL` | `<GATEWAY_PUBLIC_URL>/api/hooks/vii/attempt` |

Then on the Vii side:

- Apply `Database/migrations/create_quest_attempt.sql`.
- Schedule `php yii gateway-hook/resend 50` to run every minute, so hooks that failed (for example while the
  gateway or Canvas was down) are retried.

How the two sides respond:

- If either secret is missing or shorter than 32 characters, both sides refuse the calls (they fail closed).
- The gateway answers a hook with:
  - `2xx` when the result is in Canvas
  - `503` when the failure is temporary, so Vii retries
  - `4xx` when it is permanent: bad signature, unknown or expired launch, wrong user or experience, or Canvas
    rejected the score

## 4. Run with Docker

```bash
docker build -t vii-gateway .
docker run -d --name vii-gateway -p 3000:3000 --env-file .env -v vii-gateway-data:/data vii-gateway
```

In the env file you pass to Docker, set `DATA_DIR=/data` (or remove the line) so the data lands in the volume.

## Environment variables

`.env.example` lists all of them with comments.

| Variable | Default | Purpose |
|---|---|---|
| `PORT` | `3000` | HTTP port |
| `GATEWAY_PUBLIC_URL` | `http://localhost:<PORT>` | Public HTTPS URL. Every LTI URL and the QR link are built from it. |
| `VAULT_API_URL` | `http://localhost:80` | Vii server base URL |
| `DATA_DIR` | `./data` | Where the store and the tool key are kept. Mount a volume here. |
| `VII_GATEWAY_KEY` | *(required)* | Sent to Vii as `X-Gateway-Key` |
| `VII_HOOK_SECRET` | *(required)* | Verifies `X-Vii-Signature` on hooks |
| `VII_CATALOG_CACHE_SEC` | `60` | How long the Vii experience list is cached |
| `LTI_ISSUER` | *(required)* | Canvas `iss` |
| `LTI_CLIENT_ID` | *(required)* | Developer Key Client ID |
| `LTI_DEPLOYMENT_ID` | *(required)* | Deployment ID of the installed tool |
| `LTI_AUTH_LOGIN_URL` | *(required)* | Canvas OIDC authorization endpoint |
| `LTI_AUTH_TOKEN_URL` | *(required for grades and roster)* | Canvas OAuth2 token endpoint |
| `LTI_JWKS_URL` | *(required)* | Canvas public keys |
| `LTI_TOKEN_AUDIENCE` | `LTI_AUTH_TOKEN_URL` | Only if Canvas expects a different `aud` for token requests |
| `LTI_PRIVATE_KEY` | *(generated)* | Tool private key (PKCS#8 PEM, `\n` for newlines). If unset, one is generated in `DATA_DIR/keys`. |
| `LTI_KEY_ID` | `vault-lti-key-1` | `kid` of the tool key |
| `SUBMISSION_FORMAT` | `text` | How the attempt's work reaches Canvas: `text` (new text submission), `comment`, or `none` |
| `PRESERVE_INSTRUCTOR_GRADE` | `true` | Keep a grade the instructor set by hand |
| `DEFAULT_POINTS_POSSIBLE` | `100` | Points of the gradebook column created through Deep Linking |
| `MAX_SUBMISSION_CHARS` | `20000` | Maximum size of the submission text |
| `FRAME_ANCESTORS` | Canvas and the registered issuer | Extra origins allowed to embed the pages |
| `CORS_ORIGINS` | *(none)* | Cross-origin browser callers of `/api` |
| `SESSION_TTL_HOURS` | `24` | Lifetime of a launch session (hooks for older launches are refused) |
| `LAUNCH_CODE_TTL_SEC` | `600` | Lifetime of a QR launch code |
| `DEEP_LINK_TTL_SEC` | `600` | Time an instructor has to pick an experience |
| `LOGIN_STATE_TTL_SEC` | `600` | Time between the OIDC login and the launch |
| `LTI_CLOCK_TOLERANCE_SEC` | `10` | Clock skew allowed on `id_token` times |
| `LTI_MAX_TOKEN_AGE_SEC` | `300` | Maximum `id_token` age |

## Endpoints

| Method and path | Called by | Purpose |
|---|---|---|
| `GET /` | browser | Status page (shows no secrets) |
| `GET /lti/config.json` | Canvas admin | Tool configuration for the Developer Key |
| `GET /lti/jwks` | Canvas | Tool public key |
| `GET`, `POST /lti/login` | Canvas | OIDC login initiation |
| `POST /lti/launch` | Canvas | Launch (resource link or Deep Linking request) |
| `POST /lti/select-quest` | instructor | Choose the experience for a course navigation link |
| `POST /lti/deep-link/select` | instructor | Return the chosen experience to Canvas |
| `GET /launch/m` | phone camera | QR link page with an "Open in VAuLT" button (`vault://launch?...`) |
| `POST /api/launch/redeem` | iOS app | Exchange the launch code for a Vii login and launch reference |
| `POST /api/hooks/vii/attempt` | Vii server | Signed attempt hook |
| `GET /api/status/:token` | launch page | Polls the latest attempt |
| `GET /api/roster/:token` | launch page (instructor) | Course roster: user id, role, Vii username |
| `GET /api/health` | monitoring | Health check |

## Data and privacy

- **What is stored:** everything lives in `DATA_DIR/gateway-store.json`, a single-process JSON store:
  - short-lived launch sessions, launch codes, login states and Deep Linking selections
  - the link-to-experience mappings
- **What is never stored:** no names, emails, course or assignment titles, scores, or student answers. A
  session holds only the opaque Canvas user id, role, experience, Vii username, the AGS/NRPS URLs from the
  launch, and the ids of attempts already sent to Canvas.
- **Logs:** user ids in logs are hashed (`u:xxxxxxxxxx`), and claims, URLs and emails are redacted
  (`src/utils/redact.js`).
- **Tool key:** `DATA_DIR/keys/lti-private.pem`. Keep `DATA_DIR` on a volume so the published key does not
  change.
- **Future database:** `schema.sql` is the planned MariaDB layout for running more than one instance. It is
  not used yet.

## Project structure

```text
src/
  index.js                  Express app, routes, housekeeping timer
  config.js                 Environment variables
  middleware/               Security headers (CSP frame-ancestors for the Canvas iframe)
  routes/
    lti.js                  Tool config, JWKS, OIDC login, launch, experience picker, Deep Linking
    api.js                  Health, status polling, launch code redeem, Vii hooks, roster
    mobile.js               QR link page (/launch/m)
  services/
    ltiValidator.js         id_token verification and claim parsing
    ltiState.js             OIDC state and nonce
    jwksClient.js           Canvas public keys (cached, refreshed on key rotation)
    keyStore.js             Tool key pair and JWKS
    platformRegistry.js     Canvas registration from env
    deepLinking.js          Deep Linking transactions and signed response
    canvasToken.js          Canvas service tokens (client credentials + JWT assertion)
    gradeService.js         Scores and submissions (AGS)
    submissionRenderer.js   Readable attempt record for SpeedGrader
    nrpsService.js          Course roster (NRPS)
    vaultClient.js          Calls to the Vii server
    hookVerifier.js         Vii hook signature check
    sessionStore.js         Launch sessions, launch codes, link mappings
    storage.js              JSON file store
    ltiErrors.js            Launch error page
  utils/                    HTML escaping and templates, log redaction
  views/                    Launch page and experience picker templates
```

## Team

BCIT COMP 4800 Group 6 (Fall 2026), in collaboration with CoCo Refactoring Agency.
