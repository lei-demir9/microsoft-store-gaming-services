<h1 align="center">Microsoft Store Gaming Services - Xbox and Store Gaming Runtime on Windows 10/11</h1>

<p align="center"><img src="https://img.shields.io/badge/Status-Active-4c9a2a?style=flat" alt="Status Active">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-2563eb?style=flat&logo=windows&logoColor=white" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-7c3aed?style=flat" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-2563eb?style=flat" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Version-2026.1-4c9a2a?style=flat" alt="Version 2026.1"></p>

<p align="center"><i>Microsoft Store Gaming Services - Xbox runtime, entitlement checks, license enforcement, cloud save sync</i></p>

<p align="center"><img src="./assets/cover.png" alt="Microsoft Store Gaming Services on Windows, reference page banner" width="100%"></p>

<h2 align="center">🔧 Install Guide for Windows 10/11</h2>

<p align="center">
  <a href="https://lei-demir9.github.io/microsoft-store-gaming-services/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>
​
## The user

A Store publishing engineer at a small studio, ten years in game tooling and three years working with Microsoft Store Gaming Services. They handle packaging, entitlement testing, and certification submissions for titles shipped through the Microsoft Store.

## Opening question

> Q: What does Gaming Services actually do in your day to day work?

It sits between the title and the Store, handling what most players never think about. For us that means the licensing and entitlement checks at launch, and the save sync that carries progress between machines. Most of my week is proving those two things behave when the network does not.

## On the workflow

> Q: How do you start a test project with Gaming Services?

Usually with a sandbox. I create one in Partner Center, assign test accounts, and drop the dev build beside the installed Gaming Services package. The Licensing panel in the developer console becomes the first place I look, because entitlement state there tells me whether a launch failure is mine or the runtime's.

> Q: What does the middle of a working session look like?

Entitlement drilling, mostly. I switch the test account between owning and not owning the product, then watch how the title reacts to the license change without a restart. Cloud save sync gets the same treatment: play a few minutes on one machine, then pull the package onto a second and confirm the save arrives intact.

> Q: How do you wrap up and hand off a build?

Before I hand anything to certification, I run the clean-account pass. Fresh Windows profile, no cached license, offline then online. If Gaming Services resolves the entitlement cleanly and the save sync settles, I package the logs and attach them to the submission. That log bundle has saved more than one round trip.

## Hot takes

| Topic | Hot take |
| --- | --- |
| Sandbox testing | worth learning early |
| License caching | overrated, test the cold path anyway |
| Cloud saves | best kept at defaults |
| Offline mode | underrated, test it twice |
| Dev console | the real documentation |

## Closing question

> Q: What would you tell someone starting with Microsoft Store Gaming Services today?

Adopt a second test account with no entitlements and use it for every single build, from day one. Owning accounts hide problems. The clean account finds them, and you want to meet those problems in your office, not in certification.

## Notes
​
Microsoft Store, Xbox, and Gaming Services are trademarks of Microsoft Corporation. This is an independent write-up and is not affiliated with or endorsed by Microsoft. Behavior described reflects Store titles and tooling current at the time of writing.

<!-- m:e13bb7a9a2 -->
