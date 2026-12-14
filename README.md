<p align="center">
  <img src="assets/banner.svg" alt="Ronak Film — روناک فیلم، خانه سینمایی شما. Android and Android TV streaming apps.">
</p>

# RonakFilm

<p align="center">
  <strong>A video-on-demand experience for Android Mobile and Android TV</strong><br/>
  Built and published by <strong>Ertebat Gostaran Ronak Company</strong>
</p>

<p align="center">
  <a href="https://ronakfilm.com">Official Website</a> ·
  <a href="https://cafebazaar.ir/app/com.ronak.ronakfilm">Cafe Bazaar</a> ·
  <a href="https://myket.ir/app/com.ronak.ronakfilm">Myket</a>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Kotlin-Android-7F52FF?style=flat-square&logo=kotlin&logoColor=white" alt="Kotlin" />
  <img src="https://img.shields.io/badge/UI-Jetpack%20Compose-4285F4?style=flat-square&logo=jetpackcompose&logoColor=white" alt="Jetpack Compose" />
  <img src="https://img.shields.io/badge/Platform-Android-3DDC84?style=flat-square&logo=android&logoColor=white" alt="Android" />
  <img src="https://img.shields.io/badge/Platform-Android%20TV-3DDC84?style=flat-square&logo=android&logoColor=white" alt="Android TV" />
  <img src="https://img.shields.io/badge/Media-Android%20Media3-FF6F00?style=flat-square&logo=android&logoColor=white" alt="Android Media3" />
  <img src="https://img.shields.io/badge/Status-Published-success?style=flat-square" alt="Published" />
  <img src="https://img.shields.io/badge/License-Proprietary-lightgrey?style=flat-square" alt="Proprietary license" />
</p>

RonakFilm is a video-on-demand (VOD) product for watching movies and series on Android phones, tablets, and Android TV devices. The product is developed by **Ertebat Gostaran Ronak Company** and has been published for users through **Cafe Bazaar** and **Myket**.

This repository is a **public portfolio and project overview**. The production source code is maintained in the company's private, self-hosted GitLab environment and is intentionally not included here.

---

## Product at a glance

