# My Budget

An Android expense tracker for people who spend in more than one currency.
Every expense keeps the exchange rate of the day it was made, recurring bills are charged automatically, and budgets warn you at 80% and 100%.

- **Android app:** Kotlin, Jetpack Compose (Material 3), MVVM, Retrofit / OkHttp — `android/`
- **Server:** Node.js, Express 5, TypeScript — `server/`
- **Database:** PostgreSQL 17 in Docker
- **API docs:** [`docs/api.md`](docs/api.md), [`docs/auth.md`](docs/auth.md)

## Run it

The app needs the server to be running. Start the server first.

### 1. Start the server

Requirements: [Docker Desktop](https://www.docker.com/products/docker-desktop/) and [Node.js](https://nodejs.org/) 24.2 or newer.

```bash
cd server
cp .env.example .env        # Windows: copy .env.example .env
docker compose up -d        # starts PostgreSQL
npm install
npm start                   # MyBudget server listening on http://localhost:8080
```

The server creates the database tables on first start.

### 2a. Install the APK (quickest)

Download the ready-made APK, **MyBudget.apk**, from this repository’s [**Releases** page](https://github.com/AymericBretin/Team_Project_Mobile_Development/releases/latest).

1. Start an Android emulator with **Android 14 (API 34) or newer**.
2. Drag `MyBudget.apk` onto the emulator window, or run `adb install MyBudget.apk`.
3. Open **My Budget** and tap **Sign up** to create an account.

The APK connects to `http://10.0.2.2:8080`, which is the emulator's address for the computer it runs on. So the server must run on the same computer as the emulator.

### 2b. Build from source

Open the `android/` folder in Android Studio (latest version), wait for the Gradle sync, choose an emulator with API 34+, and press **Run**.

### On a real phone

Connect the phone by USB, then:

```bash
adb reverse tcp:8080 tcp:8080
cd android
./gradlew installDebug -PapiBaseUrl=http://localhost:8080/
```

## Tests

```bash
cd android && ./gradlew test     # 70 unit tests
cd server && npm test            # 7 integration tests (needs the database running)
```

## Features

- **Home:** spending this month vs. budget, 6-month chart, spending by category, upcoming bills
- **Expenses:** search by text or `#tag`, filter by period and category
- **Bills:** weekly, monthly or yearly; charged automatically on the due date (Jan 31 → Feb 28 → Mar 31)
- **Budgets:** a monthly budget and budgets per category, with warnings at 80% and 100%
- **Profile:** main currency (30 currencies) and custom categories
- **Multi-currency:** official ECB rates (via the Frankfurter API) for each expense’s date
- **Security:** scrypt password hashing, 15-minute access tokens, single-use refresh tokens, session encrypted with the Android Keystore
- **Offline:** the last data is cached on the phone, so the app opens instantly and can be read offline
