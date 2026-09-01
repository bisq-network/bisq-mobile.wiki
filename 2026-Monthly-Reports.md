---

_One report per month is shown. Automated reports started August 2026 so first report was done on prior month (July)._
_Second report (August) has 12 days overlap with the first one. From there onwards all clean new monthly reports._

---

# August 2026

_Generated 2026-09-01 · window: last 30 days (Play metrics are a 28-day average). Sources: **Play / TestFlight** (real audience), **GitHub** (sideload), **self-hosted analytics** (engagement, opt-in only)._

## Audience at a glance

- **Bisq Easy (node app):** ~5,415 active devices (Android only), the larger audience — plus an estimated sideload base on top (see below).
- **Bisq Connect:** ~1,033 across platforms (~477 Android active devices + ~556 iOS TestFlight testers), plus Android sideload.
- Channels are not deduplicable, so these are per-app pictures, not one global total. Store numbers are real device counts; sideload and analytics are floors.
- **iOS is ~54% of the Connect audience despite no App Store presence** (TestFlight + AltStore only) — validation of the sideload-first iOS strategy.

```
Audience by app (active devices / TestFlight testers)

Bisq Easy (node)  ██████████████████████████████████  5,415 (84%)
Bisq Connect      ██████  1,033 (16%)
```

```
Bisq Connect by platform

Android (Play active devices)  █████████████████████████████  477 (46%)
iOS (TestFlight testers)       ██████████████████████████████████  556 (54%)
```

## Month over month

_Change vs **2026-07**._

| Metric | This month | vs last month |
|---|---|---|
| Bisq Easy — active devices | 5,415 | ▲ +213 |
| Bisq Easy — MAU | 2,480 | ▲ +120 |
| Bisq Easy — DAU | 169 | ▲ +10 |
| Bisq Easy — rating | 3.55 | ▲ +0.08 |
| Bisq Connect — audience (all platforms) | 1,033 | ▲ +88 |
| Bisq Connect — iOS testers | 556 | ▲ +56 |
| Bisq Connect — new iOS testers (30d) | 106 | — |
| Bisq Connect — MAU | 213 | ▲ +35 |
| Bisq Connect — rating | 4.5 | - |
| Sideload base — Easy (mid) | 146 | ▼ −484 |
| Sideload base — Connect (mid) | 102 | ▼ −34 |
| Analytics events (opted-in) | 40,458 | ▲ +7,133 |
| New opt-ins | 610 | ▲ +33 |
| Trades started | 459 | ▲ +251 |
| Trades completed | 81 | ▲ +41 |

> ⚠️ One-off methodology note: the July report was generated on 2026-08-13 (window ~Jul 14–Aug 13), while this report covers Aug 2–Sep 1 — a ~12-day overlap that slightly dampens the deltas above. From this report on, generation happens at month end, so windows will no longer overlap.

## Reach & audience

### App stores

| App | Audience (active devices) | MAU | DAU | Total installs | New installs (28d) | Rating |
|---|---|---|---|---|---|---|
| Bisq Connect (Android) | 477 | 213 | 12.3 | 1,910 | 130 | 4.5 |
| Bisq Easy Node (Android) | 5,415 | 2,480 | 169 | 18,700 | 1,026 | 3.55 |

_**Audience** = active devices (28-day average): devices with the app installed and used in the period — the truest 'how many people use it' number. **MAU** = monthly active users (unique users active in the last 28 days). **DAU** = daily active users (average per day over the period)._

_Audience (active devices) & new installs are pulled live from the Play Console statistics export (2026-08 monthly average). MAU/DAU, total installs and rating stay manual — Play exposes no API for those._

**Bisq Connect (iOS):** TestFlight testers 556 (106 new in the window), AltStore PAL installs — _(iOS active-user metrics aren't exposed like Play's; testers is the closest proxy)._

### Stability (Play-measured, all installs)

