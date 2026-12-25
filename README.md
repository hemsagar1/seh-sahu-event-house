# Sahu Event House

**Work in progress · Flutter & Dart · Open for collaboration**

When event details are spread across calls and messages, a date change can get missed. The goal is to help clients request an event booking and give the Sahu Event House team a way to review dates, coordinate site visits and track each request.

[Live demo](https://sahu-event-house.web.app/) · [Download source ZIP](https://github.com/hemsagar1/seh-sahu-event-house/archive/refs/heads/main.zip) · [Propose an idea](https://github.com/hemsagar1/seh-sahu-event-house/issues) · [Contribution guide](CONTRIBUTING.md) · [Roadmap](#proposed-roadmap)

## Demo

**[View Sahu Event House in your browser →](https://sahu-event-house.web.app/)**

Explore the hosted site’s **Services** and **Process** sections or select **Explore Packages**. The site showcases event services including weddings, photography and decoration. This separate web experience goes beyond the starter code currently in this repository.

### Use the web app on your phone

Open the [hosted site](https://sahu-event-house.web.app/) in your mobile browser. If the menu offers **Install app** or **Add to Home Screen**, select it and follow the prompts. The web app may appear as **seh**. This opens the hosted experience. A matching Android APK is not available in GitHub Releases yet.

## How the proposed app would work

- **Client** — Choose services, enter a date and venue, then follow the request from submission to confirmation.
- **Event team** — Check availability, flag overlapping dates, arrange a site visit and share a booking decision.

## What runs in this repository today

The local app launches the Flutter counter demo. Tap **+** to increase the count. The [widget test](test/widget_test.dart) checks that the count moves from 0 to 1.

Booking and admin screens are still planned. Firebase Core, Authentication and Cloud Firestore are listed in [pubspec.yaml](pubspec.yaml), but the counter demo does not connect to a live backend. Use fictional data for development.

## Download or update the source

[Download the latest main branch as a ZIP](https://github.com/hemsagar1/seh-sahu-event-house/archive/refs/heads/main.zip) and extract it for a snapshot of the Flutter starter project. The archive excludes Git history and the separate hosted site's implementation. To receive updates with Git, use a clone instead.

**First checkout**

```sh
git clone https://github.com/hemsagar1/seh-sahu-event-house.git
cd seh-sahu-event-house
```

**Update an existing clone** from its project folder. Save any local work first.

```sh
git switch main
git pull --ff-only origin main
flutter pub get
```

## Run locally

From the extracted or cloned project folder, run the commands below after installing [Flutter](https://docs.flutter.dev/get-started/install) with Dart `^3.10.8`, Git and a compatible emulator, device or browser.

```sh
flutter doctor
flutter pub get
flutter devices
flutter run
```

If several targets appear, select one with `flutter run -d <device-id>`. Run `flutter analyze` and `flutter test` from the project root to check your changes.

## Project structure

| Path | Purpose |
| --- | --- |
| [lib/main.dart](lib/main.dart) | App entry point and counter demo |
| `lib/core/`, `lib/features/` | Placeholders for shared code and feature screens |
| `lib/models/`, `lib/repositories/`, `lib/routes/` | Planned data models, storage and navigation |
| `test/` | Widget tests |
| `android/`, `ios/`, `web/`, `linux/`, `macos/`, `windows/` | Flutter platform scaffolding |

Some folders also exist at the repository root. Start with `lib/main.dart` to follow the running app.

## Proposed roadmap

1. **Booking request** — Prototype an event date, guest count and venue form with local sample data.
2. **Team review** — Show pending requests, record site visits and surface scheduling conflicts.
3. **Access and storage** — Define client and staff permissions and test them before connecting authentication and storage.
4. **Validation** — Cover invalid dates, duplicate requests and empty states with automated tests.

## Open for collaboration

A useful first contribution is a sketch of the booking form or a set of test cases for conflicting dates. Share your idea in [Issues](https://github.com/hemsagar1/seh-sahu-event-house/issues) or follow the [pull request guide](CONTRIBUTING.md).

No license has been selected. Please contact the maintainer before redistributing the project.
