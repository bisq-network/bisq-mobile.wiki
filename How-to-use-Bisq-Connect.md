
# [WIP] Welcome to the Bisq Connect Guide

**Bisq Connect** is a mobile app (Android & iOS) that lets you trade Bitcoin on the Bisq network from your phone. To use it, you need to connect to a **Trusted Node** - a Bisq2 instance running on your computer (or someone else's) that bridges your mobile app to the Bisq network. This guide teaches you how to setup your trusted node (either headless or using Bisq2 Desktop) to be able to connect using the mobile app starting versions `0.2.x`.

You might want to use Bisq Connect because:

1. **Cross-platform**: works on both iOS and Android (Bisq Easy is Android-only).
1. **Lower device requirements**: Connect targets older devices (e.g., Android 7.0 / SDK 24+) vs Bisq Easy's higher baseline (e.g., SDK 31+).
1. **Privacy and control**: you connect to your own trusted Bisq2 node; keys, wallet, and reputation stay on your node, not on the phone.
1. **Even Safer on mobile**: your profile backup is already on a computer that is not your phone.
1. **Lighter and faster**: the node does the heavy work; the app is a thin client with lower CPU, battery, and data usage.
1. **Tor by default**: end-to-end over Tor to your node; remote access without exposing ports.
1. **Identity synced automatically**: your Bisq2 profiles and reputation are fetched from the trusted node - no separate setup on mobile.

---

## What's New in v0.2.x

If you used Bisq Connect v0.1.x, here's what changed:

| | v0.1.x | v0.2.x |
|---|---|---|
| **Pairing method** | Manual URL + password | QR code scan |
| **Authentication** | Password-based | Session tokens (client ID + session ID) |
| **LAN security** | None (plaintext) | TLS with certificate pinning (optional) |
| **Tor security** | Basic onion service | Optional Tor v3 client auth |
| **Profile setup** | Manual on mobile | Automatic - fetched from trusted node |
| **Trusted Node package** | Standalone download | Build from Bisq2 source (see below) |

> **Note:** v0.1.x password-based connections are no longer supported in v0.2.x. You will need to re-pair using a QR code.
> For the legacy v0.1.x guide, see: [How to use Bisq Connect (v0.1.x - Legacy)](https://github.com/bisq-network/bisq-mobile/wiki/How-to-use-Bisq-Connect-(legacy))

---

## Two Ways to Get Started

### **Option 1: Use Someone Else's Trusted Node** (Easiest)

If you know someone you `trust` (a family member or close friend) already running a Bisq2 Trusted Node, ask them to:

1. Create a profile for you on their node
2. Show you the **pairing QR code** from their Bisq2 desktop UI (or share the QR code file)

Then skip to [**Pair Your Mobile Device**](#-pair-your-mobile-device) below.

> **Important:** Once your device is paired, it has control over all profiles on that node instance **except the first profile** (which cannot be deleted). If someone wants to serve multiple friends/family members, the recommended approach is to run **separate node instances** on different ports with different data folders. See [Running Multiple Nodes](#-advanced-running-multiple-nodes) for details.

---

### **Option 2: Run Your Own Trusted Node** (Recommended)

Running your own node gives you full privacy and control.

---

## Set Up Your Own Trusted Node

### **What You Need**

- A computer or server (Linux, macOS, or Windows)
- **Java 22** installed ([Download here](https://www.azul.com/downloads/?version=java-22&show-old-builds=true#zulu))
- **Git** installed
- Familiarity with the terminal / command line

> **Note for power users:** Currently, the trusted node (HTTP API app) is distributed as part of the Bisq2 source code and must be built from source. A standalone package is not yet available.

### **Step 1: Clone and Build Bisq2**

```bash
git clone https://github.com/bisq-network/bisq2.git
cd bisq2
./gradlew apps:http-api-app:clean apps:http-api-app:installDist
```

This compiles the HTTP API app. The build output will be at:
```
apps/http-api-app/build/install/http-api-app/
```

### **Step 2: Choose Your Connection Mode**

Before configuring, decide how your mobile device will connect. There are **10 possible configurations** across two transport types (Clearnet and Tor), varying by TLS encryption, session handling, authorization, and Tor client auth.

#### Clearnet Scenarios (LAN / same WiFi)

| ID | TLS | Sessions | Auth | Real Devices | Description |
|---|---|---|---|---|---|
| **C1** | Off | Off | Off | Emulator only | Plain HTTP, no security. For local dev/testing only. |
| **C2** | Off | On | On | Emulator only | HTTP with session tokens and auth headers. Dev/testing only. |
| **C3** | On | Off | Off | Yes | HTTPS with certificate pinning. Encrypted but no session management. |
| **C4** | On | On | On | Yes | Full clearnet security: HTTPS + sessions + auth. **Recommended for LAN.** |
| **C5** | On | On (no expiry) | On | Yes | Same as C4 but sessions never expire (TTL=-1). Convenient for always-on setups. |

> **Why are C1 and C2 emulator-only?** Real mobile devices on your WiFi cannot reach `localhost` — the node must bind to all network interfaces (`0.0.0.0`). When bound this way, session tokens travel over your local network in cleartext, so TLS is enforced. On an emulator, the app runs on the same machine as the node, so `localhost` works and TLS is optional.

#### Tor Scenarios (remote access / maximum privacy)

| ID | TLS | Sessions | Auth | Tor Client Auth | Description |
|---|---|---|---|---|---|
| **T1** | Off | Off | Off | Off | Plain Tor onion service, no extra security. Tor encryption only. |
| **T2** | Off | On | On | Off | Tor + session tokens + auth headers. |
| **T3** | Off | Off | Off | On | Tor + client auth secret (embedded in QR / paring token). Only authorized devices can reach the onion service. |
| **T4** | Off | On | On | On | Tor + sessions + auth + client auth. **Recommended for production.** |
| <del>**T5**</del> | <del>On</del> | <del>On</del> | <del>On</del> | <del>On</del> | Full lockdown: TLS over Tor + everything else. **Not yet implemented.** |

#### Quick Comparison

| | Speed | Privacy | Works Remotely | Real Device Support | Recommended For |
|---|---|---|---|---|---|
| **C1-C2** | Fast | None | No | Emulator only | Development / testing |
| **C3** | Fast | Good | No | Yes (Android + iOS) | Quick LAN setup |
| **C4-C5** | Fast | Good | No | Yes (Android + iOS) | **Daily home use** |
| **T1-T2** | Slower | High | Yes | Yes (Android + iOS) | Basic remote access |
| **T3** | Slower | Very High | Yes | Yes (Android + iOS) | Restricted remote access |
| **T4** | Slower | Maximum | Yes | Yes (Android + iOS) | **Recommended setup** |
| **T5** | Slower | Maximum | Yes | Not yet available | Future |

> **Our recommendation:** Use **C4** (LAN + TLS + sessions) for home use and **T4** (Tor + sessions + client auth) for remote/production/everywhere use. Both provide strong security with good usability.

### **Step 3: Configure Your Node**

The configuration file is located at:
```
bisq2/apps/http-api-app/src/main/resources/http_api_app.conf
```

Edit the `websocket` section based on your chosen mode. Below are the three main profiles:

---

#### Profile A: Quick Start (LAN, no TLS)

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
    password = ""
}

pairing = {
    enabled = true
    writePairingQrCodeToDisk = true
}
```

> **Warning:** Without TLS, session tokens are sent in cleartext over your local network. Only use this on a private, trusted WiFi network for testing purposes.

---

#### Profile B: LAN + TLS (Recommended for home use)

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
    tlsKeyStorePassword = "changeme_min8chars"    # Min 8 characters
    tlsKeyStoreSan = ["127.0.0.1", "localhost", "192.168.1.100"]  # Add your LAN IP here!
    supportedAuth = [""]
    password = ""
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

---

#### Profile C: Tor (Recommended for remote access)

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
    password = ""
}

pairing = {
    enabled = true
    writePairingQrCodeToDisk = true
}
```

The node will automatically:
1. Bootstrap Tor (2-5 minutes on first run)
2. Generate a `.onion` address
3. Embed the onion address in the pairing QR code / pairing token

> **Advanced:** For even stronger security, you can enable **Tor v3 client authentication**. This restricts your onion service so that only devices with the auth secret (embedded in the QR code) can connect. This is configured on the Tor level and is beyond the scope of this basic guide.

---

### **Step 4: Start Your Trusted Node**

#### Using the provided script (recommended for development)

The repository includes a convenience script:

```bash
# Production mode (Tor network)
./run_http_api.sh prod

# Development mode (clearnet, fake reputation)
./run_http_api.sh
```

#### Manual start

```bash
JAVA_OPTS="-Dapplication.appName=bisq2_http_prod \
    -Dapplication.devMode=false \
    -Dapplication.network.supportedTransportTypes.0=TOR" \
    apps/http-api-app/build/install/http-api-app/bin/http-api-app
```

For LAN-only (no Tor):
```bash
JAVA_OPTS="-Dapplication.appName=bisq2_http_prod \
    -Dapplication.devMode=false \
    -Dapplication.network.supportedTransportTypes.0=CLEAR" \
    apps/http-api-app/build/install/http-api-app/bin/http-api-app
```

**What happens next:**
1. The node starts up and joins the Bisq p2p network
2. If using Tor: Tor bootstraps (2-5 minutes the first time) and your onion address is generated
3. The WebSocket server starts on the configured port (default: 8090)
4. A **pairing QR code** is generated (and its saved to disk as a **pairing token**)

**Keep this terminal window open** - your node needs to stay running for your mobile app to connect.

### **Step 5: Find Your Pairing QR Code / Pairing Token**

The QR code is your single trust anchor - it contains everything your mobile app needs to connect securely:
- The WebSocket URL (LAN IP or `.onion` address)
- A TLS certificate fingerprint (if TLS is enabled)
- A Tor client auth secret (if client auth is enabled)
- A one-time pairing code (expires after 5 minutes)

There are two ways to access it:

#### From the Bisq2 Desktop UI

> **Note:** QR code display in the Bisq2 desktop UI is available but has not been fully tested in this release. If the QR code does not appear in the UI, use the file-based method below.

[Screenshot: Bisq2 Desktop UI showing the pairing QR code]

#### From the file system (headless setup)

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

Replace `<appName>` with your configured app name (e.g. `bisq2_trusted_node_for_alice`).

This file contains a Base64-encoded string. You can convert it to a scannable QR code image using any QR code generator tool, or transfer the string to your mobile device and paste it directly in the app.

> **Security note:** The pairing QR code expires after **5 minutes**. The node generates a new one periodically or if the token has been attempted to be used. Either if the code expires or its no longer valid, you will find the new one in the same file.

---

## Pair Your Mobile Device

### **Step 1: Install Bisq Connect**

- **Android:** [Google Play Store](https://play.google.com/store/apps/details?id=network.bisq.mobile.client) or check our latest [APK release](https://github.com/bisq-network/bisq-mobile/releases)
- **iOS:** Check our latest Bisq Connect [release](https://github.com/bisq-network/bisq-mobile/releases)

### **Step 2: Scan the QR Code**

1. Open **Bisq Connect** on your phone
2. When prompted, tap **"Setup Trusted Node"**
3. Tap **"Scan QR Code"**
4. Point your camera at the QR code displayed on your computer (or in the desktop UI)

[Screenshot: Bisq Connect QR scan screen]

**What happens behind the scenes:**
1. The app decodes the QR code and extracts the connection URL and security credentials
2. If connecting via Tor, the app starts its built-in Tor client and waits for bootstrap
3. The app sends a pairing request to your trusted node
4. The node verifies the pairing code and responds with session credentials
5. A WebSocket connection is established
6. Your Bisq2 profiles and reputation are automatically synced to the mobile app

[Screenshot: Bisq Connect successful connection screen]

### **Step 3: Start Trading!**

If the connection succeeds, you're ready to trade Bitcoin on Bisq from your phone. Your profiles, reputation, and payment accounts from the trusted node are available on mobile automatically.

[Screenshot: Bisq Connect main screen after successful pairing]

---

## Troubleshooting

### "Cannot connect to trusted node"

- Is your trusted node still running? (Check the terminal window)
- For LAN connections: Is your phone on the **same WiFi network** as your computer?
- For Tor connections: Did you wait for the app's Tor client to fully bootstrap? Watch the progress indicator.
- Is the pairing QR/token code still valid? They expire after 5 minutes. Check for a fresh `pairing_qr_code.txt` or re-display the QR in the desktop UI.

### "Pairing request failed"

- The QR code may have expired. Generate a fresh one (restart the node or wait for auto-refresh).
- Make sure no other device already used this QR code - each pairing code is **single-use**.

### "Connection keeps dropping"

- Restart your trusted node
- Check your internet connection
- If using LAN: Make sure your computer has a stable local IP (consider setting a static IP or use Tor instead)
- If using Tor: Network congestion can cause intermittent drops; the app will auto-reconnect

### "Tor bootstrap timeout" (on mobile)

- Tor can take 30-60 seconds to bootstrap on mobile, longer on slow connections
- Make sure your phone has a stable internet connection
- Wait and retry - Tor bootstrap is sometimes slow on first launch

### "Tor bootstrap timeout" (on trusted node)

- Tor takes 2-5 minutes to bootstrap the first time
- Check your internet connection
- Make sure ports are not blocked by your firewall
- Check the node's terminal output for error messages

### "Port 8090 already in use"

- Another program is using port 8090
- Edit `http_api_app.conf` and change `port = 8090` to another port (e.g. `8091`)
- Rebuild and restart your trusted node
- Generate a new QR code (the port is embedded in it)

### "Incompatible HTTP API version"

- Your Bisq Connect app and trusted node are running different versions
- Update both to the latest release

---

## Security & Privacy

### How does QR code pairing keep me safe?

The pairing QR code is the **single trust anchor** for the entire connection. It securely encodes:

| What | Why |
|---|---|
| **WebSocket URL** | So the app knows where to connect |
| **One-time pairing code** | Expires in 5 minutes, single-use, prevents replay attacks |
| **TLS certificate fingerprint** (if LAN+TLS) | Pins the exact certificate, preventing man-in-the-middle attacks even with self-signed certs |
| **Tor client auth secret** (if enabled) | Restricts your onion service to authorized devices only |

After pairing, the app uses session-based authentication (client ID + session ID) for all subsequent requests. No passwords are stored or transmitted.

### Should I use Tor or LAN?

| | LAN + TLS | Tor |
|---|---|---|
| **Speed** | Fast | Slower (Tor routing) |
| **Privacy** | Good (encrypted on local network) | Maximum (anonymous, no IP exposure) |
| **Works from anywhere** | No - same WiFi only | Yes |
| **Setup complexity** | Low (add LAN IP to SAN list) | Low (just enable `publishOnionService`) |
| **Best for** | Home use, fast trading | Remote access, maximum privacy |

### Where are my keys?

Your Bitcoin keys, wallet, and reputation **stay on your trusted node**, not on the phone. The mobile app is a thin client that sends commands to the node. If you lose your phone, your funds and identity are safe on the node.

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
# Terminal 1 - Alice's node
JAVA_OPTS="-Dapplication.appName=bisq2_alice \
    -Dapplication.devMode=false \
    -Dapplication.network.supportedTransportTypes.0=TOR" \
    apps/http-api-app/build/install/http-api-app/bin/http-api-app

# Terminal 2 - Bob's node
JAVA_OPTS="-Dapplication.appName=bisq2_bob \
    -Dapplication.devMode=false \
    -Dapplication.websocket.server.port=8091 \
    -Dapplication.network.supportedTransportTypes.0=TOR" \
    apps/http-api-app/build/install/http-api-app/bin/http-api-app
```

Each node will:
- Have its own data directory (`~/.local/share/bisq2_alice/`, `~/.local/share/bisq2_bob/`, etc.)
- Generate its own Tor onion address
- Produce its own pairing QR code
- Operate completely independently

### Step 3: Pair each user

Share the corresponding QR code with each user. Alice scans Alice's QR, Bob scans Bob's.

---

## Configure as a Boot Service (Optional but Recommended)

To ensure your Bisq Trusted Node starts automatically when your computer boots:

- **macOS & Linux**: Use `systemd` (systemctl) or a `launchd` plist
- **Windows**: Use Task Scheduler

---

## Need Help?

- **GitHub Issues:** [bisq-network/bisq-mobile](https://github.com/bisq-network/bisq-mobile/issues)
- **Matrix Chat:** [#bisq:bitcoin.kyoto](https://matrix.to/#/#bisq:bitcoin.kyoto)
- **Forum:** [bisq.community](https://bisq.community/)

---

> Looking for the v0.1.x guide? See: [How to use Bisq Connect (v0.1.x - Legacy)](https://github.com/bisq-network/bisq-mobile/wiki/How-to-use-Bisq-Connect-v0.1.x-Legacy)