| App | Crash-free | ANR rate | Rating |
|---|---|---|---|
| Bisq Connect (Android) | — | — | 4.5 |
| Bisq Easy Node (Android) | 99.96% | 0.3% | 3.55 |

_Crash-free & ANR are pulled live from the Play Developer Reporting API (28-day user-weighted, as of 2026-08-30). Apps below Play's minimum-user threshold show — (Vitals suppressed)._
_Connect rating manually added as shown in the rating dashboard, but Google warns data is not conclusive_

### Sideload (GitHub download stats)

_Active base ≈ the latest release's per-week APK pull, bot-discounted. Same base re-downloads each release; cumulative ≠ unique. iOS not measurable (AltStore mirrors the IPA)._

| App | Latest | Latest /week | Active sideload base | All-time APK dl |
|---|---|---|---|---|
| Bisq Easy Node (Android) | anode_0.12.0 | 209 | ~125–167 | 17,340 |
| Bisq Connect (Android) | connect_0.8.2 | 146 | ~88–117 | 9,171 |

## Engagement & product health

_From the app's own privacy-preserving analytics — **opt-in only** (off by default) and with no per-device identity, so these are engagement floors, not user counts._

Total analytics events (30d): **40,458** across opted-in installs.

| App | Events | Errors | New opt-ins | Opt-outs | Dashboard opens |
|---|---|---|---|---|---|
| Bisq Easy Node (Android) | 38,552 | 18 | 589 | 12 | 3,460 |
| Bisq Connect (Android) | 1,178 | 0 | 13 | 1 | 132 |
| Bisq Connect (iOS) | 728 | 5 | 8 | 0 | 70 |

### Trade activity

