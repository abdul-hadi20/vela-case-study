# Vela: AI Astrology and Wellness App

**Case study** of a product I built as a developer at AuraTek AI (Lahore, Pakistan).

> Vela is owned by AuraTek AI. Its source code is private. This repository contains no proprietary code; it describes the product and my contribution.

Live on the App Store and Google Play.

## Problem

Astrology apps hand you a horoscope and stop. Wellness apps track habits but know nothing about the person using them. Neither gives a reason to return daily, and neither earns anything past a flat paywall.

## Solution

A Flutter app holding personalised astrology and daily wellness together, with an AI coach that reads both:

- **Astrology** — daily horoscopes, birth charts, compatibility, numerology and moon phases from a third-party astrology API.
- **Graphomind** — AI handwriting analysis.
- **Eluna** — an AI chat coach on Google Gemini and DeepSeek, with a daily message allowance set by plan.
- **Wellness** — hydration tracking, sleep insights and group challenges joined by deep-link invite.
- **Revenue** — RevenueCat subscriptions in two tiers, plus a free tier funded by rewarded ads.

```mermaid
flowchart LR
    U[Users] -->|iOS and Android| APP[Flutter app]
    APP <--> FB[Firebase<br/>auth, data, storage, push]
    APP --> RC[RevenueCat<br/>Premium, Platinum, trial]
    APP --> AD[AdMob<br/>rewarded ads, free tier]
    APP --> PX[Cloud Functions proxy]
    PX --> AI[Gemini and DeepSeek]
    PX --> AS[Astrology API]
```

## My role

- Built the astrology engine and the screens that present it
- Built Graphomind and the Eluna chat coach, including the model integration
- Built the subscription business on RevenueCat: two paid tiers, upgrades and downgrades, store-decided trial eligibility, and a free tier funded by AdMob rewarded ads with consent and tracking-permission handling
- Full Spanish and English localisation, with Spanish as the default binary locale
- Release engineering for Play's 2026 requirements (Billing 8, targetSdk 36, 16 KB page sizes) and current Xcode iOS targets

## Security work

- Moved the Gemini, DeepSeek and astrology API keys out of the shipped client into a Cloud Functions proxy, so no key ships in the binary
- Rewrote Firestore rules: horoscope readings write-once so they cannot be defaced, group writes no longer cascading across a whole group, unguessable group IDs and invite codes, and support submissions no longer readable by every signed-in user
- Removed placeholder fallback data that could be mistaken for real readings

## Stack

Flutter, Dart, Provider, GetIt, Dio, Firebase (Realtime Database, Cloud Functions, Storage, Authentication, Cloud Messaging), RevenueCat, Google AdMob, Google Gemini, DeepSeek.

## What is not here

No source code, client data, keys or screenshots of the product.

## Related

- Profile and other case studies: [github.com/abdul-hadi20](https://github.com/abdul-hadi20)
- LinkedIn: [linkedin.com/in/abdulhadi1105](https://www.linkedin.com/in/abdulhadi1105/)
