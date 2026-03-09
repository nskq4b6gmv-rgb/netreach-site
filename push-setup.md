---
layout: default
title: Push Notification Setup
permalink: /push-setup
---

# Developer Push Notification Setup

NetReach measures end-to-end APNs push delivery latency. To use push monitoring, you need to send pushes from your own backend using the script provided in this repo.

---

## Prerequisites

- A Mac with Xcode (to obtain your APNs key)
- Python 3.9+
- Your NetReach device token (shown in the app's Dashboard banner — tap to copy)

---

## Step 1 — Create an APNs Key in App Store Connect

1. Sign in to [App Store Connect](https://appstoreconnect.apple.com)
2. Go to **Users and Access → Integrations → Keys**
3. Under **In-House Apps / App Store Connect API**, switch to the **Apple Push Notifications service (APNs)** section by visiting: [developer.apple.com/account/resources/authkeys/list](https://developer.apple.com/account/resources/authkeys/list)
4. Click **+** → name it (e.g. "NetReach Push Key") → enable **Apple Push Notifications service (APNs)**
5. Click **Continue → Register**
6. **Download the `.p8` file immediately** — you can only download it once
7. Note your **Key ID** (10 characters, shown next to the key) and your **Team ID** (shown in the top-right of the developer portal)

---

## Step 2 — Install Dependencies

```bash
pip install "httpx[http2]" pyjwt cryptography
```

---

## Step 3 — Configure the Script

Place your `.p8` file in the same directory as `apns_push_backend.py`, then set the following environment variables (or edit the `CONFIG` block at the top of the script directly):

```bash
export APNS_KEY_ID="YOUR_KEY_ID"        # 10-char Key ID from step 1
export APNS_TEAM_ID="YOUR_TEAM_ID"      # 10-char Team ID from developer portal
export APNS_KEY_FILE="AuthKey_XXXX.p8"  # filename of your downloaded .p8
export DEVICE_TOKEN="YOUR_DEVICE_TOKEN" # copied from NetReach Dashboard
```

---

## Step 4 — Run

**Sandbox (development builds):**
```bash
python apns_push_backend.py --count 10 --interval 30
```

**Production (App Store / TestFlight builds):**
```bash
python apns_push_backend.py --count 10 --interval 30 --env production
```

**Multiple devices:**
```bash
python apns_push_backend.py --tokens TOKEN_A TOKEN_B --count 20 --interval 10
```

**Or via environment variable:**
```bash
DEVICE_TOKENS=TOKEN_A,TOKEN_B python apns_push_backend.py --count 20 --interval 10
```

---

## Push Modes

| Flag | Behaviour |
|---|---|
| *(default)* | Sends `--count` pushes with `--interval` seconds between each |
| `--mode once` | Sends a single push and exits |
| `--mode schedule` | Runs indefinitely at the configured interval |
| `--mode interactive` | Prompts for confirmation before each push |
| `--mode burst` | Sends `--count` pushes as fast as possible |

---

## Payload Format

The script sends this APNs payload:

```json
{
  "aps": {
    "alert": { "title": "NetReach Ping", "body": "Ping #1" },
    "content-available": 1
  },
  "ping_id": "uuid-v4",
  "sequence": 1,
  "server_sent_at": "2026-03-09T10:30:00.123Z",
  "mode": "scheduled"
}
```

NetReach reads `server_sent_at` on receipt to compute delivery latency and uses `sequence` to detect missed pushes.

---

## Sandbox vs Production

| Build type | Environment flag | APNs host |
|---|---|---|
| Xcode / development | *(default)* | `api.sandbox.push.apple.com` |
| TestFlight | `--env production` | `api.push.apple.com` |
| App Store | `--env production` | `api.push.apple.com` |

A token issued by a sandbox build will not work against the production APNs host and vice versa.

---

## Troubleshooting

**`BadDeviceToken`** — Token was copied incorrectly, or you're sending to the wrong environment (sandbox vs production).

**`Unregistered`** — The app was deleted from the device, or the token expired. Reinstall the app and copy the new token.

**No pushes appear in NetReach but the script shows success** — The app may be in background and iOS is batching silent pushes (priority 5). Try sending from the foreground, or set `apns-priority: 10` in the payload for testing.

**Push latency is 0 or negative** — The device clock and backend clock are out of sync. Ensure your backend system clock is accurate (NTP-synced).
