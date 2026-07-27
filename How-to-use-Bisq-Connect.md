# Welcome to the Bisq Connect Guide

**Bisq Connect** is a mobile app (Android & iOS) that lets you trade Bitcoin on the Bisq Easy network from your phone. To use it, you need to connect to a **Trusted Node** — a Bisq2 instance running on a computer that bridges your mobile app to the Bisq Easy network.

You might want to use Bisq Connect because:

1. **Cross-platform**: works on both iOS and Android (Bisq Easy is Android-only).
1. **Lower device requirements**: Connect targets older devices (e.g., Android 7.0 / SDK 24+) vs Bisq Easy's higher baseline (e.g., SDK 31+).
1. **Privacy and control**: you connect to your own trusted Bisq2 node; keys stay on your node, not on the phone.
1. **Even safer on mobile**: your profile backup is already on a computer that is not your phone.
1. **Lighter and faster**: the node does the heavy work; the app is a thin client with lower CPU, battery, and data usage.
1. **Tor by default**: end-to-end over Tor to your node; remote access without exposing ports.
1. **Identity synced automatically**: your Bisq2 profiles and reputation are fetched from the trusted node — no separate setup on mobile.

---

## Ways to Connect

There are two main paths to get started with Bisq Connect: **connect to your own node** or **connect to a node run by someone you trust** (e.g. friend or family member). Both require scanning a QR code or entering a pairing token on your mobile device.

If you've already have a trusted node setup, skip to [Pair Your Mobile Device](#pair-your-mobile-device) section below

### Option 1: Connect to Your Own Node (Recommended)

Running your own node gives you full privacy and control — your keys and reputation stay on your hardware. Pick the easiest way to run one that fits you:

