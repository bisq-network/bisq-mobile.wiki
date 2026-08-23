---

Disclaimer: the following was written for Bisq Connect (Android & iOS) but could perfectly apply for Bisq Easy mobile as well

---

# Connecting Bisq Connect (Tor) from a censored network via an Xray tunnel

Bisq Connect runs Tor in-process (kmp-tor) and reaches the Bisq network over `.onion`
addresses. In countries that block Tor, the app cannot bootstrap and stays stuck on
"Bootstrapping Tor". The app has no built-in bridge or proxy setting, so the tunnel has to be
provided by the device: a system-wide VPN/TUN client that carries Tor's traffic out of the
censored network.

This guide covers the setup that works, and the one configuration flag that most people get
wrong: **Route Only**.

## Topology

```
[phone / laptop]  --(Xray tunnel: VLESS+Reality / VMess / Trojan)-->  [VPS abroad]  --> internet --> Tor guard relays
        |
        └── Bisq Connect -> kmp-tor -> local SOCKS -> captured by the Xray client's TUN/VPN interface
```

Any working Xray hop out of the country is fine. What matters is that Tor's traffic goes
through it, and that neither end rewrites the destination of Tor's connections.

## The problem: sniffing with destination override breaks Tor

Xray (and sing-box, and every client built on them) has a feature called **sniffing**. It looks
inside the first bytes of each connection, reads the TLS SNI or the HTTP `Host` header, and
learns the domain name behind an IP address. That name is what routing rules
(`geosite:category-ads`, `domain:example.com`, direct/proxy splits) match against.

By default, sniffing does not only *read* the name, it also **overrides the destination**: the
original destination IP is thrown away and replaced with the sniffed hostname, which is then
resolved by DNS at the point of exit.

That is fatal for Tor, for two reasons:

1. **Tor's link TLS does not carry a real hostname.** When the Tor client connects to a guard
   relay it sends a TLS ClientHello with a randomly generated SNI, something like
   `www.k7qz3xmb.com`, purely to look like ordinary HTTPS. The hostname does not exist. With
   destination override on, Xray discards the guard's real IP, tries to resolve that random
   name, gets NXDOMAIN, and the connection dies before the handshake completes. Tor retries,
   fails again, and bootstrap stalls, typically at 5% to 25%.

2. **`.onion` has no DNS record, ever.** Onion addresses are only meaningful inside the Tor
   network. Anything that hands an onion name to a DNS resolver gets nothing back. So any layer
   that converts "destination" into "name to resolve" is guaranteed to drop onion-bound traffic.

The result looks like a censorship problem but is not one: the tunnel itself is up, plain
browsing works, and only Tor fails. Both ends of the tunnel can cause it independently, so the
client and the server each need fixing.

## The fix: enable Route Only

`routeOnly` tells Xray: use the sniffed domain **only for routing decisions**, and keep dialing
the original destination address. Routing rules keep working, and Tor's connections reach the
IP they were meant to reach.

Set it on **both the client and the server**. One side left at the default is enough to break
Tor.

### Xray, client and server

In every inbound that has a `sniffing` block:

```json
"sniffing": {
  "enabled": true,
  "destOverride": ["http", "tls", "quic"],
  "routeOnly": true
}
```

Client side, that is the TUN/VPN inbound (`dokodemo-door` / `socks` / `tun-in`, depending on the
app). Server side, it is the VLESS/VMess/Trojan inbound. Many one-click server install scripts
ship `"routeOnly": false` or omit the field, which means the same thing. Check the server config
even if you did not write it.

Restart the service on both ends after editing:

```bash
systemctl restart xray
```

### Where the toggle lives in common clients

| Client | Setting |
| --- | --- |
| v2rayNG (Android) | Settings, "Route only" (next to "Sniffing") |
| v2rayN (Windows) | Settings, Core basic settings, "Route only" |
| NekoBox / Matsuri | Route settings, turn off "Resolve destination" / turn on route-only |
| Hiddify | Advanced, sniffing section, turn off destination override |
| sing-box (config file) | `"sniff_override_destination": false` on the inbound. On sing-box 1.11+ sniffing moved to route rule actions: keep the `sniff` action and do **not** add a `resolve` action for tunnelled traffic. |

If your client has no such toggle, **disabling sniffing entirely** fixes Tor too. The cost is
that domain-based routing rules stop matching, so everything follows IP-based rules or the
default outbound.

## Make sure Tor actually goes through the tunnel

- Run the Xray client in **VPN / TUN mode**, not as a local SOCKS proxy only. Bisq Connect does
  not have a proxy setting, so it will not pick up a local SOCKS listener on its own.
- If you use **per-app proxy** (split tunnelling), Bisq Connect must be in the proxied list, not
  in the bypass list.
- Bisq Connect's Tor is in-process and uses a local SOCKS port. It is not a system VPN, so it
  does not conflict with the Xray VPN. Android only allows one VpnService at a time, and Xray
  is the one using it.
- Check your routing rules for anything that sends the guard relays direct. A broad "bypass LAN
  and mainland/domestic IPs" rule is fine; a rule that routes all unknown IPs direct is not,
  because Tor guards are unknown IPs.

## Verify

1. Start the Xray client, confirm ordinary traffic exits through the VPS (check your apparent IP).
2. Start Bisq Connect and watch the Tor bootstrap progress. It should move past 25% and reach
   100% within a minute or so.
3. If you have shell access on the client machine, a quick independent check:

   ```bash
   curl --socks5-hostname 127.0.0.1:9050 https://check.torproject.org/api/ip
   ```

   Replace the port with the SOCKS port your Tor instance reports. `--socks5-hostname` matters:
   it makes name resolution happen inside Tor rather than locally.

## Troubleshooting

**Tor stalls at a low bootstrap percentage, everything else works.**
Route Only is still off somewhere. Re-check the server inbound, not just the client.

**Worked before, broke after re-running an install script.**
The script rewrote the server config and reset `routeOnly`.

**Bootstrap reaches 100% but Bisq cannot reach its trusted node.**
That is a different layer: the onion service or the node is down, or the node address is wrong.
Tor itself is fine at that point.

**Everything fails, including plain browsing.**
The tunnel is down. Fix the tunnel first, then come back to Route Only.

**Tor connects but is very slow.**
Expected. Traffic crosses the censored network, the tunnel, and then three Tor hops. Prefer a
VPS with low latency to your country, and a transport that is not being throttled.

## Notes

- Route Only also reduces leakage: with destination override on, the sniffed hostname is sent to
  whatever DNS resolver the exit point uses. With Route Only, the original address is dialled and
  no extra lookup happens.
- Nothing here weakens Tor. The tunnel only carries the encrypted Tor link traffic; the VPS
  operator sees a Tor connection, exactly as your ISP would without a tunnel. Tor's own
  end-to-end properties are unchanged.
- Do not add Tor bridges *and* an Xray tunnel at the same time as a first attempt. Get the plain
  tunnel working first, since two circumvention layers make failures much harder to diagnose.
