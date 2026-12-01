---

_One report per month is shown. Automated reports started August 2026 so first report was done on prior month (July)._
_Second report (August) has 12 days overlap with the first one. From there onwards all clean new monthly reports._

---

## November 2026

_Generated 2026-12-01 · window: calendar month 2026-11, UTC — Play metrics are a 28-day average. Sources: **Play / TestFlight** (real audience), **GitHub** (sideload), **self-hosted analytics** (engagement, opt-in only)._

### Audience at a glance

- **Bisq Easy (node app):** ~6,370 active devices (Android only), the larger audience — plus an estimated sideload base on top (see below).
- **Bisq Connect:** ~1,424 across platforms (~608 Android active devices + ~816 iOS TestFlight testers), plus Android sideload.
- Channels are not deduplicable, so these are per-app pictures, not one global total. Store numbers are real device counts; sideload and analytics are floors.
- **iOS is ~57% of the Connect audience despite no App Store presence** (TestFlight + AltStore only) — validation of the sideload-first iOS strategy.

```
Audience by app (active devices / TestFlight testers)

Bisq Easy (node)  ██████████████████████████████████  6,370 (82%)
Bisq Connect      ████████  1,424 (18%)
```

```
Bisq Connect by platform

Android (Play active devices)  █████████████████████████  608 (43%)
iOS (TestFlight testers)       ██████████████████████████████████  816 (57%)
```

### Month over month

_Change vs **2026-10**._

| Metric | This month | vs last month |
|---|---|---|
| Bisq Easy — active devices | 6,370 | ▲ +230 |
| Bisq Easy — MAU | 2,670 | ▼ −210 |
| Bisq Easy — DAU | 180 | ▲ +12 |
| Bisq Easy — rating | 3.64 | ▲ +0.09 |
| Bisq Easy — new installs (28d) | 1,416 | ▲ +197 |
| Bisq Easy — uninstalls (28d) | 1,107 | ▲ +96 |
| Bisq Connect — audience (all platforms) | 1,424 | ▲ +89 |
| Bisq Connect — Android active devices | 608 | ▲ +8 |
| Bisq Connect — iOS testers | 816 | ▲ +81 |
| Bisq Connect — new iOS testers (30d) | 90 | ▲ +16 |
| Bisq Connect — MAU | 249 | ▼ −26 |
| Bisq Connect — rating | — | — |
| Sideload base — Easy (mid) | 260 | ▲ +111 |
| Sideload base — Connect (mid) | 89 | ▲ +4 |
| Analytics events (opted-in) | 41,791 | ▲ +4,638 |
| New opt-ins | 604 | ▲ +101 |
| App launches (opted-in) | 3,154 | ▲ +278 |
| Offerbook opens | 2,094 | ▲ +176 |
| Take-offer reviews | 552 | ▲ +144 |
| Trades started (taker) | 254 | ▲ +5 |
| Trades started as maker (once per trade) | — | — |
| Trades completed as taker (once per trade) | — | — |
| Trades completed as maker (once per trade) | — | — |
| Trades completed (older versions, per session) | 88 | ▼ −5 |
| Trade interrupts (cancelled + rejected) | 105 | ▲ +15 |
| Offers published | 0 | — |
| Offer publish failures | 0 | — |
| Trades out of sync (once per trade) | — | — |
| Out-of-sync detections (older versions, per session) | 382 | ▼ −41 |
| Community hub opens | 1,565 | ▲ +277 |

> ⚠️ Bisq Easy 1.0.0 (November 26) and Bisq Connect 1.0.0 (November 27) were released. Only the last days of the month ran on 1.0.0, so this report shows little of its effect yet; trades started per 100 app launches on Bisq Easy 1.0.0 (7.8) are in line with 0.17.0 (7.9).

> ⚠️ Payout address confirmed after start fell from 75% to 24%, but this is a reporting gap, not buyers dropping off. On Bisq Easy 0.17.0 and 1.0.0 the payout-address step stopped reporting its outcome (0.17.0: 2 outcomes for 113 trades started; 0.16.0: 86 for 98), while buyers still reach the fiat payment step as before (204 times on 0.17.0). The cause is being investigated; until it is fixed, the 24% does not describe how many buyers send an address.