| # | Where to run it | Best for | How |
|---|---|---|---|
| 1 | **Umbrel — App Store** | One-click install with auto-updates — **easiest, recommended** | [A) Umbrel App Store](#a-umbrel-app-store-easiest) |
| 2 | **Bisq2 Desktop** | You already run Bisq2 on a computer | [B) Bisq2 Desktop](#b-pair-with-bisq2-desktop) |
| 3 | **Umbrel — community store** | Trying release-candidate node builds early | [C) Umbrel community store](#c-umbrel-community-store-early-builds) |
| 4 | **Docker** | Self-managed servers / advanced hosts | [D) Docker](#d-docker-self-managed) |
| 5 | **Build from source** | Development or unsupported platforms — **last resort** | [E) Build from source](#e-build-from-source-last-resort) |

They all produce the same thing: a **pairing QR code** you scan with the app (see [Pair Your Mobile Device](#pair-your-mobile-device)).

#### A) Umbrel App Store (easiest)

If you run an [Umbrel](https://umbrel.com) home server, the Bisq 2 Node is one click away in the official App Store:

1. Open your Umbrel dashboard → **App Store**, and search **"Bisq 2 Node"** (or view it at [apps.umbrel.com/app/bisq2-node](https://apps.umbrel.com/app/bisq2-node)).
2. Click **Install**. The node starts, bootstraps its own Tor, and publishes its onion address — the first start takes a few minutes.
3. Open the **Bisq 2 Node** app tile → it shows a status page with the **pairing QR code**.
4. Scan it with Bisq Connect on your phone (see [Pair Your Mobile Device](#pair-your-mobile-device) below).

Updates arrive automatically through the App Store, like any other Umbrel app.

#### B) Pair with Bisq2 Desktop

> **Important:** The instructions below describe the flow with [Bisq2 v2.1.10](https://github.com/bisq-network/bisq2/releases/latest).

If you already use Bisq2 Desktop on your computer, it can act as your trusted node — no extra install:

<br/>
<p align="center">
<img alt="Setup Bisq2 Desktop for Bisq Connect" style="align: center;" src="https://github.com/bisq-network/bisq-mobile/blob/main/docs/connect/bisq2_connect_setup.png" width="1024" />
<p/>
<br/>

1. Open **Bisq2 Desktop** on your computer (make sure you have the same version installed required for the Bisq Connect version used)
2. Navigate to **Settings > Bisq Connect**
3. If this is your first time, you need to enable the websocket API and restart. Select the setup you want to use (Clearnet-LAN or Tor).
4. Scroll down to see the **pairing QR code** displayed on the screen.
5. Scan it with Bisq Connect on your phone (see [Pair Your Mobile Device](#pair-your-mobile-device) below)

#### C) Umbrel community store (early builds)

Want release-candidate node builds before they reach the official App Store? Add the Bisq community App Store to Umbrel:

1. Umbrel dashboard → **App Store** → the **⋯** menu (top-right) → **Community App Stores**.
2. Add this store URL: `https://github.com/bisq-network/bisq2-umbrel`
3. Install **Bisq 2 Node** from the newly added store, then pair exactly as in (A).

> The community store is the **pre-release lane** — great for trying the newest builds, but most users should stick with the official App Store (A).

#### D) Docker (self-managed)

For always-on servers or advanced hosts, run the node straight from the public image `ghcr.io/bisq-network/bisq2-api` (it bundles its own Tor and writes the pairing QR/token to its data volume):

> Full instructions — docker-compose, environment variables, data volume, and where to find the pairing file: **[Bisq2 API app — Docker guide](https://github.com/bisq-network/bisq2/tree/main/apps/api-app/docker)**

Once it's running, pair the same way as the other options.

#### E) Build from source (last resort)

For development, or platforms without a packaged option, you can build the headless node from the Bisq2 source and run it from the terminal. This is the most involved path — only choose it if none of the above fit.

> Full guide: **[How to Set Up a Headless Bisq2 Trusted Node (from source)](https://github.com/bisq-network/bisq-mobile/wiki/How-to-setup-a-headless-node-for-Bisq-Connect-apps)**

---

### Option 2: Connect to a Trusted Node 

If a trusted Bisq2 user—such as a friend or family member—offers to run a dedicated node for you, they can share their pairing credentials. You can receive them in two ways:

#### Scan a QR Code (in person)

The node operator shows you the pairing QR code on their screen. You scan it with Bisq Connect. This is the most secure method since the QR code never leaves the operator's screen. 

#### Receive a Pairing Token (remotely)

The node operator can send you the pairing token as text (the Base64 string from the `pairing_qr_code.txt` file). You paste it directly into Bisq Connect when prompted. Use a **secure, end-to-end encrypted channel** (e.g., Signal, encrypted email) to share the token — it contains connection secrets.

> **Important — Access scope:** Once your device is paired, it has control over all profiles on that node instance **except the first profile** (which cannot be deleted). If someone wants to serve multiple friends/family members, the recommended approach is to run **separate node instances** with different data folders. See the [Running Multiple Nodes](https://github.com/bisq-network/bisq-mobile/wiki/How-to-Set-Up-a-Headless-Bisq2-Trusted-Node#advanced-running-multiple-nodes) section in the headless setup guide.

> **Security note:** The pairing QR code / token expires after **5 minutes** and is **single-use**. If it expires or has already been used, the node operator will need to provide a fresh one.

---

## Pair Your Mobile Device

Regardless of which option you chose above, the pairing steps on your phone are the same.

### Step 1: Install Bisq Connect

- **Android:** [Google Play Store](https://play.google.com/store/apps/details?id=network.bisq.mobile.client) or check our latest [APK release](https://github.com/bisq-network/bisq-mobile/releases)
- **iOS:** Check our latest Bisq Connect [release](https://github.com/bisq-network/bisq-mobile/releases)

### Step 2: Scan the QR Code or Enter the Pairing Token

1. Open **Bisq Connect** on your phone
2. On a first run, the app will show you the Trusted Node Pairing Screen.
3. Either:
   - Tap **"Scan QR Code"** and point your camera at the QR code, or
   - Tap the text field and paste the **pairing token** (Base64 string)

<br/>
<p align="center">
<img alt="Screenshot: Bisq Connect QR scan screen" style="align: center;" src="https://github.com/bisq-network/bisq-mobile/blob/main/apps/clientApp/src/main/play/listings/en-US/images/phoneScreenshots/screenshot8.png" width="200" />
<p/>
<br/>

**What happens behind the scenes:**
1. The app decodes the QR code / token and extracts the connection URL and security credentials
2. If connecting via Tor, the app starts its built-in Tor client and waits for bootstrap
3. The app sends a pairing request to your trusted node
4. The node verifies the pairing code and responds with session credentials
5. A WebSocket connection is established
6. Your Bisq2 profiles and reputation are automatically synced to the mobile app

<br/>
<p align="center">
<img alt="Screenshot: Bisq Connect successful connection screen" src="https://github.com/bisq-network/bisq-mobile/blob/main/apps/clientApp/src/main/play/listings/en-US/images/phoneScreenshots/screenshot2.png" width="200" />
</p>
<br/>

### Step 3: Start Trading!

<br/>
<p align="center">
<img alt="Screenshot: Bisq Connect main screen after successful pairing" src="https://github.com/bisq-network/bisq-mobile/blob/main/apps/clientApp/src/main/play/listings/en-US/images/phoneScreenshots/screenshot3.png" width="200" />
</p>
<br/>

If the connection succeeds, you're ready to trade Bitcoin on the Bisq Easy network from your phone. Your profiles, reputation, and payment accounts from the trusted node are available on mobile automatically.


---

## Troubleshooting

### "Cannot connect to trusted node"

- Is your trusted node still running? (Check the terminal window or Bisq2 Desktop)
- For LAN connections: Is your phone on the **same WiFi network** as your computer?
- For Tor connections: Did you wait for the app's Tor client to fully bootstrap? Watch the progress indicator.
- Is the pairing QR code / token still valid? They expire after 5 minutes.

### "Pairing request failed"

- The QR code / token may have expired. Get a fresh one from the node operator or regenerate it.
- Make sure no other device already used this QR code — each pairing code is **single-use**.

### "Connection keeps dropping"

- Restart your trusted node
- Check your internet connection on both the node and the phone
- If using LAN: Make sure your computer has a stable local IP (consider setting a static IP or switching to Tor)
- If using Tor: Network congestion can cause intermittent drops; the app will auto-reconnect

### "Tor bootstrap timeout" (on mobile)

- Tor can take 30–60 seconds to bootstrap on mobile, longer on slow connections
- Make sure your phone has a stable internet connection
- Wait and retry — Tor bootstrap is sometimes slow on first launch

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

After pairing, the app uses session-based authentication (client ID + session ID) for all subsequent requests. No passwords are stored or transmitted.

### How does TLS protect LAN connections?

When connecting over your local network (clearnet), TLS encrypts all traffic between your phone and the trusted node — including session tokens, trade data, and chat messages. Without TLS, this data travels in cleartext over your WiFi.

The trusted node generates a **self-signed TLS certificate** on first startup. The certificate's SHA-256 fingerprint is embedded in the pairing QR code, so the mobile app can **pin** the exact certificate and reject any impostor — even without a traditional certificate authority. This prevents man-in-the-middle attacks on your local network.

The `tlsKeyStorePassword` in the configuration file is the password for the TLS certificate keystore. It is **only needed for clearnet (LAN) connections** — Tor connections are already end-to-end encrypted by Tor itself, so TLS is not required when using Tor.

### Should I use Tor or LAN?

| | LAN + TLS | Tor |
|---|---|---|
| **Speed** | Fast | Slower (Tor routing) |
| **Privacy** | Good (encrypted on local network) | Maximum (anonymous, no IP exposure) |
| **Works from anywhere** | No — same WiFi only | Yes |
| **Best for** | Home use, fast trading | Remote access, maximum privacy |

### Where are my keys?

Your keys, and reputation **stay on your trusted node**, not on the phone. The mobile app is a thin client that sends commands to the node. If you lose your phone, your identity and reputation are safe on the node.

---

## Limitations

### No admin user profile

The node operator cannot create a separate admin profile that is independent of the Bisq Connect app. If you plan to offer your node as a trusted node to someone else, it is recommended not to use your own user profile.

### Bidirectional sync

The primary use case is controlling your node via Bisq Connect. If you also use the desktop app while connected, actions should sync to the mobile app. However, this setup is not yet thoroughly tested, so some inconsistencies may occur.

---

## What's New in v0.2.x+

If you used Bisq Connect v0.1.x, here's what changed:

| | v0.1.x | v0.2.x |
|---|---|---|
| **Pairing method** | Manual URL + password | Pairing token and Bisq2 Desktop QR Code scan (available with `2.1.10` release) |
| **Authentication** | Password-based | Session tokens (client ID + session ID) |
| **LAN security** | None (plaintext) | TLS with certificate pinning |
| **Profile setup** | Manual on mobile | Automatic — fetched from trusted node |
| **Trusted Node package** | Standalone download | One-click Umbrel app, Docker, Bisq2 Desktop, or build from source |

> **Note:** v0.1.x password-based connections are no longer supported in v0.2.x. You will need to re-pair using a QR code or pairing token.
> For the legacy v0.1.x guide, see: [How to use Bisq Connect (v0.1.x — Legacy)](https://github.com/bisq-network/bisq-mobile/wiki/How-to-use-Bisq-Connect-(legacy))

---

## Need Help?

- **GitHub Issues:** [bisq-network/bisq-mobile](https://github.com/bisq-network/bisq-mobile/issues)
- **Matrix Chat:** [#bisq:bitcoin.kyoto](https://matrix.to/#/#bisq:bitcoin.kyoto)
- **Forum:** [bisq.community](https://bisq.community/)

---

> Looking for the v0.1.x guide? See: [How to use Bisq Connect (v0.1.x — Legacy)](https://github.com/bisq-network/bisq-mobile/wiki/How-to-use-Bisq-Connect-v0.1.x-Legacy)
