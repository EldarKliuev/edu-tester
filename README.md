# EduTester

Android app for running classroom quizzes without internet access or student accounts. The teacher's phone hosts the quiz; students scan a QR code and answer in their browser.

<p>
  <img src="docs/images/editor.png" alt="Quiz editor with questions and answer options" height="420">
  <img src="docs/images/session.png" alt="Active session showing a QR code and local address" height="420">
  <img src="docs/images/student.png" alt="Student page asking for first and last name" height="420">
  <img src="docs/images/results.png" alt="Results list with a score for each student" height="420">
</p>

## How it works

1. The teacher creates a single-choice quiz in the app.
2. Starting a session launches an HTTP server on the phone (port 8080) and shows a QR code with its local address.
3. Students on the same Wi-Fi open the link, enter their name and submit answers. Nothing to install.
4. The phone scores each attempt and shows the results. Past sessions stay in the history.

Correct answers are never sent to the students' browsers, and a second submission under the same name returns the first result.

The interface is in Russian.

## Stack

Kotlin, Jetpack Compose, Room, Coroutines and Flow, NanoHTTPD, ZXing. The student page is plain HTML, CSS and JavaScript served from the app's assets.

## Build

Requires the Android SDK (API 36) and a device or emulator with Android 8.0 or newer.

```bash
./gradlew installDebug
```

## Project structure

```
app/src/main/
├── assets/web/        # Student-facing page
└── java/.../edu_tester/
    ├── data/          # Room, HTTP server, QR codes, LAN address lookup
    ├── domain/        # Models, repository interfaces, use cases
    ├── presentation/  # Compose screens and view models
    └── di/            # Manual dependency container
```

## Limitations

- The phone and the students must be on the same network, and that network must allow devices to reach each other. Guest Wi-Fi often blocks this.
- Traffic is plain HTTP and students identify themselves by name only, so use it for classroom checks, not for exams that need proof of identity.
