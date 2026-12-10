# Sanjeev Kumar Singh

Software Development Engineer II at AlignTogether, Bhopal, with more than 2 years of production work. In my own time, I make tools that run on your device or on your own server.

[sanjeevnode.in](https://sanjeevnode.in) · [LinkedIn](https://www.linkedin.com/in/sanjeevnode/) · [Email](mailto:sanjeevnode@gmail.com) · [Stack Overflow](https://stackoverflow.com/users/sanjeev-singh) · [Kaggle](https://www.kaggle.com/mlbysanjeev)

## Quote of the day

<!--QUOTE_START-->
> Code is the architecture of thought made visible. Every line you write is a bridge between a problem and a possibility. Keep building, keep breaking, and keep refining—you are crafting the future one function at a time.
<!--QUOTE_END-->

## What I do

- **Backends.** I own the data, business and API layers of multi-tenant FastAPI platforms.
- **Pipelines.** My pipelines use durable queues, idempotent syncs, retries with backoff and dead-letter queues.
- **Apps.** My Flutter apps are on the Play Store and the App Store.
- **Machine learning.** I take a project from raw sensor recordings to a trained model that runs on a live stream.
- **Security.** My projects use zero-knowledge encryption, OAuth2 with PKCE, TOTP multi-factor sign-in and signed webhooks.

## New projects

### Handyman

<a href="https://github.com/sanjeevnode/handyman"><img src="https://raw.githubusercontent.com/sanjeevnode/handyman/main/docs/screenshots/home.png" alt="Handyman's Home screen: free space on drive C, the space freed in each of the last 8 weeks, and the power buttons" width="100%"></a>

A free, open-source Windows app that keeps your PC tidy from the system tray. It clears junk files and old build folders, sorts your folders and closes your apps when you stop for the day. Every task is When → If → Do, and it runs with the window closed.

`Windows 10 and 11 · Rust · TypeScript` · [Code](https://github.com/sanjeevnode/handyman) · [Download](https://github.com/sanjeevnode/handyman/releases/latest)

### Locraft

<a href="https://locraft.sanjeevnode.in"><img src="https://raw.githubusercontent.com/sanjeevnode/Locraft/main/public/og.png" alt="Locraft: every file tool, on your device" width="100%"></a>

248 tools for images, PDFs, documents, archives, text and developer data, plus everyday calculators and converters. Every tool runs in your browser, so Locraft never uploads your files. Locraft installs as an app and works offline.

`Runs in your browser · no uploads · no account · Astro · TypeScript` · [locraft.sanjeevnode.in](https://locraft.sanjeevnode.in) · [Code](https://github.com/sanjeevnode/Locraft)

### Rewrite for Android

<p>
  <a href="https://github.com/sanjeevnode/droid-rewrite"><picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/sanjeevnode/droid-rewrite/main/docs/screenshots/sheet-result-dark.png">
    <img src="https://raw.githubusercontent.com/sanjeevnode/droid-rewrite/main/docs/screenshots/sheet-result-light.png" alt="The Rewrite sheet over a chat, with the rewritten text and the Replace button" width="32%">
  </picture></a>
  <a href="https://github.com/sanjeevnode/droid-rewrite"><picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/sanjeevnode/droid-rewrite/main/docs/screenshots/sheet-compare-dark.png">
    <img src="https://raw.githubusercontent.com/sanjeevnode/droid-rewrite/main/docs/screenshots/sheet-compare-light.png" alt="The Compare view, with the removed and the added words" width="32%">
  </picture></a>
  <a href="https://github.com/sanjeevnode/droid-rewrite"><picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/sanjeevnode/droid-rewrite/main/docs/screenshots/home-dark.png">
    <img src="https://raw.githubusercontent.com/sanjeevnode/droid-rewrite/main/docs/screenshots/home-light.png" alt="The Rewrite home screen" width="32%">
  </picture></a>
</p>

Rewrite adds **Rewrite** to the Android text-selection menu. Select text in any app and tap Rewrite. A Gemini, OpenAI or Anthropic model rewrites it in the personality you choose, with your own API key. The built-in personality writes ASD-STE100 Simplified Technical English.

`Android 8+ · no ads or tracking · Kotlin · Jetpack Compose` · [Code](https://github.com/sanjeevnode/droid-rewrite) · [Download APK](https://github.com/sanjeevnode/droid-rewrite/releases/latest)

## Earlier projects

- **[AuthForge](https://app.authforge.sanjeevnode.in/)**<br>
  A self-hosted identity platform with TOTP multi-factor sign-in and control of sessions and trusted devices. It is also an OAuth2 + PKCE provider, so other apps can show "Sign in with AuthForge". A Flutter authenticator app makes RFC 6238 codes offline.<br>
  `Self-hosted · FastAPI · React · Flutter · PostgreSQL · Redis`

- **[PlanMyTrip](https://planmytrip.sanjeevnode.in/)**<br>
  Group travel in one place: itineraries, shared expenses, shared albums and payment collection. The server checks the signature of each Razorpay webhook, and a repeated webhook changes nothing. Photos go directly to S3-compatible storage, and a background job makes the thumbnails. A live activity feed uses WebSockets, and scheduled emails remind the group.<br>
  `Next.js · FastAPI · PostgreSQL · Razorpay · S3`

- **[MyPassword](https://mypassword.sanjeevnode.in/)**<br>
  A zero-knowledge password vault. All cryptography runs in the browser, so keys never reach the server. It uses AES-256-GCM envelope encryption and Argon2id in WebAssembly. The vault locks after a period of inactivity, and a new master password re-encrypts all of it.<br>
  `Keys stay in the browser · Next.js · TypeScript · Firebase · WebAssembly`

- **[Rewrite for Windows](https://github.com/sanjeevnode/win_rewrite_app)**<br>
  One hotkey rewrites the selected text in place with the Gemini API, in any app. It keeps your clipboard, runs from the system tray and has an automated installer.<br>
  `Windows · AutoHotkey v2 · Lua · Gemini API`

- **[BlogGen](https://blog.sanjeevnode.in/)**<br>
  A blogging platform to write, manage and publish posts. Authors sign in with Google, and Firestore security rules control access.<br>
  `Next.js · TypeScript · Firebase · Tailwind CSS`

- **[Trimly](https://trimly.sanjeevnode.in/)**<br>
  A URL shortener on the Next.js App Router. Server Actions do the work on the server, and MongoDB keeps link lookups fast.<br>
  `Next.js · Server Actions · MongoDB`

## Stack

- **Languages:** Python, Dart, TypeScript, JavaScript, Kotlin, Rust, SQL
- **Backend:** FastAPI, Flask, Node.js, Express.js, Odoo, SQLAlchemy, REST, WebSockets
- **Frontend and mobile:** Flutter, BLoC, Jetpack Compose, Next.js, React, Tailwind CSS
- **Machine learning:** PyTorch, TensorFlow, Keras, OpenCV, YOLOv8, scikit-learn, Pandas, NumPy, FFmpeg
- **Cloud and DevOps:** AWS (Lambda, EventBridge, SQS, SES, S3, EC2, SageMaker), Docker, Kafka, MQTT, CI/CD
- **Databases:** PostgreSQL, MySQL, MongoDB, SQLite, Redis, Realm, Hive

## GitHub activity

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://github-profile-summary-cards.vercel.app/api/cards/profile-details?username=sanjeevnode&theme=github_dark">
  <img src="https://github-profile-summary-cards.vercel.app/api/cards/profile-details?username=sanjeevnode&theme=github" alt="Contributions per month, with the totals for stars, commits, pull requests and issues" width="100%">
</picture>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://streak-stats.demolab.com/?user=sanjeevnode&theme=github-dark-blue&hide_border=true">
  <img src="https://streak-stats.demolab.com/?user=sanjeevnode&hide_border=true&ring=0366D6&fire=0366D6&currStreakLabel=0366D6" alt="Total contributions, current streak and longest streak" width="59%">
</picture>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://github-profile-summary-cards.vercel.app/api/cards/repos-per-language?username=sanjeevnode&theme=github_dark">
  <img src="https://github-profile-summary-cards.vercel.app/api/cards/repos-per-language?username=sanjeevnode&theme=github" alt="Repositories per language" width="39%">
</picture>
