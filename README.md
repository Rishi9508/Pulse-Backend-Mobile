# Pulse — Mobile + Backend Engineering Assessment

A compact mock audio-call app built for the **Android Kotlin + Jetpack Compose** track, with a Node.js/Express API. Media is intentionally mocked: there is no WebRTC, microphone capture, or audio vendor integration.

## Architecture

- `android/`: Native Android client (Kotlin, Jetpack Compose, Retrofit).
- `backend/`: Express API, JWT authentication, in-memory seeded data, Jest tests.
- The backend owns wallet balance, elapsed-time billing, and call state. The client only displays server responses and sends a heartbeat every 15 seconds.

## Requirements

- Node.js 18+ and npm.
- Android Studio with Android SDK 35 and JDK 17 (Android Studio's bundled JBR is suitable).
- Android emulator, or a physical Android phone on the same Wi-Fi network as the computer.

## Run the backend

```bash
cd backend
npm install
npm test
npm start
```

The API listens on `http://localhost:3000`. Check it with `GET /health`.

The backend uses an in-memory store because the assessment explicitly permits SQLite **or an in-memory store**. Restarting the server resets the seeded account and wallet.

## Run the Android app

1. Open the `android/` folder in Android Studio.
2. Allow Gradle sync and install any requested SDK components.
3. Start the backend on your computer (`npm start`).
4. Run the `app` configuration on an Android emulator.

The emulator uses `http://10.0.2.2:3000/` to reach the host computer. For a physical phone, edit `BASE_URL` in `android/app/src/main/java/com/example/pulse/data/Api.kt` to `http://YOUR_COMPUTER_LAN_IP:3000/` and ensure the phone and computer share a network. The backend binds to `0.0.0.0` for this purpose.

## Test account and demo flow

- Phone: `+910000000001`
- OTP: tap **Request OTP**. The mock OTP is returned in the development response and displayed in the app status message. Enter it and tap **Verify and sign in**.
- Initial wallet balance: ₹0.
- Tap **Top up** with `5`.
- Tap **Call Asha**.
- The client sends a heartbeat every 15 seconds. The server charges ₹1 per started minute. The displayed balance updates from the server heartbeat response.
- Tap **End call**, or leave the call running until the server ends it at zero balance.

## API

| Method | Endpoint | Purpose |
|---|---|---|
| POST | `/auth/otp/request` | Generate a development OTP for the seeded phone |
| POST | `/auth/otp/verify` | Verify OTP and issue JWT |
| GET | `/wallet` | Read authenticated wallet balance |
| POST | `/wallet/topups` | Add a whole-rupee mock top-up (`{ "amount": 5 }`) |
| POST | `/calls` | Start a call (`{ "listener_id": "asha" }`) |
| POST | `/calls/:id/heartbeat` | Reconcile elapsed time and billing |
| POST | `/calls/:id/end` | End a call |

All endpoints except OTP request/verify and health require `Authorization: Bearer <token>`.

## Billing decision

No amount is held at call start. The first heartbeat reconciles the first started minute and debits ₹1. The server computes `ceil(elapsed_seconds / 60)` and charges only the difference from the number of minutes already billed. Therefore, repeated heartbeats within one started minute cannot charge twice, and a 61-second call is billed ₹2. If the wallet cannot cover all elapsed started minutes, the server deducts only the remaining affordable whole minutes and ends the call immediately. A zero balance also ends the call; later heartbeats cannot debit again.

## Tests

Run `cd backend && npm test`. Tests cover duplicate heartbeats in one minute, 61-second billing, and automatic termination at zero without an extra debit.

## Security / production limitations

This is an assessment demo, not production payment/auth infrastructure. OTP is intentionally mocked and returned only outside production mode; JWT secret must be replaced; the store is in-memory; CORS is open; top-up is unauthenticated payment simulation (but the endpoint itself is authenticated); and the client uses cleartext HTTP for local development. A production build should use HTTPS, durable storage, rate limits, real SMS/payment verification, secret management, and stricter network policies.
