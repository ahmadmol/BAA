# Smart Assistant for Visually Impaired Users — Graduation Project

Graduation project · Computer Engineering · Aleppo University (2025)

A Flutter app that helps visually impaired users understand what is in front of them.
The app streams camera frames to a local object-recognition server and reads the results aloud in Arabic.

> **Status:** academic prototype. It is not production-ready, and it needs a separate recognition server to work (see below).

## Why

People with visual impairments often need help identifying objects around them.
This project explores a simple, voice-first experience: point the phone, and hear what the camera sees.

## How it works

```
Flutter app (camera) ──HTTP multipart upload──▶ local recognition server
          ▲                                              │
          └────────── detected objects (JSON) ◀──────────┘
          │
   Arabic voice guidance (text-to-speech)
```

## Features in this repository

- **Camera integration** — live camera preview with front/back camera switching (`camera` package).
- **Local server communication** — frames are uploaded over HTTP to a server on the local network.
- **Object recognition integration** — the app reads the detected objects returned by the server.
- **Arabic voice guidance** — results are spoken with `flutter_tts` (`ar-SA`, slowed speech rate).
- **Accessibility** — a voice-first flow designed for users who cannot rely on the screen.

## Server component

The recognition server is **not included in this repository** and was not found in the repositories reviewed so far.
`lib/yolo_processing.py` is a small YOLOv8 (Ultralytics) detection experiment, not the server itself.

## Project structure

```
lib/
  main.dart                         → app entry, camera discovery
  ui/CameraStream.dart              → camera screen
  services/CameraServices.dart      → camera control and frame upload
  services/ProcessingService.dart   → Arabic text-to-speech
  yolo_processing.py                → YOLOv8 detection experiment
```

## Running the app

1. Run a compatible recognition server on the same network (the app expects port `5050` and an `/upload` endpoint).
2. Set the server address in `lib/services/CameraServices.dart`.
3. Run:

```bash
flutter pub get
flutter run
```

## Known limitations

- The server address is hard-coded.
- The server code is not part of this repository.
- No automated tests.

## Tech stack

Flutter · Dart · camera · http · flutter_tts · permission_handler · YOLOv8 (experiment)

## Author

**Molham Alnaeb** — [Portfolio](https://ahmadmol.github.io/molham_portfolio/) · [LinkedIn](https://linkedin.com/in/ahmad-molham-alnaeb)