- **Product:** RonakFilm
- **Category:** Video on Demand (VOD) / Media Streaming
- **Platforms:** Android Mobile and Android TV
- **Distribution:** Cafe Bazaar and Myket
- **Website:** [ronakfilm.com](https://ronakfilm.com)
- **Product company:** Ertebat Gostaran Ronak Company
- **Source availability:** Private company repository; not included in this GitHub project

## Screenshots

The following screenshots provide a visual overview of the published application.

### Mobile

<p align="center">
  <img src="screenshots/mobile/home.jpg" width="160" alt="RonakFilm home page"/>
  <img src="screenshots/mobile/details.jpg" width="160" alt="RonakFilm media details"/>
  <img src="screenshots/mobile/episodes.jpg" width="160" alt="RonakFilm series episodes"/>
  <img src="screenshots/mobile/genres.jpg" width="160" alt="RonakFilm genres"/>
  <img src="screenshots/mobile/collections.jpg" width="160" alt="RonakFilm curated collections"/>
  <img src="screenshots/mobile/lucky-wheel.jpg" width="160" alt="RonakFilm daily lucky wheel"/>
  <img src="screenshots/mobile/profile.jpg" width="160" alt="RonakFilm profile"/>
</p>

### Android TV

<p align="center">
  <img src="screenshots/tv/tv-home.jpg" width="400" alt="RonakFilm Android TV home"/>
  <img src="screenshots/tv/tv-details.jpg" width="400" alt="RonakFilm Android TV media details"/>
</p>
<p align="center">
  <img src="screenshots/tv/tv-episodes.jpg" width="400" alt="RonakFilm Android TV episodes"/>
  <img src="screenshots/tv/tv-categories.jpg" width="400" alt="RonakFilm Android TV categories"/>
</p>
<p align="center">
  <img src="screenshots/tv/tv-search.jpg" width="400" alt="RonakFilm Android TV search"/>
</p>

## Main capabilities

### Streaming and playback
- Video playback powered by **Android Media3 / ExoPlayer**.
- Streaming support for HLS and DASH content.
- Video quality selection, including automatic quality and available resolutions.
- Audio-track and subtitle selection and customization.
- Playback continuity features such as next-episode playback and skip-intro/credits experiences.
- Playback and network-state handling designed for real-world streaming conditions.

### Discovery and user experience
- Content discovery, search, and filtering.
- Dedicated experiences for Android phones and Android TV.
- Remote-control and D-pad-friendly navigation on TV.
- Compose-based interfaces with Material Design components.
- Notifications and user engagement features.

### Personalization and family experience
- Dedicated Kids experiences for mobile and TV.
- Child-oriented content access and parental-control related features.
- Watch-related tools and personalized content interactions.

### Engagement and monetization
- Rewards and coin-related experiences.
- In-app purchase integrations for supported distribution channels.
- Advertising integration where enabled by the product configuration.

> Feature availability may vary by app variant, distribution channel, account, and backend configuration.

## Android applications

RonakFilm is delivered through multiple Android client experiences:

| Client | Platform | Purpose |
|---|---|---|
| RonakFilm Mobile | Android phones and tablets | Main VOD experience |
| RonakFilm TV | Android TV | TV-focused browsing and playback |
| RonakFilm Kids | Android phones and tablets | Kids-focused experience |
| RonakFilm Kids TV | Android TV | Kids-focused TV experience |

## Technical overview

The Android clients are built around a shared foundation and platform-specific application experiences.

```mermaid
flowchart TB
    User[Viewer]
    subgraph Clients[Android Applications]
        Mobile[RonakFilm Mobile]
        TV[RonakFilm TV]
        Kids[RonakFilm Kids]
        KidsTV[RonakFilm Kids TV]
    end

    subgraph Shared[Shared Android Foundation]
        UI[Jetpack Compose UI]
        Domain[Application and Domain Logic]
        Data[Repositories and Data Sources]
        Media[Media3 Playback]
        Local[Local Persistence and Preferences]
    end

    Services[RonakFilm Platform Services]

    User --> Clients
    Clients --> UI
    UI --> Domain
    Domain --> Data
    Domain --> Media
    Domain --> Local
    Data <--> Services
```

*This is a high-level product view for portfolio purposes, not an exact source-code or deployment diagram.*

### Technology stack

| Area | Technologies |
|---|---|
| Language | Kotlin, Java |
| UI | Jetpack Compose, Material 3 |
| Android platforms | Android Mobile, Android TV |
| Media playback | AndroidX Media3 / ExoPlayer |
| Architecture | MVVM, Clean Architecture principles, multi-module organization |
| Dependency injection | Hilt |
| Asynchronous work | Kotlin Coroutines, Flow |
| Networking | Retrofit, OkHttp, Kotlinx Serialization |
| Local data | Room, DataStore |
| Image loading | Coil |
| Background and messaging | WorkManager, Firebase Cloud Messaging |
| Content loading | Paging 3 |
| Monetization integrations | Poolakey, Myket billing integration, Adivery |

## My contribution

I contributed to the Android development of RonakFilm as part of the engineering team at **Ertebat Gostaran Ronak Company**.

My work has focused on Android application development across mobile and Android TV experiences, including:

- Building and maintaining Android features with Kotlin and Jetpack Compose.
- Implementing and improving media playback experiences with Media3 / ExoPlayer.
- Working with shared modules and reusable application components.
- Integrating local persistence, networking, asynchronous data streams, and Android platform APIs.
- Supporting different application variants and distribution requirements.
- Improving usability for both touch-based mobile interfaces and remote-controlled TV interfaces.

The product is a team effort. Backend services, infrastructure, product decisions, and other parts of the platform involve additional members of the company.

## Project team

RonakFilm is developed and maintained by **Ertebat Gostaran Ronak Company**.

- **Android development:** Android engineering team
- **Backend:** [Sajjad Khalafi](https://github.com/SajjadKhalafi)
- **DevOps:** [muerfox](https://github.com/muerfox)

## Download

- [Download RonakFilm from Cafe Bazaar](https://cafebazaar.ir/app/com.ronak.ronakfilm)
- [Download RonakFilm from Myket](https://myket.ir/app/com.ronak.ronakfilm)
- [Official website](https://ronakfilm.com)

## Repository scope

This GitHub repository is intended to document the product and demonstrate the Android engineering work in a public portfolio.

It does **not** contain the production application source code, private backend implementation, credentials, signing files, internal APIs, or company infrastructure configuration. Those materials remain in the company's private development environment.

This repository is not an open-source release, and contributions or pull requests are not currently accepted.

## Ownership and license

RonakFilm is a product of **Ertebat Gostaran Ronak Company**. The project name, product identity, application materials, and company-owned intellectual property remain the property of their respective rights holders.

The contents of this repository are provided under the proprietary terms in [LICENSE](./LICENSE). Third-party libraries, SDKs, trademarks, and other materials remain subject to their own respective licenses and terms.

---

<p align="center">
  <strong>RonakFilm</strong><br/>
  <sub>Developed by Ertebat Gostaran Ronak Company · Android engineering contribution by the RonakFilm team</sub>
</p>
