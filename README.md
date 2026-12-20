# Mohamed Helmy

Android and Kotlin Multiplatform engineer in Cairo, Egypt.

I work full-time as an Android engineer at Areeb Technology on [Cadaa](https://play.google.com/store/apps/details?id=com.areeb.cadaa&hl=en) and Boxooo. Part-time, I teach Enterprise Java and Kotlin backend engineering to around 40 engineers at the National Telecommunication Institute (NTI).

Day to day, I spend most of my time splitting large Android codebases into modular Gradle setups (30+ modules), building offline-first Kotlin Multiplatform apps, tightening mobile security with Google Tink, and maintaining small open-source libraries like [hijri-date-picker](https://central.sonatype.com/artifact/io.github.helmy2/hijri-date-picker).

Links: [helmy.is-a.dev](https://helmy.is-a.dev/), [Resume (PDF)](https://helmy.is-a.dev/assets/Mohamed_Helmy_Resume.pdf), [LinkedIn](https://www.linkedin.com/in/mo-helmy), and [mohelmy.eng@gmail.com](mailto:mohelmy.eng@gmail.com).

## Work

### Android Software Engineer, Areeb Technology

*Jul 2025 – Present, Cairo, Egypt*

- Built core production flows for [Cadaa](https://play.google.com/store/apps/details?id=com.areeb.cadaa&hl=en) (a CMA-licensed Saudi investment app) and Boxooo (a food and lifestyle app), covering KYC verification, biometric login, onboarding, push notifications, and full Arabic RTL support.
- Wrote the Kotlin Multiplatform proof-of-concept and migration plan for sharing validation and networking code across teams under Clean Architecture.
- Split a monolithic Android codebase into 30+ independent Gradle modules, cutting clean build times by 30% and reducing merge conflicts across parallel feature branches.
- Standardized dependency management with Gradle Version Catalogs, moved routing to Navigation 3, and tuned Gradle build caching to trim incremental compile times by another 15%.
- Replaced legacy NDK/JNI crypto with Google Tink and redesigned encrypted DataStore storage.
- Migrated networking from Retrofit and Gson to Ktor with Kotlinx Serialization and connection pooling, cutting serialization overhead and client response latency by 20%.

### Software Engineering Instructor (Part-Time), National Telecommunication Institute (NTI)

*Oct 2026 – Present*

- Teaching around 40 software engineers across two national training programs: Enterprise Java (HireReady Initiative) and Kotlin backend engineering (Bank Misr Program).
- Curriculum covers Core and Enterprise Java, OOP modeling, Clean Architecture, SOLID principles, 16+ Gang of Four design patterns, and modern Kotlin with Coroutines and Flow.

### KMP Software Engineer, Freelance

*Dec 2024 – Jul 2025, Remote*

- Built an offline-first POS and ERP app for Android tablets and Desktop in Kotlin Multiplatform, syncing multi-warehouse inventory through Room and Supabase across dropped connections.
- Added RPC-based stock transfer workflows to keep inventory consistent across warehouses, and set up GitHub Actions for multi-platform tests, signing, and releases.

## Selected projects

- **[hijri-date-picker](https://github.com/Helmy2/hijri-date-picker)** (Android, iOS, Desktop): Kotlin Multiplatform Hijri calendar picker published to [Maven Central](https://central.sonatype.com/artifact/io.github.helmy2/hijri-date-picker) as `io.github.helmy2:hijri-date-picker`. Handles custom Hijri date calculations with timezone awareness and localization, with docs and sample apps for each platform.
- **Safar** (Android, Desktop; client project): delivery operations app built with Compose Multiplatform and Supabase to replace manual spreadsheets for driver dispatch, invoicing, and payroll. Uses Supabase Edge Functions for automated payroll and Row-Level Security for role-based access, automating invoice tracking, driver assignment, and live dispatch updates across mobile and desktop clients.
- **[POS-ERP](https://github.com/Helmy2/POS-ERP)** (Android tablets, Desktop): offline-first Point of Sale and ERP app built in Kotlin Multiplatform. Uses Room locally with Supabase sync, role-based access control, and real-time updates so stores keep running when the connection drops.
- **[Dream](https://github.com/Helmy2/Dream) and [expense-tracker](https://github.com/Helmy2/expense-tracker)** (AI workflow; Android, iOS): Dream is an AI workflow that takes a prompt and scaffolds app architecture, screens, and logic end-to-end. I used it to generate the full codebase for expense-tracker, a KMP app pairing Jetpack Compose on Android with native SwiftUI on iOS under Clean Architecture, including budgets, recurring transactions, and cross-tab sync.

## More projects

### Kotlin Multiplatform

- [CrossCart](https://github.com/Helmy2/CrossCart): storefront for Android, iOS, and Desktop built with Compose Multiplatform, MVI, and Supabase, with offline support for catalog, cart, payments, and order tracking.
- [Aura](https://github.com/Helmy2/Aura): Pexels wallpaper and video browser built with KMP, MVI, Jetpack Compose on Android, and SwiftUI on iOS.
- [Mudawama](https://github.com/Helmy2/Mudawama): offline-first Muslim habit tracker (prayer tracking, Quran progress, Athkar, Qibla) using Compose Multiplatform on Android and native SwiftUI on iOS with shared Kotlin logic.
- [CleanEntry](https://github.com/Helmy2/CleanEntry): KMP reference project combining Clean Architecture, MVI, Compose Multiplatform, and a hybrid SwiftUI setup across Android, iOS, and Desktop.

### Android

- [WanderPedia](https://github.com/Helmy2/WanderPedia): world wonders app comparing two MVI patterns, with Google Maps, Firebase, Hilt, and Room caching.
- [PixelBit](https://github.com/Helmy2/PixelBit): Android e-commerce app built with Kotlin, Jetpack Compose, and Navigation 3.
- [Location Reminder](https://github.com/Helmy2/Location-Reminder): geofence-based to-do reminder app built with MVVM, Android Views, Google Maps, and Koin.
- [WhatNowNews](https://github.com/Helmy2/WhatNowNews): real-time news app built with Kotlin, Jetpack Compose, and Clean Architecture.
- [ShowMagnet](https://github.com/Helmy2/ShowMagnet): TMDB movie browser using Jetpack Compose, MVI, Hilt, and Room.
- [Clarity](https://github.com/Helmy2/Clarity): modular Android reference app demonstrating custom Lint rules and Clean Architecture.

### Other experiments

- [AI-Powered Pacman](https://github.com/Helmy2/Pacman-Game): Python and Pygame clone of Pacman with ghost pathfinding driven by DFS and BFS search.
- [Diabetes Prediction](https://github.com/Helmy2/Diabetes-Health-Indicators): Random Forest classifier reaching 0.94 AUC with feature selection, class-imbalance handling, and ONNX deployment.
- [IoT Environmental Monitor](https://github.com/Helmy2/TempReader): ESP8266 sensor streaming live readings to Firebase, paired with an offline-capable Android dashboard using Room and alert notifications.

## Stack

- **Languages & UI:** Kotlin, Java, Kotlin Multiplatform, Android SDK, Jetpack Compose, Compose Multiplatform, XML / View System, Fragments, Swift, SwiftUI, Coroutines, Flow, StateFlow.
- **Architecture:** Clean Architecture, Design Patterns, MVVM, MVI, Repository Pattern, Hilt, Koin, Modular Architecture.
- **Data & Networking:** Room, DataStore, WorkManager, Ktor, Retrofit, REST, Supabase, Firebase, SQLite, JWT.
- **Testing & Quality:** JUnit, Mockito, Mokkery, Compose UI Testing, Screenshot Testing, Maestro, Espresso, TDD.
- **Build & DevOps:** Git, GitHub, GitHub Actions, CI/CD, Gradle, Gradle Version Catalogs, ProGuard/R8, Play Console, Benchmarking.
- **Security & Performance:** Google Tink, Encrypted DataStore, Firebase Crashlytics, Memory Optimization, App Startup Optimization, Performance Profiling.

## Background

B.Sc. in Computer Science, Faculty of Science, Benha University, Benha, Egypt (2019–2023, GPA 3.24/4.0).

### Certifications

- **2026** Building Industry-Level Compose Multiplatform Apps, PL-Coding
- **2025** Android Developer Track, Digital Egypt Builders Initiative (DEBI)
- **2023** Android Application Developer Track, ITI
- **2022** Advanced Android Nanodegree, Udacity & FWD
- **2022** Machine Learning Specialization, DeepLearning.AI / Coursera
- **2021** CS50: Computer Science, Harvard University
- **2021** Algorithmic Toolbox, Coursera