- **459 trades started** in the window; **81 completed** (18%).
- Of the rest: 101 cancelled (22%), 116 rejected by the counterparty (25%), 156 still in progress (34%), 5 errored.
- Non-completion is **mostly people, not the app**: 217 of 459 (47%) were user cancellations or counterparty rejections — read the completion rate primarily as a matching/liquidity signal, though app-caused friction can hide inside those cancels (see reasons below).
- **App mechanics are healthy: only 0 step action(s) failed.** (Completion % also understates the true rate: trades started late in the window haven't finished yet.)

#### Why trades get interrupted

_From the optional single-tap reason chips on the cancel/reject dialog (new in this cycle). Older app versions report no reason — shown as their own row._

_App coverage is uneven (the apps shipped the dialog at different times): Bisq Easy Node (Android) 104, Bisq Connect (Android) 4, Bisq Connect (iOS) 1 reason-tagged interrupts — **95% comes from Bisq Easy Node (Android)**, so read this table as that app's data this month._

| Reason | Cancelled | Rejected | Total |
|---|---|---|---|
| (chips skipped) | 24 | 33 | 57 |
| changed mind | 6 | 19 | 25 |
| payment method issue | 10 | 1 | 11 |
| peer unresponsive | 6 | 3 | 9 |
| other | 0 | 6 | 6 |
| price moved | 1 | 0 | 1 |
| _no reason data (older app versions)_ | 54 | 54 | 108 |

- Of interrupts on reason-capable versions, **52 of 109 (48%) tapped a reason chip** (the chips are optional).
- **No `no progress` cancel reasons this month — but that is NOT evidence of zero stuck trades.** This dialog only samples users who cancel in-app; stuck users more often wait, restart, or reach out to support instead of cancelling, analytics is opt-in, and the chips are optional. Read it as a floor on self-reported stuck-trade pain, nothing stronger.
- Cancel timing (time since last witnessed state change): 17 under 1h (human decision), 0 after 1h+ (desync fingerprint), 30 of unknown age — the app restarted since the last transition, which is also **where a long stall would hide** (transition times aren't persisted yet, so a restart erases the stall clock).

<details><summary>Full step breakdown</summary>

| Step | Count |
|---|---|
| trade.phase_buyer_1_setup_opened | 2,236 |
| trade.phase_buyer_2_fiat_opened | 2,092 |
| trade.phase_buyer_1_setup_reached | 1,497 |
| trade.phase_buyer_2_fiat_reached | 1,348 |
| trade.phase_buyer_3_btc_opened | 825 |
| trade.phase_buyer_3_btc_reached | 556 |
| trade.taken | 459 |
| trade.btc_address_confirmed | 296 |
| trade.fiat_sent_confirmed | 119 |
| trade.completed | 81 |
| trade.phase_buyer_4_complete_reached | 78 |
| trade.phase_buyer_4_complete_opened | 75 |
| trade.btc_received_confirmed | 55 |
| trade.cancelled | 54 |
| trade.rejected | 54 |
| trade.rejected_unspecified | 33 |
| trade.phase_seller_2_fiat_opened | 23 |
| trade.phase_seller_2_fiat_reached | 23 |
| trade.cancelled_unspecified_unknown | 20 |
| trade.rejected_changed_mind | 19 |
| trade.phase_seller_1_setup_reached | 7 |
| trade.cancelled_payment_method_issue_unknown | 6 |
| trade.rejected_other | 6 |
| trade.errored | 5 |
| trade.cancelled_changed_mind_lt_1h | 5 |
| trade.phase_seller_1_setup_opened | 4 |
| trade.cancelled_payment_method_issue_lt_1h | 4 |
| trade.cancelled_unspecified_lt_1h | 4 |
| trade.cancelled_peer_unresponsive_lt_1h | 3 |
| trade.rejected_peer_unresponsive | 3 |
| trade.cancelled_peer_unresponsive_unknown | 3 |
| trade.phase_seller_4_complete_opened | 2 |
| trade.phase_seller_4_complete_reached | 2 |
| trade.phase_seller_3_btc_opened | 2 |
| trade.account_data_confirmed | 1 |
| trade.cancelled_changed_mind_unknown | 1 |
| trade.cancelled_price_moved_lt_1h | 1 |
| trade.phase_seller_3_btc_reached | 1 |
| trade.btc_sent_confirmed | 1 |
| trade.rejected_payment_method_issue | 1 |

</details>

### Errors & crashes (from analytics)

10 fatal event(s) across opted-in installs this month; iOS **SIGPIPE** crashes are the dominant class (2) and the top engineering-triage target.

<details><summary>Full error/crash breakdown</summary>

| App | Level | Title | Count |
|---|---|---|---|
| Bisq Easy Node (Android) | error | ConcurrentModificationException | 7 |
| Bisq Connect (iOS) | fatal | EXC_BAD_ACCESS: ZTUM > | 3 |
| Bisq Easy Node (Android) | error | TradeProtocolException: Trade protocol error: Bitcoin address length must not be | 3 |
| Bisq Easy Node (Android) | error | TradeProtocolException: Trade protocol error: Takers (buyers) Bitcoin amount is  | 2 |
| Bisq Easy Node (Android) | fatal | TimeoutException: com.android.internal.os.BinderInternal$GcWatcher.finalize() ti | 2 |
| Bisq Easy Node (Android) | fatal | TimeoutException: com.android.org.conscrypt.NativeRef$EVP_MD_CTX.finalize() time | 2 |
| Bisq Connect (iOS) | fatal | SIGPIPE: Signal 13, Code 0 | 2 |
| Bisq Easy Node (Android) | error | IllegalStateException: PUTO | 1 |
| Bisq Easy Node (Android) | fatal | TimeoutException: java.util.concurrent.Executors$FinalizableDelegatedExecutorSer | 1 |

</details>

---
_Caveats: GlitchTip is opt-in (default off) with no per-device identity — a floor, not a total. GitHub counts every asset GET (bots inflate absolutes). Store numbers are the authoritative user counts and land here once the Play/ASC APIs are wired._


---

# July 2026

_Generated 2026-08-13 · window: last 30 days (Play metrics are a 28-day average). Sources: **Play / TestFlight** (real audience), **GitHub** (sideload), **self-hosted analytics** (engagement, opt-in only)._

## Audience at a glance

- **Bisq Easy (node app):** ~5,202 active devices (Android only), the larger audience — plus an estimated sideload base on top (see below).
- **Bisq Connect:** ~945 across platforms (~445 Android active devices + ~500 iOS TestFlight testers), plus Android sideload.
- Channels are not deduplicable, so these are per-app pictures, not one global total. Store numbers are real device counts; sideload and analytics are floors.
- **iOS is ~53% of the Connect audience despite no App Store presence** (TestFlight + AltStore only) — validation of the sideload-first iOS strategy.

```
Audience by app (active devices / TestFlight testers)

Bisq Easy (node)  ██████████████████████████████████  5,202 (85%)
Bisq Connect      ██████  945 (15%)
```

```
Bisq Connect by platform

Android (Play active devices)  ██████████████████████████████  445 (47%)
iOS (TestFlight testers)       ██████████████████████████████████  500 (53%)
```

## Month over month

_First report — no prior month to compare yet. Next month's report will show deltas here automatically._

## Reach & audience

### App stores

| App | Audience (active devices) | MAU | DAU | Total installs | New installs (28d) | Rating |
|---|---|---|---|---|---|---|
| Bisq Connect (Android) | 445 | 178 | 9.61 | 1,760 | 201 | 4.5 |
| Bisq Easy Node (Android) | 5,202 | 2,360 | 159 | 17,600 | 1,455 | 3.47 |

_**Audience** = active devices (28-day average): devices with the app installed and used in the period — the truest 'how many people use it' number. **MAU** = monthly active users (unique users active in the last 28 days). **DAU** = daily active users (average per day over the period)._

_Audience (active devices) & new installs are pulled live from the Play Console statistics export (2026-07 monthly average). MAU/DAU, total installs and rating stay manual — Play exposes no API for those._

**Bisq Connect (iOS):** TestFlight testers 500, AltStore PAL installs — _(iOS active-user metrics aren't exposed like Play's; testers is the closest proxy)._

### Stability (Play-measured, all installs)

| App | Crash-free | ANR rate | Rating |
|---|---|---|---|
| Bisq Connect (Android) | — | — | 4.5 |
| Bisq Easy Node (Android) | 100.00% | 0.32% | 3.47 |

_Crash-free & ANR are pulled live from the Play Developer Reporting API (28-day user-weighted, as of 2026-08-11). Apps below Play's minimum-user threshold show — (Vitals suppressed)._

_The node app's lower rating (3.47) despite 100.00% crash-free isn't a stability story — it points to UX/expectations rather than defects, and is the clearest KPI to watch._

### Sideload (GitHub download stats)

_Active base ≈ the latest release's per-week APK pull, bot-discounted. Same base re-downloads each release; cumulative ≠ unique. iOS not measurable (AltStore mirrors the IPA)._

| App | Latest | Latest /week | Active sideload base | All-time APK dl |
|---|---|---|---|---|
| Bisq Easy Node (Android) | anode_0.10.0 | 900 | ~540–720 | 16,205 |
| Bisq Connect (Android) | connect_0.8.0 | 195 | ~117–156 | 8,711 |

## Engagement & product health

_From the app's own privacy-preserving analytics — **opt-in only** (off by default) and with no per-device identity, so these are engagement floors, not user counts._

Total analytics events (30d): **33,325** across opted-in installs.

| App | Events | Errors | New opt-ins | Opt-outs | Dashboard opens |
|---|---|---|---|---|---|
| Bisq Easy Node (Android) | 31,470 | 10 | 550 | 15 | 3,260 |
| Bisq Connect (Android) | 1,124 | 3 | 16 | 2 | 124 |
| Bisq Connect (iOS) | 731 | 11 | 11 | 0 | 74 |

### Trade activity

- **208 trades started** in the window; **40 completed** (19%).
- Of the rest: 56 cancelled (27%), 43 rejected by the counterparty (21%), 67 still in progress (32%), 2 errored.
- Non-completion is **people, not the app**: 99 of 208 (48%) were user cancellations or counterparty rejections. Read the completion rate as a matching/liquidity signal, not an app-quality one.
- **App mechanics are healthy: only 3 step action(s) failed.** (Completion % also understates the true rate: trades started late in the window haven't finished yet.)

<details><summary>Full step breakdown</summary>

| Step | Count |
|---|---|
| trade.phase_buyer_1_setup_opened | 937 |
| trade.phase_buyer_2_fiat_opened | 551 |
| trade.phase_buyer_1_setup_reached | 454 |
| trade.phase_buyer_3_btc_opened | 278 |
| trade.phase_buyer_2_fiat_reached | 213 |
| trade.taken | 208 |
| trade.phase_buyer_3_btc_reached | 184 |
| trade.btc_address_confirmed | 138 |
| trade.cancelled | 56 |
| trade.fiat_sent_confirmed | 44 |
| trade.rejected | 43 |
| trade.phase_buyer_4_complete_opened | 41 |
| trade.phase_buyer_4_complete_reached | 40 |
| trade.completed | 40 |
| trade.btc_received_confirmed | 25 |
| trade.errored | 2 |
| trade.btc_address_failed | 2 |
| trade.btc_received_failed | 1 |

</details>

### Errors & crashes (from analytics)

15 fatal event(s) across opted-in installs this month; iOS **SIGPIPE** crashes are the dominant class (10) and the top engineering-triage target.

<details><summary>Full error/crash breakdown</summary>

| App | Level | Title | Count |
|---|---|---|---|
| Bisq Connect (iOS) | fatal | SIGPIPE: Signal 13, Code 0 | 6 |
| Bisq Easy Node (Android) | error | ConcurrentModificationException | 4 |
| Bisq Connect (Android) | error | TradeActionException: Trade step 'btc_address' request failed: Job was cancelled | 2 |
| Bisq Connect (iOS) | fatal | SIGPIPE: ENOC > ZTUM | 2 |
| Bisq Easy Node (Android) | fatal | TimeoutException: java.util.concurrent.Executors$FinalizableDelegatedExecutorSer | 1 |
| Bisq Connect (iOS) | fatal | SIGPIPE: performSelector:withObject: | 1 |
| Bisq Connect (iOS) | fatal | EXC_BAD_ACCESS: ZTUM > | 1 |
| Bisq Connect (Android) | error | TradeActionException: Trade step 'btc_received' request failed: Job was cancelle | 1 |
| Bisq Easy Node (Android) | error | TradeProtocolException: Trade protocol error: Bitcoin address length must not be | 1 |
| Bisq Easy Node (Android) | error | TradeProtocolException: Trade protocol error: Takers (buyers) Bitcoin amount is  | 1 |
| Bisq Easy Node (Android) | fatal | IllegalArgumentException: Key "d88fff1b-d236-391c-bdc6-521b41873785" was already | 1 |
| Bisq Easy Node (Android) | fatal | OutOfMemoryError: Failed to allocate a 32 byte allocation with 2566400 free byte | 1 |
| Bisq Easy Node (Android) | fatal | TimeoutException: com.android.internal.os.BinderInternal$GcWatcher.finalize() ti | 1 |
| Bisq Connect (iOS) | fatal | SIGPIPE: __AUTH_CONST > __AUTH_DIRTY > __AUTH_TPRO_CONST > __DATA_CONST > dyld_v | 1 |

</details>

---
_Caveats: GlitchTip is opt-in (default off) with no per-device identity — a floor, not a total. GitHub counts every asset GET (bots inflate absolutes). Store numbers are the authoritative user counts and land here once the Play/ASC APIs are wired._

