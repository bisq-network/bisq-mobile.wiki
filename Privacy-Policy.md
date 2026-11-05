# **Bisq Mobile Privacy Policy**

## **1. Introduction**

Bisq is free and open-source software for peer-to-peer bitcoin trading, developed by independent contributors and governed by the **Bisq DAO**, a decentralized organization with no central owner. The mobile apps are published on Google Play by **Freesofware LLC** on behalf of the Bisq project.

This policy explains how the Bisq mobile apps, **Bisq Connect** (Android and iOS) and the **Bisq node app** (Android), handle your data.

**In short:** the apps don't need an account, an email address or a phone number. Your data stays on your device (and, with Bisq Connect, on the trusted node you pair with). Nothing is collected by the Bisq project unless you turn on an optional feature described below.

## **2. Data that stays on your device**

The apps store what they need to work locally on your device, for example your Bisq profile and identity keys, offers, trades, chats, payment account details you enter, settings and logs. The Bisq project has no copy of this data and no way to access it.

## **3. Data shared because of how Bisq works**

Bisq is a peer-to-peer network, so some data has to leave your device for the apps to work:

- **Your trusted node (Bisq Connect).** Bisq Connect is a remote control for a Bisq 2 node you trust. That node holds your Bisq profile, offers, trades and chats, and **whoever operates it can see that data**. The app connects to it over Tor or your local network. Only pair with a node you control or whose operator you fully trust.
- **The Bisq network.** Your public profile (nickname, avatar, reputation) and your offers are visible to other users. Network traffic goes over Tor.
- **Your trading peer.** During a trade, the details needed to complete it, such as your payment account details and the bitcoin address or Lightning invoice, are shared with your trading peer.
- **Mediators and arbitrators.** If a dispute is opened, trade details and chats can be shared with the mediators, arbitrators or refund agents handling it. Reports you send to moderators include the reported message.
- **Market data.** The apps download market prices and similar public data from Bisq network infrastructure.

## **4. Optional features**

These are **off by default**. Nothing described here happens unless you turn it on, and you can turn it off at any time in Settings.

### **Anonymous analytics**

If you opt in, the app sends which top-level screens you open and redacted crash reports to a server self-hosted by Bisq Mobile maintainers, **over Tor only**. No trade data, addresses, balances, chats, identifiers or IP addresses are collected, no third party receives the data, and it is deleted after 90 days. Full details: [Help improve Bisq Mobile: opt-in analytics](https://github.com/bisq-network/bisq-mobile/wiki/Help-improve-Bisq-Mobile:-opt%E2%80%90in-analytics).

### **Relayed push notifications (Bisq Connect)**

By default, Bisq Connect shows notifications only while the app is running, with no third party involved. If you turn on relayed push notifications, your trusted node sends encrypted notifications through a Bisq-operated relay ([source code](https://github.com/bisq-network/bisq-relay)) and **Google's** (Android) or **Apple's** (iOS) push service.

- **Shared with Google or Apple:** your device's notification token, on Android a Firebase Installation ID, the encrypted notification payloads, and delivery metadata (timestamps, payload size and your IP address).
- **Seen by the Bisq relay:** your notification token, the encrypted payloads and delivery timestamps.
- **Not visible to Google, Apple or the relay:** the notification content, your trade details or amounts, your trading peer's identity and your payment information. Content is end-to-end encrypted between your trusted node and your device.

Turning the feature off revokes the token and tells your trusted node to forget your device. Full details: [Push notifications on Android](https://github.com/bisq-network/bisq-mobile/wiki/Push-Notifications-Android).

### **Sharing error reports**

When an error happens, you can choose to copy or share the error details and logs, for example to send them to support. This only happens when you do it yourself. Network addresses, profile and trade identifiers are replaced with placeholders before the shared copy leaves your device.

## **5. What we never do**

- No ads, advertising identifiers or third-party tracking.
- Firebase Analytics, Crashlytics and Performance Monitoring are disabled in the apps.
- No selling or renting of data.

## **6. Third-party services**

Installing the apps from an app store (Google Play, App Store / TestFlight, AltStore PAL) involves that store, under its own privacy policy. The Tor network and, if you turn them on, Google's or Apple's push services also process data as described above, under their own policies.

## **7. Security and your control**

You are in control of your data:

- Keep your device secure and the apps up to date.
- With Bisq Connect, keep your trusted node secure: it holds your Bisq data.
- To delete your data, see the [Data Deletion Policy](https://github.com/bisq-network/bisq-mobile/wiki/Data-Policy). Uninstalling the app deletes everything stored on the device. Data on a trusted node has to be deleted on that node.

## **8. Changes to this privacy policy**

This policy may be updated as the apps change. The current version is always published at [github.com/bisq-network/bisq-mobile/wiki/Privacy-Policy](https://github.com/bisq-network/bisq-mobile/wiki/Privacy-Policy), and its revision history is public.

## **9. Contact us**

If you have any questions, you can reach the Bisq community at:

- 💬 **[Bisq Support](https://bisq.wiki/User_support)**
- 🐞 **[Report an issue on GitHub](https://github.com/bisq-network/bisq-mobile/issues)**
- 🌐 **[Bisq Website](https://bisq.network)**
- 🌐 **[Bisq Wiki](https://bisq.wiki)**