> ⚠️ No failed payout-address steps were reported in November (October: 13, 7 of them the wrong-amount rejection fixed in #2014). Because of the reporting gap above, this does not yet confirm the fix on Bisq Easy 0.17.0 and later.

> ⚠️ Trades started stayed flat (249 → 254). Started per 100 app launches by week: 12.0, 7.5, 7.8, 5.6. The last full week includes the 1.0.0 releases, when app launches after updating might inflate the denominator; not confirmed.

> ⚠️ Out-of-sync detections fell from 423 to 382. They are still counted on every app restart; the once-per-trade count arrives with the next release.

> ⚠️ The four analytics additions proposed after the September report (out-of-sync once per trade, trade role, offer published, payout-address step outcome) were merged at the end of November, after the 1.0.0 builds. They ship with the next release, which is why the once-per-trade, maker and offers-published rows are still empty.

> ⚠️ No crash symbols have been uploaded yet for 1.0.0 (Bisq Easy Android, Bisq Connect Android and iOS), so crash reports from 1.0.0 cannot be decoded until they are.

> ⚠️ Bisq Connect MAU fell from 275 to 249, with a sharp step around November 17 in the 28-day figure; this might be a group of users active about four weeks earlier ageing out, not confirmed. Bisq Easy MAU fell by 210 while its active devices rose by 230 and DAU by 12.

> ⚠️ Sideload: anode_1.0.0 was the repository's latest release for only 21 hours but has 371 APK downloads, and anode_0.17.0 got 469 over 18.7 days. This does not fit October's idea that most downloads come from automated followers of the single latest release; the counts might reflect people more than we assumed. Not confirmed.

> ⚠️ TestFlight in the last 30 days: 97 invite views, 90 accepted, 3 did not meet the criteria; testers grew from 735 to 816.

> ⚠️ One fatal crash was reported on iOS (Bisq Connect 0.12.1, a dependency setup error at startup); none on 1.0.0 so far.

### Reach & audience

#### App stores

| App | Audience (active devices) | MAU | DAU | Total installs | New installs (28d) | Uninstalls (28d) | Rating |
|---|---|---|---|---|---|---|---|
| Bisq Connect (Android) | 608 | 249 | 9.71 | 2,580 | 165 | 149 | 4.5 |
| Bisq Easy Node (Android) | 6,370 | 2,670 | 180 | 23,700 | 1,416 | 1,107 | 3.64 |

Churn — uninstalls per 100 new installs: Bisq Easy 78, Bisq Connect (Android) 90. Growth is net of this turnover, so retention matters as much as acquisition.

_**Audience** = active devices (28-day average): devices with the app installed and used in the period — the truest 'how many people use it' number. **MAU** = monthly active users (unique users active in the last 28 days). **DAU** = daily active users (average per day over the period)._

_New installs and uninstalls are daily averages × 28 from the Play Console statistics export for 2026-11; audience comes from the same export unless it was entered by hand from the dashboard. The export lags: it currently covers 26 of 30 days (to 2026-11-26), so these are estimates from that part of the month. MAU/DAU, total installs and rating stay manual — Play exposes no API for those._

**Bisq Connect (iOS):** TestFlight testers 816 (90 new in the window), AltStore PAL installs — _(iOS active-user metrics aren't exposed like Play's; testers is the closest proxy)._

TestFlight public link, last 30 days: 97 invite views, 90 accepted, 3 did not meet the criteria.

#### Stability (Play-measured, all installs)

| App | Crash-free | ANR rate | Rating |
|---|---|---|---|
| Bisq Connect (Android) | — | — | 4.5 |
| Bisq Easy Node (Android) | 99.96% | 0.0% | 3.64 |

_Crash-free & ANR are pulled live from the Play Developer Reporting API (28-day user-weighted, as of 2026-11-29). Apps below Play's minimum-user threshold show — (Vitals suppressed)._

#### Sideload (GitHub download stats)

_Active base ≈ a release's per-week APK pull while it is the latest, bot-discounted. Same base re-downloads each release; cumulative ≠ unique. iOS not measurable (AltStore mirrors the IPA)._

| App | Latest | Latest /week | Active sideload base | Downloads since last report (29d) | All-time APK dl |
|---|---|---|---|---|---|
| Bisq Easy Node (Android) | anode_1.0.0 | 371 | ~223–297 | 1,423 | 22,587 |
| Bisq Connect (Android) | connect_1.0.0 | 128 | ~77–102 | 289 | 10,429 |

| Release this month | Published | Time as the repository's latest release | APK downloads |
|---|---|---|---|
| anode_0.17.0 | 2026-11-06 | 18.7 days | 469 |
| anode_1.0.0 | 2026-11-26 | 21h | 371 |
| connect_1.0.0 | 2026-11-27 | 4.3 days | 128 |

_Automated update followers poll the repository's single "latest release", which any app's next release replaces. If downloads track this window more than the release's lifetime, much of the download count is automation, not people._

### Engagement & product health

_From the app's own privacy-preserving analytics — **opt-in only** (off by default) and with no per-device identity, so these are engagement floors, not user counts._

Total analytics events (month): **41,791** across opted-in installs.

| App | Events | Errors | New opt-ins | Opt-outs | Dashboard opens |
|---|---|---|---|---|---|
| Bisq Easy Node (Android) | 37,065 | 2 | 584 | 13 | 3,156 |
| Bisq Connect (Android) | 4,082 | 0 | 12 | 1 | 292 |
| Bisq Connect (iOS) | 644 | 1 | 8 | 0 | 58 |

#### Path to a trade

_Screen counts are views, not visits: a screen is counted again every time it is re-entered (Back, edit), so compare each step against app launches or month over month — not against the step before it._

| Step | Count | Per 100 app launches |
|---|---|---|
| Offerbook opened | 2,094 | 66.4 |
| Take offer — amount | 2,719 | 86.2 |
| Take offer — payment method | 1,869 | 59.3 |
| Take offer — payout address (first-time buyers only) | 610 | 19.3 |
| Take offer — review | 552 | 17.5 |
| **Trades started** | 254 | 8.1 |
| Create offer — started | 763 | 24.2 |
| Create offer — review | 274 | 8.7 |
| **Offers published — buy** | 0 | 0.0 |
| **Offers published — sell** | 0 | 0.0 |
| Offer publish failed | 0 | 0.0 |
| Own offers withdrawn | 0 | 0.0 |

_No offer publishes or publish failures were recorded this month: either nobody published from a version that reports them, or no such version was in use. The screen rows above still show how far the create-offer path got._

##### Week by week

| Week of | App launches | Take-offer reviews | Trades started | Started per 100 app launches | Completed (once per trade) | Completed (older versions) |
|---|---|---|---|---|---|---|
| 2026-10-26 | 86 | 9 | 6 | 7.0 | 0 | 1 |
| 2026-11-02 | 741 | 168 | 89 | 12.0 | 0 | 23 |
| 2026-11-09 | 812 | 153 | 61 | 7.5 | 0 | 29 |
| 2026-11-16 | 592 | 93 | 46 | 7.8 | 0 | 11 |
| 2026-11-23 | 838 | 113 | 47 | 5.6 | 0 | 21 |
| 2026-11-30 | 85 | 16 | 5 | 5.9 | 0 | 3 |

_Weeks run Monday–Sunday; the first and last can be partial, which is why the per-100 rate is the column to read._

##### By app version

| App | Version | Share of app's events | Trades started | Started per 100 app launches | Address step: provided / skipped / closed | Payout address confirmed | Out-of-sync |
|---|---|---|---|---|---|---|---|
| Bisq Easy Node (Android) | 0.17.0 | 52% | 113 | 7.9 | — | 2 (2%) | 220 |
| Bisq Easy Node (Android) | 0.16.0 | 18% | 49 | 10.0 | — | 33 (67%) | 53 |
| Bisq Easy Node (Android) | 1.0.0 | 18% | 30 | 7.8 | — | 0 | 41 |
| Bisq Easy Node (Android) | 0.13.0 | 7% | 24 | 11.6 | — | 14 (58%) | 24 |

_Only apps with enough trades to split, and versions with at least 5% of that app's events. The address step columns are blank (—) on versions that do not report them. Payout address confirmed is shown against trades started on that version. Out-of-sync counts trades on versions that report it once per trade, and detections per app session on older ones. Versions overlap in time with everything else that changed during the month, and small counts swing widely — treat differences as hints, not results._

#### Trade activity

- **254 trades started** in the window; **0 completed** once per trade on current app versions (0%), plus 88 completions from older versions, counted per session and not added (see below).
- Of the rest: 29 cancelled (11%), 76 rejected by the counterparty (30%), about 90 still in progress (35%), 0 errored (plus 7 errors from older versions).
- Non-completion is **mostly people, not the app**: 105 of 254 (41%) were user cancellations or counterparty rejections — read the completion rate primarily as a matching/liquidity signal, though app-caused friction can hide inside those cancels (see reasons below).
- **Step actions: 0 failed, 1 stalled** (stalled = the tap was accepted but the trade didn't advance within 45s). Completion % also understates the true rate: trades started late in the window haven't finished yet.
- **88 completions and 7 errors from older app versions are upper bounds:** a finished trade stays in open trades until the user closes it, and those versions report it again on every launch (and, on Bisq Connect, every reconnect) until then. Completion %, "still in progress" and month-over-month changes in completions are therefore approximate.
- **Payout address confirmed after starting: 62 of 254 trades started (24%)** (last month: 75%) — the first big drop-off after a trade starts.
- **382 out-of-sync detections from older app versions** — counted once per trade per app session, so one stuck trade is counted again on every restart: read it as how often users face a stuck trade, not as a number of trades. Fades out as users update.

| App | Started (taker) | Started (maker) | Completed | Completed (older versions) | Cancelled | Rejected | Errored | Errored (older versions) | Out of sync (trades) | Out-of-sync detections (older versions) |
|---|---|---|---|---|---|---|---|---|---|---|
| Bisq Easy Node (Android) | 236 | 0 | 0 | 49 | 23 | 67 | 0 | 7 | 0 | 343 |
| Bisq Connect (Android) | 10 | 0 | 0 | 34 | 5 | 5 | 0 | 0 | 0 | 39 |
| Bisq Connect (iOS) | 8 | 0 | 0 | 5 | 1 | 4 | 0 | 0 | 0 | 0 |

_Completed and Errored count once per trade (current app versions); the older-versions columns count per app session and are never added to them._

_Older app versions record a start only for the user who takes an offer, and re-count completions on restart (see above), so an app still on those versions shows more completions than starts. Both effects flatter the overall completion %. Current versions also record maker-side starts._

##### Why trades get interrupted

_From the optional single-tap reason chips on the cancel/reject dialog. Older app versions report no reason — shown as their own row._

_By app: Bisq Easy Node (Android) 90, Bisq Connect (Android) 10, Bisq Connect (iOS) 5 reason-tagged interrupts — **86% comes from Bisq Easy Node (Android)**, so read this table as that app's data this month._

| Reason | Cancelled | Rejected | Total |
|---|---|---|---|
| (chips skipped) | 12 | 42 | 54 |
| peer unresponsive | 6 | 9 | 15 |
| other | 2 | 11 | 13 |
| changed mind | 2 | 8 | 10 |
| payment method issue | 5 | 1 | 6 |
| too complex | 2 | 2 | 4 |
| no progress | 0 | 3 | 3 |
| _no reason data (older app versions)_ | 0 | 0 | 0 |

- Of interrupts on reason-capable versions, **51 of 105 (49%) tapped a reason chip** (the chips are optional).
- **3 `no progress` interrupt(s)** — the stuck-trade symptom; worth triaging against trade-protocol errors above (and a floor: stuck users who never cancel in-app aren't counted).
- Cancel timing (time since last witnessed state change): 22 under 1h (human decision), 7 after 1h+ (desync fingerprint), 0 of unknown age (no state change of that trade was witnessed by the app, e.g. it all happened while the app was closed or on a version that didn't keep the clock yet).

<details><summary>Full step breakdown</summary>

| Step | Count |
|---|---|
| trade.phase_buyer_1_setup_opened | 1,642 |
| trade.phase_buyer_2_fiat_opened | 856 |
| trade.phase_buyer_1_setup_reached | 690 |
| trade.phase_buyer_3_btc_reached | 452 |
| trade.phase_buyer_2_fiat_reached | 424 |
| trade.phase_buyer_3_btc_opened | 398 |
| trade.out_of_sync_detected | 382 |
| trade.phase_seller_2_fiat_opened | 283 |
| trade.taken | 254 |
| trade.phase_seller_2_fiat_reached | 103 |
| trade.completed | 88 |
| trade.phase_seller_1_setup_opened | 84 |
| trade.phase_seller_1_setup_reached | 83 |
| trade.fiat_sent_confirmed | 69 |
| trade.btc_address_confirmed | 62 |
| trade.phase_buyer_4_complete_opened | 61 |
| trade.phase_buyer_4_complete_reached | 58 |
| trade.btc_received_confirmed | 50 |
| trade.phase_seller_3_btc_opened | 49 |
| trade.rejected_unspecified | 42 |
| trade.phase_seller_3_btc_reached | 34 |
| trade.phase_seller_4_complete_reached | 30 |
| trade.rejected_other | 11 |
| trade.cancelled_unspecified_lt_1h | 10 |
| trade.phase_seller_4_complete_opened | 10 |
| trade.rejected_peer_unresponsive | 9 |
| trade.rejected_changed_mind | 8 |
| trade.errored | 7 |
| trade.cancelled_peer_unresponsive_lt_1h | 4 |
| trade.account_data_confirmed | 3 |
| trade.cancelled_payment_method_issue_lt_1h | 3 |
| trade.rejected_no_progress | 3 |
| trade.cancelled_changed_mind_lt_1h | 2 |
| trade.cancelled_payment_method_issue_1h_24h | 2 |
| trade.cancelled_peer_unresponsive_1h_24h | 2 |
| trade.rejected_too_complex | 2 |
| trade.cancelled_unspecified_1h_24h | 2 |
| trade.cancelled_too_complex_lt_1h | 2 |
| trade.rejected_payment_method_issue | 1 |
| trade.btc_address_stalled | 1 |
| trade.cancelled_other_1h_24h | 1 |
| trade.cancelled_other_lt_1h | 1 |

</details>

#### Community & contacts

| App | Hub | Discussions | Private messages | Contacts | Support |
|---|---|---|---|---|---|
| Bisq Easy Node (Android) | 1,416 | 1,792 | 667 | 507 | 322 |
| Bisq Connect (Android) | 131 | 163 | 91 | 51 | 21 |
| Bisq Connect (iOS) | 18 | 15 | 2 | 6 | 0 |

- The Community hub was opened 1,565 times — 49.6 per 100 app launches (screen views, not people).
- Contacts: 8 added and 10 removed by hand, 15 detail edits (tag / notes / trust score), 0 failed actions. Contacts the app adds automatically after a trade or chat are deliberately not counted, so removals can include those.

#### Language & notifications

_App language, reported when a user opts in, on app launch and on change — so it is weighted by how often people open the app, not a user count._

| Language | Signals | Share |
|---|---|---|
| en | 2,108 | 56% |
| pt-br | 561 | 15% |
| fr | 324 | 9% |
| de | 264 | 7% |
| es | 213 | 6% |
| it | 181 | 5% |
| ru | 58 | 2% |
| cs | 19 | 1% |
| other (3) | 30 | 1% |

| App | Push notifications on | Push notifications off |
|---|---|---|
| Bisq Connect (Android) | 1 | 12 |
| Bisq Connect (iOS) | 4 | 3 |

_Push state is reported once when a user opts in to analytics and again on every toggle, so it approximates the split among newly opted-in installs._

#### Errors & crashes (from analytics)

3 error event(s) across opted-in installs this month, 1 of them fatal.

No error or crash events from: Bisq Connect (Android).

<details><summary>Full error/crash breakdown</summary>

| App | Level | Title | Count |
|---|---|---|---|
| Bisq Easy Node (Android) | error | ExecutionException: bisq.network.tor.controller.exceptions.HsDescUploadFailedExc | 2 |
| Bisq Connect (iOS) | fatal | org.koin.core.error.InstanceCreationException: Could not create instance for '[F | 1 |

</details>

---
_Caveats: the analytics are opt-in (default off) with no per-device identity — a floor, not a total. GitHub counts every asset GET (bots inflate absolutes). Store numbers are the authoritative user counts._


---

## October 2026

_Generated 2026-11-02 · window: calendar month 2026-10, UTC — Play metrics are a 28-day average. Sources: **Play / TestFlight** (real audience), **GitHub** (sideload), **self-hosted analytics** (engagement, opt-in only)._

### Audience at a glance

- **Bisq Easy (node app):** ~6,140 active devices (Android only), the larger audience — plus an estimated sideload base on top (see below).
- **Bisq Connect:** ~1,335 across platforms (~600 Android active devices + ~735 iOS TestFlight testers), plus Android sideload.
- Channels are not deduplicable, so these are per-app pictures, not one global total. Store numbers are real device counts; sideload and analytics are floors.
- **iOS is ~55% of the Connect audience despite no App Store presence** (TestFlight + AltStore only) — validation of the sideload-first iOS strategy.

```
Audience by app (active devices / TestFlight testers)

Bisq Easy (node)  ██████████████████████████████████  6,140 (82%)
Bisq Connect      ███████  1,335 (18%)
```

```
Bisq Connect by platform

Android (Play active devices)  ████████████████████████████  600 (45%)
iOS (TestFlight testers)       ██████████████████████████████████  735 (55%)
```

### Month over month

_Change vs **2026-09**._

| Metric | This month | vs last month |
|---|---|---|
| Bisq Easy — active devices | 6,140 | ▲ +310 |
| Bisq Easy — MAU | 2,880 | ▼ −10 |
| Bisq Easy — DAU | 168 | ▼ −31 |
| Bisq Easy — rating | 3.55 | ±0 |
| Bisq Easy — new installs (28d) | 1,219 | ▼ −307 |
| Bisq Easy — uninstalls (28d) | 1,011 | ▼ −120 |
| Bisq Connect — audience (all platforms) | 1,335 | ▲ +138 |
| Bisq Connect — Android active devices | 600 | ▲ +58 |
| Bisq Connect — iOS testers | 735 | ▲ +80 |
| Bisq Connect — new iOS testers (30d) | 74 | ▼ −22 |
| Bisq Connect — MAU | 275 | ▲ +2 |
| Bisq Connect — rating | — | — |
| Sideload base — Easy (mid) | 149 | ▼ −241 |
| Sideload base — Connect (mid) | 85 | ▼ −32 |
| Analytics events (opted-in) | 37,153 | ▼ −2,773 |
| New opt-ins | 503 | ▼ −39 |
| App launches (opted-in) | 2,876 | ▼ −369 |
| Offerbook opens | 1,918 | ▼ −187 |
| Take-offer reviews | 408 | ▼ −156 |
| Trades started | 249 | ▼ −4 |
| Trades completed | 93 | ▲ +19 |
| Trade interrupts (cancelled + rejected) | 90 | ▼ −11 |
| Out-of-sync detections | 423 | ▲ +115 |
| Community hub opens | 1,288 | ▲ +46 |

> ⚠️ Trades started held at September's lower level (253 → 249) instead of recovering, while completions rose from 74 to 93. Started per 100 app launches dipped in the last week of the month (7.6); one week is not a trend yet.

> ⚠️ Bisq Easy 0.16.0 (bisq2 2.1.14) rejects payout data that requests a different amount than the trade amount. This explains 7 of the 13 failed payout-address steps; the app currently shows a generic error. A fix that has already shipped in `Bisq Connect 0.12.0` and will be released for Bisq Easy early November.

> ⚠️ Payout-address step, first full month: payout address confirmed after start is 75% (September: 79%), with Bisq Easy 0.15.0 at 87% and 0.16.0 at 82%. The step still only reports screen views, so we cannot yet tell how many first-time buyers provide an address up front versus skip.

> ⚠️ Out-of-sync detections rose from 308 to 423. The event is counted again on every app restart, so it cannot yet tell more stuck trades apart from more restarts.

> ⚠️ The four analytics additions proposed after the September report (out-of-sync once per trade, trade role, offer published, payout-address step outcome) have not shipped yet; they are carried forward.

> ⚠️ Sideload: connect_0.11.0 was the repository's latest release for about 3 days and got 190 APK downloads; connect_0.10.0 was latest for 3 minutes and got 52. This might mean most Connect downloads come from automated latest-release followers rather than people; not confirmed. Overlapping releases might also explain the lower Bisq Easy sideload estimate.

> ⚠️ Crash symbol uploads are working again since October 20 (Android mappings for both apps, iOS symbols for Connect 0.11.0), so new crash reports can be decoded. No iOS errors or crashes were reported in October.

> ⚠️ TestFlight in the last 30 days: 82 invite views, 74 accepted, 5 did not meet the criteria.

### Reach & audience

#### App stores

| App | Audience (active devices) | MAU | DAU | Total installs | New installs (28d) | Uninstalls (28d) | Rating |
|---|---|---|---|---|---|---|---|
| Bisq Connect (Android) | 600 | 275 | 12.8 | 2,380 | 171 | 142 | 4.5 |
| Bisq Easy Node (Android) | 6,140 | 2,880 | 168 | 22,100 | 1,219 | 1,011 | 3.55 |

Churn — uninstalls per 100 new installs: Bisq Easy 83, Bisq Connect (Android) 83. Growth is net of this turnover, so retention matters as much as acquisition.

_**Audience** = active devices (28-day average): devices with the app installed and used in the period — the truest 'how many people use it' number. **MAU** = monthly active users (unique users active in the last 28 days). **DAU** = daily active users (average per day over the period)._

_New installs and uninstalls are daily averages × 28 from the Play Console statistics export for 2026-10; audience comes from the same export unless it was entered by hand from the dashboard. The export lags: it currently covers 27 of 31 days (to 2026-10-27), so these are estimates from that part of the month. MAU/DAU, total installs and rating stay manual — Play exposes no API for those._

**Bisq Connect (iOS):** TestFlight testers 735 (74 new in the window), AltStore PAL installs — _(iOS active-user metrics aren't exposed like Play's; testers is the closest proxy)._

#### Stability (Play-measured, all installs)

| App | Crash-free | ANR rate | Rating |
|---|---|---|---|
| Bisq Connect (Android) | — | — | — |
| Bisq Easy Node (Android) | 99.78% | 0.22% | 3.55 |

_Crash-free & ANR are pulled live from the Play Developer Reporting API (28-day user-weighted, as of 2026-10-31). Apps below Play's minimum-user threshold show — (Vitals suppressed)._

#### Sideload (GitHub download stats)

_Active base ≈ a release's per-week APK pull while it is the latest, bot-discounted. Same base re-downloads each release; cumulative ≠ unique. iOS not measurable (AltStore mirrors the IPA)._

| App | Latest | Latest /week | Active sideload base | Downloads since last report (31d) | All-time APK dl |
|---|---|---|---|---|---|
| Bisq Easy Node (Android) | anode_0.16.0 | 213 | ~128–170 | 1,630 | 21,164 |
| Bisq Connect (Android) | connect_0.12.0 | 34 | ~73–97 | 505 | 10,140 |

_Only 34 APK downloads so far for connect_0.12.0, so the Bisq Connect (Android) base is estimated from connect_0.11.0 instead. A release that never becomes the repository's "latest release" (another app's release was published right after it) may be missed by automated update followers — which would also mean a large share of the usual download count is automation, not people._

### Engagement & product health

_From the app's own privacy-preserving analytics — **opt-in only** (off by default) and with no per-device identity, so these are engagement floors, not user counts._

Total analytics events (month): **37,153** across opted-in installs.

| App | Events | Errors | New opt-ins | Opt-outs | Dashboard opens |
|---|---|---|---|---|---|
| Bisq Easy Node (Android) | 33,334 | 10 | 480 | 7 | 3,000 |
| Bisq Connect (Android) | 3,424 | 3 | 16 | 0 | 279 |
| Bisq Connect (iOS) | 395 | 0 | 7 | 0 | 31 |

#### Path to a trade

_Screen counts are views, not visits: a screen is counted again every time it is re-entered (Back, edit), so compare each step against app launches or month over month — not against the step before it._

| Step | Count | Per 100 app launches |
|---|---|---|
| Offerbook opened | 1,918 | 66.7 |
| Take offer — amount | 2,055 | 71.5 |
| Take offer — payment method | 1,263 | 43.9 |
| Take offer — payout address (first-time buyers only) | 493 | 17.1 |
| Take offer — review | 408 | 14.2 |
| **Trades started** | 249 | 8.7 |
| Create offer — started | 715 | 24.9 |
| Create offer — review | 198 | 6.9 |

_The create-offer path ends at its review screen: there is no event yet for an offer actually being published._

##### Week by week

| Week of | App launches | Take-offer reviews | Trades started | Started per 100 app launches | Completed |
|---|---|---|---|---|---|
| 2026-09-28 | 376 | 51 | 33 | 8.8 | 6 |
| 2026-10-05 | 677 | 102 | 65 | 9.6 | 14 |
| 2026-10-12 | 650 | 94 | 57 | 8.8 | 16 |
| 2026-10-19 | 619 | 94 | 52 | 8.4 | 27 |
| 2026-10-26 | 554 | 67 | 42 | 7.6 | 30 |

_Weeks run Monday–Sunday; the first and last can be partial, which is why the per-100 rate is the column to read._

##### By app version

| App | Version | Share of app's events | Trades started | Started per 100 app launches | Payout address confirmed | Out-of-sync |
|---|---|---|---|---|---|---|
| Bisq Connect (Android) | 0.10.0 | 35% | 0 | 0.0 | 0 | 38 |
| Bisq Connect (Android) | 0.11.0 | 29% | 4 | 4.9 | 1 (25%) | 26 |
| Bisq Connect (Android) | 0.9.0 | 23% | 9 | 13.0 | 4 (44%) | 0 |
| Bisq Connect (Android) | 0.11.1 | 9% | 5 | 11.6 | 0 | 0 |
| Bisq Easy Node (Android) | 0.14.1 | 51% | 130 | 10.2 | 98 (75%) | 193 |
| Bisq Easy Node (Android) | 0.16.0 | 23% | 49 | 9.2 | 40 (82%) | 98 |
| Bisq Easy Node (Android) | 0.15.0 | 18% | 39 | 9.2 | 34 (87%) | 51 |

_Only apps with enough trades to split, and versions with at least 5% of that app's events. Payout address confirmed is shown against trades started on that version. Versions overlap in time with everything else that changed during the month, and small counts swing widely — treat differences as hints, not results._

#### Trade activity

- **249 trades started** in the window; **93 completed** (37%).
- Of the rest: 28 cancelled (11%), 62 rejected by the counterparty (25%), 88 still in progress (35%), 2 errored.
- Non-completion is **mostly people, not the app**: 90 of 249 (36%) were user cancellations or counterparty rejections — read the completion rate primarily as a matching/liquidity signal, though app-caused friction can hide inside those cancels (see reasons below).
- **Step actions: 14 failed, 6 stalled** (stalled = the tap was accepted but the trade didn't advance within 45s). Completion % also understates the true rate: trades started late in the window haven't finished yet.
- **Payout address confirmed after starting: 186 of 249 (75%)** (last month: 79%) — the first big drop-off after a trade starts.
- **423 out-of-sync detections** — a trade still in its initial state more than 10 minutes after being taken. Counted once per trade per app session, so one stuck trade is counted again on every restart: read it as how often users face a stuck trade, not as a number of trades.

| App | Started | Completed | Cancelled | Rejected | Errored | Out-of-sync |
|---|---|---|---|---|---|---|
| Bisq Easy Node (Android) | 227 | 59 | 22 | 56 | 2 | 359 |
| Bisq Connect (Android) | 21 | 34 | 6 | 5 | 0 | 64 |
| Bisq Connect (iOS) | 1 | 0 | 0 | 1 | 0 | 0 |

_"Started" is only recorded for the user who takes an offer. Trades where the user was the maker complete (or error) without a matching start, so an app used mostly by makers shows more completions than starts and the overall completion % is slightly flattered._

##### Why trades get interrupted

_From the optional single-tap reason chips on the cancel/reject dialog. Older app versions report no reason — shown as their own row._

_By app: Bisq Easy Node (Android) 78, Bisq Connect (Android) 9, Bisq Connect (iOS) 1 reason-tagged interrupts — **89% comes from Bisq Easy Node (Android)**, so read this table as that app's data this month._

| Reason | Cancelled | Rejected | Total |
|---|---|---|---|
| (chips skipped) | 11 | 19 | 30 |
| peer unresponsive | 4 | 17 | 21 |
| no progress | 2 | 12 | 14 |
| changed mind | 3 | 8 | 11 |
| other | 1 | 4 | 5 |
| payment method issue | 2 | 1 | 3 |
| too complex | 1 | 1 | 2 |
| banned account data (automatic) | 2 | 0 | 2 |
| price moved | 2 | 0 | 2 |
| _no reason data (older app versions)_ | 0 | 0 | 0 |

- Of interrupts on reason-capable versions, **58 of 88 (66%) tapped a reason chip** (the chips are optional).
- **14 `no progress` interrupt(s)** — the stuck-trade symptom; worth triaging against trade-protocol errors above (and a floor: stuck users who never cancel in-app aren't counted).
- Cancel timing (time since last witnessed state change): 18 under 1h (human decision), 7 after 1h+ (desync fingerprint), 1 of unknown age (no state change of that trade was witnessed by the app, e.g. it all happened while the app was closed or on a version that didn't keep the clock yet).

<details><summary>Full step breakdown</summary>

| Step | Count |
|---|---|
| trade.phase_buyer_1_setup_opened | 1,704 |
| trade.phase_buyer_2_fiat_opened | 827 |
| trade.phase_buyer_1_setup_reached | 722 |
| trade.phase_buyer_3_btc_opened | 497 |
| trade.phase_buyer_2_fiat_reached | 474 |
| trade.out_of_sync_detected | 423 |
| trade.phase_buyer_3_btc_reached | 305 |
| trade.taken | 249 |
| trade.phase_seller_2_fiat_opened | 222 |
| trade.btc_address_confirmed | 186 |
| trade.phase_seller_2_fiat_reached | 179 |
| trade.phase_seller_1_setup_reached | 111 |
| trade.completed | 93 |
| trade.fiat_sent_confirmed | 75 |
| trade.phase_buyer_4_complete_reached | 74 |
| trade.phase_buyer_4_complete_opened | 72 |
| trade.btc_received_confirmed | 65 |
| trade.phase_seller_1_setup_opened | 44 |
| trade.phase_seller_3_btc_reached | 24 |
| trade.rejected_unspecified | 19 |
| trade.phase_seller_4_complete_reached | 18 |
| trade.rejected_peer_unresponsive | 17 |
| trade.phase_seller_3_btc_opened | 16 |
| trade.btc_address_failed | 13 |
| trade.rejected_no_progress | 12 |
| trade.rejected_changed_mind | 8 |
| trade.cancelled_unspecified_lt_1h | 8 |
| trade.account_data_confirmed | 7 |
| trade.btc_address_stalled | 4 |
| trade.rejected_other | 4 |
| trade.cancelled_unspecified_1h_24h | 3 |
| trade.cancelled_peer_unresponsive_lt_1h | 3 |
| trade.phase_seller_4_complete_opened | 2 |
| trade.cancelled_banned_account_data_unknown | 2 |
| trade.cancelled_no_progress_lt_1h | 2 |
| trade.errored | 2 |
| trade.cancelled_other_lt_1h | 1 |
| trade.cancelled_payment_method_issue_1h_24h | 1 |
| trade.rejected_payment_method_issue | 1 |
| trade.account_data_stalled | 1 |
| trade.cancelled_changed_mind_1h_24h | 1 |
| trade.cancelled_payment_method_issue_lt_1h | 1 |
| trade.rejected_too_complex | 1 |
| trade.btc_received_stalled | 1 |
| trade.cancelled_peer_unresponsive_1h_24h | 1 |
| trade.cancelled_too_complex_lt_1h | 1 |
| trade.cancelled_price_moved_lt_1h | 1 |
| trade.cancelled_changed_mind_unknown | 1 |
| trade.cancelled_price_moved_1h_24h | 1 |
| trade.btc_received_failed | 1 |
| trade.cancelled_changed_mind_lt_1h | 1 |

</details>

#### Community & contacts

| App | Hub | Discussions | Private messages | Contacts | Support |
|---|---|---|---|---|---|
| Bisq Easy Node (Android) | 1,218 | 1,495 | 593 | 398 | 214 |
| Bisq Connect (Android) | 50 | 58 | 24 | 17 | 10 |
| Bisq Connect (iOS) | 20 | 21 | 11 | 10 | 0 |

- The Community hub was opened 1,288 times — 44.8 per 100 app launches (screen views, not people).
- Contacts: 8 added and 10 removed by hand, 4 detail edits (tag / notes / trust score), 1 failed actions. Contacts the app adds automatically after a trade or chat are deliberately not counted, so removals can include those.

#### Language & notifications

_App language, reported when a user opts in, on app launch and on change — so it is weighted by how often people open the app, not a user count._

| Language | Signals | Share |
|---|---|---|
| en | 2,062 | 61% |
| de | 307 | 9% |
| es | 263 | 8% |
| pt-br | 256 | 8% |
| fr | 222 | 7% |
| it | 176 | 5% |
| ru | 88 | 3% |
| cs | 14 | 0% |
| other (3) | 16 | 0% |

| App | Push notifications on | Push notifications off |
|---|---|---|
| Bisq Connect (Android) | 3 | 17 |
| Bisq Connect (iOS) | 5 | 2 |

_Push state is reported once when a user opts in to analytics and again on every toggle, so it approximates the split among newly opted-in installs._

#### Errors & crashes (from analytics)

13 error event(s) across opted-in installs this month, 1 of them fatal; most frequent: **Trade step 'btc_address' request failed: Bitcoin payment d** (7).

No error or crash events from: Bisq Connect (iOS).

<details><summary>Full error/crash breakdown</summary>

| App | Level | Title | Count |
|---|---|---|---|
| Bisq Easy Node (Android) | error | TradeActionException: Trade step 'btc_address' request failed: Bitcoin payment d | 7 |
| Bisq Connect (Android) | error | OperationCancelledException: Operation cancelled | 1 |
| Bisq Connect (Android) | error | TradeActionException: Trade step 'btc_received' request failed: Timed out waitin | 1 |
| Bisq Connect (Android) | error | IllegalArgumentException: Failed requirement. | 1 |
| Bisq Easy Node (Android) | error | OutOfMemoryError: Failed to allocate a 32 byte allocation with 24288 free bytes  | 1 |
| Bisq Easy Node (Android) | fatal | TimeoutException: com.android.internal.os.BinderInternal$GcWatcher.finalize() ti | 1 |
| Bisq Easy Node (Android) | error | HsDescUploadFailedException: Could not get onion address upload completed in 120 | 1 |

</details>

---
_Caveats: the analytics are opt-in (default off) with no per-device identity — a floor, not a total. GitHub counts every asset GET (bots inflate absolutes). Store numbers are the authoritative user counts._


---

## September 2026

_Generated 2026-10-02 · window: calendar month 2026-09, UTC — Play metrics are a 28-day average. Sources: **Play / TestFlight** (real audience), **GitHub** (sideload), **self-hosted analytics** (engagement, opt-in only)._

### Audience at a glance

- **Bisq Easy (node app):** ~5,830 active devices (Android only), the larger audience — plus an estimated sideload base on top (see below).
- **Bisq Connect:** ~1,197 across platforms (~542 Android active devices + ~655 iOS TestFlight testers), plus Android sideload.
- Channels are not deduplicable, so these are per-app pictures, not one global total. Store numbers are real device counts; sideload and analytics are floors.
- **iOS is ~55% of the Connect audience despite no App Store presence** (TestFlight + AltStore only) — validation of the sideload-first iOS strategy.

```
Audience by app (active devices / TestFlight testers)

Bisq Easy (node)  ██████████████████████████████████  5,830 (83%)
Bisq Connect      ███████  1,197 (17%)
```

```
Bisq Connect by platform

Android (Play active devices)  ████████████████████████████  542 (45%)
iOS (TestFlight testers)       ██████████████████████████████████  655 (55%)
```

### Month over month

_Change vs **2026-08**._

| Metric | This month | vs last month |
|---|---|---|
| Bisq Easy — active devices | 5,830 | ▲ +342 |
| Bisq Easy — MAU | 2,890 | ▲ +410 |
| Bisq Easy — DAU | 199 | ▲ +30 |
| Bisq Easy — rating | 3.55 | ±0 |
| Bisq Easy — new installs (28d) | 1,526 | ▲ +104 |
| Bisq Easy — uninstalls (28d) | 1,131 | ▲ +45 |
| Bisq Connect — audience (all platforms) | 1,197 | ▲ +153 |
| Bisq Connect — Android active devices | 542 | ▲ +54 |
| Bisq Connect — iOS testers | 655 | ▲ +99 |
| Bisq Connect — new iOS testers (30d) | 96 | ▼ −10 |
| Bisq Connect — MAU | 273 | ▲ +60 |
| Bisq Connect — rating | — | — |
| Sideload base — Easy (mid) | 390 | ▲ +244 |
| Sideload base — Connect (mid) | 117 | ▲ +15 |
| Analytics events (opted-in) | 39,926 | ▼ −536 |
| New opt-ins | 542 | ▼ −68 |
| App launches (opted-in) | 3,245 | ▼ −117 |
| Offerbook opens | 2,105 | ▼ −30 |
| Take-offer reviews | 564 | ▼ −346 |
| Trades started | 253 | ▼ −206 |
| Trades completed | 74 | ▼ −7 |
| Trade interrupts (cancelled + rejected) | 101 | ▼ −116 |
| Out-of-sync detections | 308 | — |
| Community hub opens | 1,242 | ▲ +1,214 |

> ⚠️ Trades started dropped from mid-September — the drop began before the 0.14.0 release (see Week by week) — while offerbook visits held steady. Infrastructure issues in the second half of the month might be part of the cause; this is not confirmed.

> ⚠️ August's Play audience was read from an export that only covered Aug 1–20 at the time. Restated from the complete export it is 5,488 active devices for Bisq Easy (published: 5,415) and 488 for Bisq Connect Android (published: 477); the deltas above use the restated values.

> ⚠️ From this report on, the analytics window is the exact calendar month (UTC) instead of the 30 days before generation.

### Reach & audience

#### App stores

| App | Audience (active devices) | MAU | DAU | Total installs | New installs (28d) | Uninstalls (28d) | Rating |
|---|---|---|---|---|---|---|---|
| Bisq Connect (Android) | 542 | 273 | 14.3 | 2,150 | 223 | 143 | — |
| Bisq Easy Node (Android) | 5,830 | 2,890 | 199 | 20,400 | 1,526 | 1,131 | 3.55 |

Churn — uninstalls per 100 new installs: Bisq Easy 74, Bisq Connect (Android) 64. Growth is net of this turnover, so retention matters as much as acquisition.

_**Audience** = active devices (28-day average): devices with the app installed and used in the period — the truest 'how many people use it' number. **MAU** = monthly active users (unique users active in the last 28 days). **DAU** = daily active users (average per day over the period)._

_New installs and uninstalls are daily averages × 28 from the Play Console statistics export for 2026-09; audience comes from the same export unless it was entered by hand from the dashboard. The export lags: it currently covers 20 of 30 days (to 2026-09-20), so these are estimates from that part of the month. MAU/DAU, total installs and rating stay manual — Play exposes no API for those._

**Bisq Connect (iOS):** TestFlight testers 655 (96 new in the window), AltStore PAL installs — _(iOS active-user metrics aren't exposed like Play's; testers is the closest proxy)._

#### Stability (Play-measured, all installs)

| App | Crash-free | ANR rate | Rating |
|---|---|---|---|
| Bisq Connect (Android) | — | — | — |
| Bisq Easy Node (Android) | 99.87% | 0.4% | 3.55 |

_Crash-free & ANR are pulled live from the Play Developer Reporting API (28-day user-weighted, as of 2026-09-30). Apps below Play's minimum-user threshold show — (Vitals suppressed)._

#### Sideload (GitHub download stats)

_Active base ≈ a release's per-week APK pull while it is the latest, bot-discounted. Same base re-downloads each release; cumulative ≠ unique. iOS not measurable (AltStore mirrors the IPA)._

| App | Latest | Latest /week | Active sideload base | Downloads since last report (31d) | All-time APK dl |
|---|---|---|---|---|---|
| Bisq Easy Node (Android) | anode_0.14.1 | 557 | ~334–446 | 2,194 | 19,534 |
| Bisq Connect (Android) | connect_0.10.0 | 18 | ~100–134 | 464 | 9,635 |

_Only 18 APK downloads so far for connect_0.10.0, so the Bisq Connect (Android) base is estimated from connect_0.9.0 instead. A release that never becomes the repository's "latest release" (another app's release was published right after it) may be missed by automated update followers — which would also mean a large share of the usual download count is automation, not people._

### Engagement & product health

_From the app's own privacy-preserving analytics — **opt-in only** (off by default) and with no per-device identity, so these are engagement floors, not user counts._

Total analytics events (month): **39,926** across opted-in installs.

| App | Events | Errors | New opt-ins | Opt-outs | Dashboard opens |
|---|---|---|---|---|---|
| Bisq Easy Node (Android) | 37,679 | 9 | 522 | 7 | 3,516 |
| Bisq Connect (Android) | 1,575 | 4 | 11 | 0 | 150 |
| Bisq Connect (iOS) | 672 | 0 | 9 | 0 | 59 |

#### Path to a trade

_Screen counts are views, not visits: a screen is counted again every time it is re-entered (Back, edit), so compare each step against app launches or month over month — not against the step before it._

| Step | Count | Per 100 app launches |
|---|---|---|
| Offerbook opened | 2,105 | 64.9 |
| Take offer — amount | 2,147 | 66.2 |
| Take offer — payment method | 1,113 | 34.3 |
| Take offer — payout address (first-time buyers only) | 171 | 5.3 |
| Take offer — review | 564 | 17.4 |
| **Trades started** | 253 | 7.8 |
| Create offer — started | 867 | 26.7 |
| Create offer — review | 251 | 7.7 |

_The create-offer path ends at its review screen: there is no event yet for an offer actually being published._

##### Week by week

| Week of | App launches | Take-offer reviews | Trades started | Started per 100 app launches | Completed |
|---|---|---|---|---|---|
| 2026-08-31 | 739 | 175 | 71 | 9.6 | 22 |
| 2026-09-07 | 896 | 165 | 88 | 9.8 | 27 |
| 2026-09-14 | 727 | 124 | 45 | 6.2 | 8 |
| 2026-09-21 | 629 | 77 | 40 | 6.4 | 14 |
| 2026-09-28 | 254 | 23 | 9 | 3.5 | 3 |

_Weeks run Monday–Sunday; the first and last can be partial, which is why the per-100 rate is the column to read._

##### By app version

| App | Version | Share of app's events | Trades started | Started per 100 app launches | Payout address confirmed | Out-of-sync |
|---|---|---|---|---|---|---|
| Bisq Easy Node (Android) | 0.13.0 | 51% | 128 | 9.1 | 94 (73%) | 219 |
| Bisq Easy Node (Android) | 0.14.0 | 19% | 35 | 7.2 | 28 (80%) | 42 |
| Bisq Easy Node (Android) | 0.11.0 | 16% | 54 | 9.1 | 40 (74%) | 0 |
| Bisq Easy Node (Android) | 0.14.1 | 9% | 14 | 5.4 | 11 (79%) | 28 |

_Only apps with enough trades to split, and versions with at least 5% of that app's events. Payout address confirmed is shown against trades started on that version. Versions overlap in time with everything else that changed during the month, and small counts swing widely — treat differences as hints, not results._

#### Trade activity

- **253 trades started** in the window; **74 completed** (29%).
- Of the rest: 44 cancelled (17%), 57 rejected by the counterparty (23%), 92 still in progress (36%), 24 errored.
- Non-completion is **mostly people, not the app**: 101 of 253 (40%) were user cancellations or counterparty rejections — read the completion rate primarily as a matching/liquidity signal, though app-caused friction can hide inside those cancels (see reasons below).
- **Step actions: 0 failed, 3 stalled** (stalled = the tap was accepted but the trade didn't advance within 45s). Completion % also understates the true rate: trades started late in the window haven't finished yet.
- **Payout address confirmed after starting: 199 of 253 (79%)** (last month: 64%) — the first big drop-off after a trade starts.
- **308 out-of-sync detections** — a trade still in its initial state more than 10 minutes after being taken. Counted once per trade per app session, so one stuck trade is counted again on every restart: read it as how often users face a stuck trade, not as a number of trades.

| App | Started | Completed | Cancelled | Rejected | Errored | Out-of-sync |
|---|---|---|---|---|---|---|
| Bisq Easy Node (Android) | 247 | 58 | 40 | 56 | 3 | 289 |
| Bisq Connect (Android) | 3 | 15 | 4 | 1 | 21 | 19 |
| Bisq Connect (iOS) | 3 | 1 | 0 | 0 | 0 | 0 |

_"Started" is only recorded for the user who takes an offer. Trades where the user was the maker complete (or error) without a matching start, so an app used mostly by makers shows more completions than starts and the overall completion % is slightly flattered._

##### Why trades get interrupted

_From the optional single-tap reason chips on the cancel/reject dialog. Older app versions report no reason — shown as their own row._

_By app: Bisq Easy Node (Android) 95, Bisq Connect (Android) 5 reason-tagged interrupts — **95% comes from Bisq Easy Node (Android)**, so read this table as that app's data this month._

| Reason | Cancelled | Rejected | Total |
|---|---|---|---|
| (chips skipped) | 21 | 28 | 49 |
| peer unresponsive | 6 | 10 | 16 |
| other | 6 | 6 | 12 |
| changed mind | 2 | 8 | 10 |
| payment method issue | 5 | 1 | 6 |
| no progress | 2 | 3 | 5 |
| too complex | 1 | 1 | 2 |
| _no reason data (older app versions)_ | 1 | 0 | 1 |

- Of interrupts on reason-capable versions, **51 of 100 (51%) tapped a reason chip** (the chips are optional).
- **5 `no progress` interrupt(s)** — the stuck-trade symptom; worth triaging against trade-protocol errors above (and a floor: stuck users who never cancel in-app aren't counted).
- Cancel timing (time since last witnessed state change): 19 under 1h (human decision), 7 after 1h+ (desync fingerprint), 17 of unknown age (no state change of that trade was witnessed by the app, e.g. it all happened while the app was closed or on a version that didn't keep the clock yet).

<details><summary>Full step breakdown</summary>

| Step | Count |
|---|---|
| trade.phase_buyer_1_setup_opened | 1,859 |
| trade.phase_buyer_2_fiat_opened | 1,304 |
| trade.phase_buyer_1_setup_reached | 1,027 |
| trade.phase_buyer_2_fiat_reached | 808 |
| trade.phase_buyer_3_btc_reached | 440 |
| trade.phase_buyer_3_btc_opened | 433 |
| trade.out_of_sync_detected | 308 |
| trade.taken | 253 |
| trade.btc_address_confirmed | 199 |
| trade.phase_seller_2_fiat_opened | 85 |
| trade.completed | 74 |
| trade.phase_buyer_4_complete_reached | 71 |
| trade.fiat_sent_confirmed | 69 |
| trade.phase_buyer_4_complete_opened | 62 |
| trade.btc_received_confirmed | 49 |
| trade.phase_seller_2_fiat_reached | 43 |
| trade.phase_seller_1_setup_reached | 34 |
| trade.phase_seller_1_setup_opened | 28 |
| trade.rejected_unspecified | 28 |
| trade.errored | 24 |
| trade.cancelled_unspecified_unknown | 10 |
| trade.rejected_peer_unresponsive | 10 |
| trade.rejected_changed_mind | 8 |
| trade.phase_seller_3_btc_reached | 6 |
| trade.cancelled_unspecified_lt_1h | 6 |
| trade.account_data_confirmed | 6 |
| trade.rejected_other | 6 |
| trade.phase_seller_3_btc_opened | 5 |
| trade.cancelled_peer_unresponsive_lt_1h | 5 |
| trade.cancelled_unspecified_1h_24h | 4 |
| trade.cancelled_other_lt_1h | 4 |
| trade.btc_address_stalled | 3 |
| trade.rejected_no_progress | 3 |
| trade.cancelled_payment_method_issue_unknown | 3 |
| trade.phase_seller_4_complete_reached | 3 |
| trade.cancelled_changed_mind_lt_1h | 2 |
| trade.cancelled_other_unknown | 2 |
| trade.cancelled_peer_unresponsive_unknown | 1 |
| trade.cancelled_payment_method_issue_1d_3d | 1 |
| trade.cancelled_unspecified_1d_3d | 1 |
| trade.rejected_payment_method_issue | 1 |
| trade.rejected_too_complex | 1 |
| trade.cancelled_too_complex_lt_1h | 1 |
| trade.cancelled_no_progress_unknown | 1 |
| trade.cancelled_payment_method_issue_lt_1h | 1 |
| trade.cancelled | 1 |
| trade.cancelled_no_progress_1d_3d | 1 |
| trade.phase_seller_4_complete_opened | 1 |

</details>

#### Community & contacts

| App | Hub | Discussions | Private messages | Contacts | Support |
|---|---|---|---|---|---|
| Bisq Easy Node (Android) | 1,221 | 1,532 | 300 | 646 | 138 |
| Bisq Connect (Android) | 15 | 10 | 11 | 23 | 0 |
| Bisq Connect (iOS) | 6 | 9 | 5 | 8 | 2 |

- The Community hub was opened 1,242 times — 38.3 per 100 app launches (screen views, not people).
- Contacts: 27 added and 24 removed by hand, 21 detail edits (tag / notes / trust score), 0 failed actions. Contacts the app adds automatically after a trade or chat are deliberately not counted, so removals can include those.

#### Language & notifications

_App language, reported when a user opts in, on app launch and on change — so it is weighted by how often people open the app, not a user count._

| Language | Signals | Share |
|---|---|---|
| en | 2,352 | 59% |
| de | 465 | 12% |
| es | 344 | 9% |
| fr | 333 | 8% |
| it | 185 | 5% |
| pt-br | 183 | 5% |
| ru | 91 | 2% |
| tr | 13 | 0% |
| other (3) | 9 | 0% |

| App | Push notifications on | Push notifications off |
|---|---|---|
| Bisq Connect (Android) | 2 | 10 |
| Bisq Connect (iOS) | 8 | 1 |

_Push state is reported once when a user opts in to analytics and again on every toggle, so it approximates the split among newly opted-in installs._

#### Errors & crashes (from analytics)

13 error event(s) across opted-in installs this month, 3 of them fatal; most frequent: **Trade protocol error: Mediators do not match** (4).

No error or crash events from: Bisq Connect (iOS).

<details><summary>Full error/crash breakdown</summary>

| App | Level | Title | Count |
|---|---|---|---|
| Bisq Easy Node (Android) | error | HsDescUploadFailedException: Could not get onion address upload completed in 120 | 2 |
| Bisq Connect (Android) | error | URLDecodeException: Trade protocol error: Mediators do not match. | 2 |
| Bisq Easy Node (Android) | error | TradeProtocolException: Trade protocol error: Mediators do not match. | 2 |
| Bisq Easy Node (Android) | error | RuntimeException: java.util.concurrent.TimeoutException: We got called a repeate | 1 |
| Bisq Easy Node (Android) | fatal | DiagnosticCoroutineContextException | 1 |
| Bisq Easy Node (Android) | fatal | OutOfMemoryError: Failed to allocate a 32 byte allocation with 48 free bytes and | 1 |
| Bisq Connect (Android) | error | JobCancellationException: Job was cancelled | 1 |
| Bisq Easy Node (Android) | fatal | TimeoutException: java.util.concurrent.Executors$FinalizableDelegatedExecutorSer | 1 |
| Bisq Connect (Android) | error | URLDecodeException: Trade protocol error: class bisq.trade.TradeService cannot b | 1 |
| Bisq Easy Node (Android) | error | ConcurrentModificationException | 1 |

</details>

---
_Caveats: the analytics are opt-in (default off) with no per-device identity — a floor, not a total. GitHub counts every asset GET (bots inflate absolutes). Store numbers are the authoritative user counts._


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

