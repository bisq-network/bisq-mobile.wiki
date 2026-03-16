# Bisq2 Trusted Node

This guide walks you through setting up a headless Bisq2 Trusted Node — a background process (no Desktop UI) that your Bisq Connect mobile app connects to for trading on the Bisq Easy network. This is ideal for always-on servers, home setups, or running dedicated nodes for different users.

> Looking for the simpler Desktop pairing? See: [Bisq Connect Guide — Pair with Bisq2 Desktop](https://github.com/bisq-network/bisq-mobile/wiki/How-to-use-Bisq-Connect#a-pair-with-bisq2-desktop)

---

## What You Need

- A computer or server (Linux, macOS, or Windows)
- **Java 22** installed ([Download here](https://www.azul.com/downloads/?version=java-22&show-old-builds=true#zulu))
- **Git** installed
- Familiarity with the terminal / command line

> **Note:** Currently, the trusted node (API app) is distributed as part of the Bisq2 source code and must be built from source. A standalone package is not yet available.

---

## Step 1: Clone and Build Bisq2 API module

### Clone and setup

```bash
git clone https://github.com/bisq-network/bisq2.git
cd bisq2
git submodule init
git submodule update
```

### Build

Each Bisq Connect release is prepared to work against a specific version of Bisq2. Before building, you need to switch to the branch prepared for Bisq Connect.

#### Recommended: Bisq2 v2.1.10 (use `api-app`)

Bisq Connect 0.2.2 is optimized for Bisq2 v2.1.10. This version uses the newer `api-app` module (which replaces the older `http-api-app`).

```bash
git checkout for-mobile-based-on-2.1.10
./gradlew apps:api-app:clean apps:api-app:installDist
```

The build output will be at:
```
apps/api-app/build/install/api-app/
```

#### Alternative: Bisq2 v2.1.8 (use `http-api-app`)

Bisq Connect is also compatible with Bisq2 v2.1.8, however some bugs that have been fixed in v2.1.10 will still be present. If you prefer to use v2.1.8, note that the module is called `http-api-app` (the older name):

```bash
git checkout for-mobile-based-on-2.1.8
./gradlew apps:http-api-app:clean apps:http-api-app:installDist
```

The build output will be at:
```
apps/http-api-app/build/install/http-api-app/
```

> **Note:** If using v2.1.8, replace all references to `api-app` in the rest of this guide with `http-api-app`.

---

## Step 2: Choose Your Connection Mode

Before configuring, decide how your mobile device will connect. There are several configurations across two transport types (Clearnet and Tor), varying by TLS encryption, session handling, authorization, and Tor client auth.

### Clearnet Scenarios (LAN / same WiFi)

| ID | TLS | Sessions | Auth | Real Devices | Description |
|---|---|---|---|---|---|
| **C1** | Off | Off | Off | Emulator only | Plain HTTP, no security. For local dev/testing only. |
| **C2** | Off | On | On | Emulator only | HTTP with session tokens and auth headers. Dev/testing only. |
| **C3** | On | Off | Off | Yes | HTTPS with certificate pinning. Encrypted but no session management. |
| **C4** | On | On | On | Yes | Full clearnet security: HTTPS + sessions + auth. **Recommended for LAN.** |
| **C5** | On | On (no expiry) | On | Yes | Same as C4 but sessions never expire (TTL=-1). Convenient for always-on setups. |

> **Why are C1 and C2 emulator-only?** Real mobile devices on your WiFi cannot reach `localhost` — the node must bind to all network interfaces (`0.0.0.0`). When bound this way, session tokens travel over your local network in cleartext, so TLS is enforced. On an emulator, the app runs on the same machine as the node, so `localhost` works and TLS is optional.

### Tor Scenarios (remote access / maximum privacy)

| ID | TLS | Sessions | Auth | Tor Client Auth | Description |
|---|---|---|---|---|---|
| **T1** | Off | Off | Off | Off | Plain Tor onion service, no extra security. Tor encryption only. |
| **T2** | Off | On | On | Off | Tor + session tokens + auth headers. |
| **T3** | Off | Off | Off | On | Tor + client auth secret (embedded in QR / pairing token). Only authorized devices can reach the onion service. |
| **T4** | Off | On | On | On | Tor + sessions + auth + client auth. **Recommended for production.** |
| <del>**T5**</del> | <del>On</del> | <del>On</del> | <del>On</del> | <del>On</del> | Full lockdown: TLS over Tor + everything else. **Not yet implemented.** |

### Quick Comparison

| | Speed | Privacy | Works Remotely | Real Device Support | Recommended For |
|---|---|---|---|---|---|
| **C1–C2** | Fast | None | No | Emulator only | Development / testing |
| **C3** | Fast | Good | No | Yes (Android + iOS) | Quick LAN setup |
| **C4–C5** | Fast | Good | No | Yes (Android + iOS) | **Daily home use** |
| **T1–T2** | Slower | High | Yes | Yes (Android + iOS) | Basic remote access |
| **T3** | Slower | Very High | Yes | Yes (Android + iOS) | Restricted remote access |
| **T4** | Slower | Maximum | Yes | Yes (Android + iOS) | **Recommended setup** |
| **T5** | Slower | Maximum | Yes | Not yet available | Future |

> **Our recommendation:** Use **C4** (LAN + TLS + sessions) for home use and **T4** (Tor + sessions + client auth) for remote / production / everywhere use. Both provide strong security with good usability.

---

## Step 3: Configure Your Node

The configuration file is located at:
```
bisq2/apps/api-app/src/main/resources/api_app.conf
```

> **v2.1.8 users:** The config file is at `bisq2/apps/http-api-app/src/main/resources/http_api_app.conf` instead.

Edit the `websocket` section based on your chosen mode. Below are the three main profiles:

### Profile A: Quick Start (LAN, no TLS)

The fastest way to test. Only use on a trusted home network.

```hocon
websocket = {
    enabled = true
    includeRestApi = true
    server = {
        protocol = "http://"
        host = "localhost"
        port = 8090
    }
    localhostOnly = false          # Allow LAN devices to connect
    publishOnionService = false    # No Tor
    tlsRequired = false            # No encryption
    supportedAuth = [""]
    password = ""                  # TLS keystore password — leave empty when TLS is off
}

pairing = {
    enabled = true
    writePairingQrCodeToDisk = true
}
```

> **Warning:** Without TLS, session tokens are sent in cleartext over your local network. Only use this on a private, trusted WiFi network for testing purposes.

### Profile B: LAN + TLS (Recommended for home use)

Encrypted connections with certificate pinning. Your mobile app will verify the server's identity via a SHA-256 fingerprint embedded in the QR code.

```hocon
websocket = {
    enabled = true
    includeRestApi = true
    server = {
        protocol = "http://"       # Auto-upgraded to https:// when TLS is enabled
        host = "localhost"         # LAN IP is auto-detected; set manually if detection fails
        port = 8090
    }
    localhostOnly = false          # Allow LAN devices to connect
    publishOnionService = false    # No Tor
    tlsRequired = true             # Enable TLS
    tlsKeyStorePassword = "changeme_min8chars"    # TLS certificate keystore password (min 8 chars, clearnet only — not needed for Tor)
    tlsKeyStoreSan = ["127.0.0.1", "localhost", "192.168.1.100"]  # Add your LAN IP here!
    supportedAuth = [""]
    password = ""                  # TLS keystore password — leave empty when TLS is off
}

pairing = {
    enabled = true
    writePairingQrCodeToDisk = true
}
```

**Important:** Add your computer's LAN IP address to the `tlsKeyStoreSan` list. The self-signed certificate will include these addresses as Subject Alternative Names, and the mobile app verifies the connection against them.

To find your LAN IP:

**Linux:**
```bash
hostname -I | awk '{print $1}'
```

**macOS:**
```bash
ipconfig getifaddr en0
```

**Windows:**
```cmd
ipconfig
```
(Look for "IPv4 Address" under your active network adapter, e.g. `192.168.1.100`)

### Profile C: Tor (Recommended for remote access)

Maximum privacy. Your node publishes a Tor onion service and the mobile app connects through Tor automatically.

```hocon
websocket = {
    enabled = true
    includeRestApi = true
    server = {
        protocol = "http://"
        host = "localhost"
        port = 8090
    }
    localhostOnly = false
    publishOnionService = true     # Publish a Tor hidden service
    tlsRequired = false            # Not needed over Tor (already encrypted)
    supportedAuth = [""]
    password = ""                  # TLS keystore password — not needed for Tor
}

pairing = {
    enabled = true
    writePairingQrCodeToDisk = true
}
```

The node will automatically:
1. Bootstrap Tor (2–5 minutes on first run)
2. Generate a `.onion` address
3. Embed the onion address in the pairing QR code / pairing token

> **Advanced:** For even stronger security, you can enable **Tor v3 client authentication**. This restricts your onion service so that only devices with the auth secret (embedded in the QR code) can connect. This is configured on the Tor level and is beyond the scope of this basic guide.

---

## Step 4: Start Your Trusted Node

### Manual start

```bash
JAVA_OPTS="-Dapplication.appName=bisq2_http_prod \
    -Dapplication.devMode=false \
    -Dapplication.network.supportedTransportTypes.0=TOR" \
    apps/api-app/build/install/api-app/bin/api-app
```

For LAN-only (no Tor):
```bash
JAVA_OPTS="-Dapplication.appName=bisq2_http_prod \
    -Dapplication.devMode=false \
    -Dapplication.network.supportedTransportTypes.0=CLEAR" \
    apps/api-app/build/install/api-app/bin/api-app
```

> **v2.1.8 users:** Replace `api-app` with `http-api-app` in the paths above (e.g. `apps/http-api-app/build/install/http-api-app/bin/http-api-app`).

**What happens next:**
1. The node starts up and joins the Bisq Easy p2p network
2. If using Tor: Tor bootstraps (2–5 minutes the first time) and your onion address is generated
3. The WebSocket server starts on the configured port (default: 8090)
4. A **pairing QR code** is generated (and saved to disk as a **pairing token**)

**Keep this terminal window open** — your node needs to stay running for your mobile app to connect.

---

## Step 5: Find Your Pairing QR Code / Pairing Token

The QR code is your single trust anchor — it contains everything your mobile app needs to connect securely:
- The WebSocket URL (LAN IP or `.onion` address)
- A TLS certificate fingerprint (if TLS is enabled)
- A Tor client auth secret (if client auth is enabled)
- A one-time pairing code (expires after 5 minutes)

If `writePairingQrCodeToDisk = true` in your config, the QR code data is written to:

**Linux:**
```bash
cat ~/.local/share/<appName>/pairing_qr_code.txt
```

**macOS:**
```bash
cat ~/Library/Application\ Support/<appName>/pairing_qr_code.txt
```

**Windows:**
```cmd
type %USERPROFILE%\.local\share\<appName>\pairing_qr_code.txt
```

Replace `<appName>` with your configured app name (e.g. `bisq2_http_prod`).

This file contains a Base64-encoded string. You can:
- Convert it to a scannable QR code image using any QR code generator tool, or
- Transfer the string to the mobile device and paste it directly in the app

> **Security note:** The pairing QR code expires after **5 minutes**. The node generates a new one periodically or when the previous token has been used. If the code expires or is no longer valid, you will find the new one in the same file.

**Next step:** Go to [Pair Your Mobile Device](https://github.com/bisq-network/bisq-mobile/wiki/How-to-use-Bisq-Connect#pair-your-mobile-device) in the main Bisq Connect Guide.

---

## Troubleshooting

### "Port 8090 already in use"

- Another program is using port 8090
- Edit `api_app.conf` (or `http_api_app.conf` for v2.1.8) and change `port = 8090` to another port (e.g. `8091`)
- Rebuild and restart your trusted node
- Generate a new QR code (the port is embedded in it)

### "Tor bootstrap timeout" (on trusted node)

- Tor takes 2–5 minutes to bootstrap the first time
- Check your internet connection
- Make sure ports are not blocked by your firewall
- Check the node's terminal output for error messages

### General troubleshooting

See the [Troubleshooting section](https://github.com/bisq-network/bisq-mobile/wiki/How-to-use-Bisq-Connect#troubleshooting) in the main Bisq Connect Guide.

---

## Advanced: Running Multiple Nodes

If you want to serve multiple users (e.g., family members), run **separate node instances** with different app names and ports. This is recommended because a paired device has control over all profiles on its node instance (except the first profile).

### Step 1: Decide your instances

For example, one for Alice and one for Bob:
- Alice: `appName=bisq2_alice`, port `8090`
- Bob: `appName=bisq2_bob`, port `8091`

### Step 2: Run each instance

Each instance gets its own data directory automatically based on `appName`:

```bash
# Terminal 1 — Alice's node
JAVA_OPTS="-Dapplication.appName=bisq2_alice \
    -Dapplication.devMode=false \
    -Dapplication.network.supportedTransportTypes.0=TOR" \
    apps/api-app/build/install/api-app/bin/api-app

# Terminal 2 — Bob's node
JAVA_OPTS="-Dapplication.appName=bisq2_bob \
    -Dapplication.devMode=false \
    -Dapplication.websocket.server.port=8091 \
    -Dapplication.network.supportedTransportTypes.0=TOR" \
    apps/api-app/build/install/api-app/bin/api-app
```

Each node will:
- Have its own data directory (`~/.local/share/bisq2_alice/`, `~/.local/share/bisq2_bob/`, etc.)
- Generate its own Tor onion address
- Produce its own pairing QR code
- Operate completely independently

### Step 3: Pair each user

Share the corresponding QR code / pairing token with each user. Alice scans Alice's, Bob scans Bob's.

---

## Configure as a Boot Service (Optional but Recommended)

To ensure your Bisq Trusted Node starts automatically when your computer boots:

- **Linux**: Use `systemd` (systemctl)
- **macOS**: Use a `launchd` plist
- **Windows**: Use Task Scheduler

