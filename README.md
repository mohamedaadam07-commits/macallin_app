# Macallin

A tutoring marketplace for Somaliland. Macallin helps students and parents find teachers, send a booking request, and chat once the teacher accepts, so finding good academic help doesn't depend on who you know.

## The problem

In Somaliland, finding a reliable tutor mostly happens through word of mouth. There is no easy way to compare teachers or book lessons in one place.

## How it works

1. A parent or student browses teachers by subject.
2. They send a booking request to a teacher.
3. The teacher accepts or declines.
4. Once a request is accepted, the two can chat directly.

## Screenshots

| Landing page | Parent and student profile | Teacher profile |
|---|---|---|
| ![Landing page](docs/screenshots/landing.png) | ![Parent and student profile](docs/screenshots/student.png) | ![Teacher profile](docs/screenshots/tutor.png) |

## Features

- Sign up as a **Teacher** or a **Parent/Student**
- Admin accounts are invite-only
- Teacher profiles with subjects such as Quran studies, mathematics, English and computer science
- Booking requests that teachers can accept or decline
- Chat that unlocks only after a booking is accepted
- Bilingual interface (Somali and English)

## Status

Macallin is under active development for a hackathon.

**Working now:** sign up by role, profiles, booking requests with accept/decline, and chat after acceptance.

**Planned:** in-app payments, and a way to verify teachers.

## Built with

- Flutter and Dart
- Supabase (authentication and database)
- VS Code

## How it was built

I used Claude as a coding assistant while building Macallin. The idea, the product decisions and the testing are mine.

## Run it locally

You need [Flutter](https://docs.flutter.dev/get-started/install) installed and your own Supabase project.

```bash
git clone https://github.com/mohamedaadam07-commits/macallin_app.git
cd macallin_app
flutter pub get
```

1. Create a free project at [supabase.com](https://supabase.com).
2. Copy your **Project URL** and **anon public key** from Project Settings > API.
3. Put them in the place where `Supabase.initialize` is called (`lib/main.dart`).
4. Run the app:

```bash
flutter run
```

Never commit your `service_role` key. Only the anon key belongs in the app.

## Author

Mohamed Aden, Hargeisa, Somaliland
[mohamedaadam07@gmail.com](mailto:mohamedaadam07@gmail.com) | [GitHub](https://github.com/mohamedaadam07-commits)
