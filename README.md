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
- Teacher profiles with subjects such as Quran studies, mathematics, English and computer science
- Teacher availability and booking requests
- Bilingual interface (Somali and English)

## Status

Macallin is under active development for a hackathon.

**Working now:** sign up by role, profiles, teacher search, and booking requests.

**Planned:** in-app payments and a way to verify teachers.

## Built with

- Flutter and Dart
- Supabase (authentication, PostgreSQL database)
- VS Code

## How it was built

I used Claude as a coding assistant while building Macallin. The idea, the product decisions and the testing are mine.

## Run it locally

You need [Flutter](https://docs.flutter.dev/get-started/install) installed.

```bash
git clone https://github.com/mohamedaadam07-commits/macallin_app.git
cd macallin_app
flutter pub get
flutter run
```

The app connects to a Supabase project through the public publishable key in `lib/main.dart`. To use your own project, replace the `url` and `publishableKey` values there with yours (Supabase dashboard > Project Settings > API Keys).

## Security

- Row Level Security (RLS) is enabled on the database tables, with policies for each table.
- Only the public publishable key is used in the app. No secret keys are stored in this repository.
- Users cannot change their own role, and only a teacher can update the status of a booking assigned to them.
- GitHub secret scanning, push protection and Dependabot alerts are enabled.

## Author

Mohamed Aden, Hargeisa, Somaliland
[mohamedaadam07@gmail.com](mailto:mohamedaadam07@gmail.com) | [GitHub](https://github.com/mohamedaadam07-commits)
