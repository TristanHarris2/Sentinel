# VBoard — Android remote control for the V5 Band Sweep server

Kotlin + Jetpack Compose app. The bot runs on your VPS (server.py); this app
is the control surface. MT5 credentials never touch the phone — the app holds
only the server URL and the X-Api-Key, in EncryptedSharedPreferences.

## Screens
- **Dashboard** — server/MT5/trading status, live equity, today's risk rails
  (trades, losses, realized PnL), journal stats, Start/Stop, kill switch
  (with confirmation dialog).
- **Positions** — live open positions with SL/TP and floating PnL.
- **Journal** — recent trades with side, RR, exit reason, PnL.
- **Settings** — server URL + API key, risk-per-trade slider (0.1–1.0%;
  the 1% ceiling is also enforced server-side so the app can't over-risk).

Polling: every 15s while the app is open.

## Build
1. Open the project in Android Studio (Hedgehog+ / AGP 8.5).
2. Let Gradle sync (deps: Compose BOM 2024.06, Retrofit 2.11, security-crypto).
3. Run on a device with `Run > app`, or build an APK via
   `Build > Build Bundle(s)/APK(s) > Build APK(s)`.

No gradle wrapper binary is bundled — Android Studio generates it on first
sync, or run `gradle wrapper` if you have Gradle installed.

## Connect
1. Start the server on the VPS (see server README). Note the API key you set
   in VB_API_KEY.
2. In the app: Settings -> Server URL (`http://<vps-ip>:8420` to test,
   HTTPS before live) -> API key -> Save & connect.
3. Dashboard shows three dots: Server / MT5 / Trading. Press Start.

## Security checklist before live money
- [ ] HTTPS in front of the server (Caddy, nginx, or Cloudflare tunnel)
- [ ] Flip `usesCleartextTraffic` to `false` in AndroidManifest.xml
- [ ] Long random API key (32+ bytes), not a word
- [ ] VPS firewall: only 443/8420 exposed, RDP locked to your IP

## Wiring reference
- api/TradingApi.kt — Retrofit interface (mirrors server endpoints)
- api/ApiClient.kt — OkHttp/Retrofit builder, URL-change aware
- data/Prefs.kt — encrypted storage
- vm/BotViewModel.kt — polling + actions + UI state
- ui/* — Compose screens
