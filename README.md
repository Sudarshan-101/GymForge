# 🏋️ GymForge — Multi-Tenant Gym Management SaaS

A modern **Flutter + Firebase** Gym Management System built for real gyms — featuring a **Gym Owner App**, a **Member App**, **QR-based check-ins**, **gamified fitness tracking**, **business analytics**, and **automated SaaS subscription locking**.

> **Note on Repository:** This public repository showcases the architecture, UI/UX, and open-source prototype (`v1`). The production multi-tenant SaaS version (actively piloted with local gyms) is maintained in a private repository. All screenshots below use anonymized demo/test data.

---

## 📱 App Preview

### Gym Owner App
| Home Dashboard | Members Management | Business Analytics | Leaderboard |
| :---: | :---: | :---: | :---: |
| ![Owner Home](docs/screenshots/owner_home.jpg) | ![Members](docs/screenshots/owner_members.jpg) | ![Analytics](docs/screenshots/owner_analytics.jpg) | ![Leaderboard](docs/screenshots/owner_leaderboard.jpg) |

| Check-in QR Code | SaaS Subscription Lock |
| :---: | :---: |
| ![QR Code](docs/screenshots/owner_qr.jpg) | ![Service Expired](docs/screenshots/owner_service_expired.jpg) |

### Member App
| Activity Dashboard | Workout Library | Analytics (Steps & Water) | Member Profile |
| :---: | :---: | :---: | :---: |
| ![Member Home](docs/screenshots/member_home.jpg) | ![Workout Library](docs/screenshots/member_workouts.jpg) | ![Member Analysis](docs/screenshots/member_analysis.jpg) | ![Member Profile](docs/screenshots/member_profile.jpg) |

| Attendance & Streaks | Membership Deactivated Lock |
| :---: | :---: |
| ![Attendance](docs/screenshots/member_attendance.jpg) | ![Deactivated](docs/screenshots/member_deactivated.jpg) |

---

## ✨ Key Features

### 👨‍💼 Gym Owner App
* **Multi-Gym Architecture:** Auto-generated Gym IDs (e.g., `gym_demo101`) with `gymId`-scoped Firestore data isolation.
* **Member Management:** Add/edit members, search by Name, Email, or Member ID, filter by Active / Inactive, track renewals, auto-flag **EXPIRED** memberships, and export member data to **CSV**.
* **Staff Management:** Manage Trainers, Managers, Receptionists, and Cleaners with shift assignments and active/inactive status.
* **One-QR Check-In System:** Printable entrance QR code tied to each gym for instant member check-in logging.
* **Business Analytics:** Revenue tracking (`This Month` vs `Last Month`), plan distribution, check-in trends, and retention monitoring.
* **Announcements & Achievements:** Broadcast updates to all gym members directly from the home dashboard.
* **Real-Time Leaderboard:** Top-3 animated podium ranked by **Points**, **Streak**, and **Attendance**, with customizable monthly prizes.
* **SaaS Subscription Control:** Automatic `Service Expired` lock screen that locks gym access until renewal and unlocks automatically when restored.

### 🏃 Member App
* **Today’s Activity Rings:** Live tracking for **Steps**, **Water Intake (ml)**, and **Calories**, with daily score, **Level & XP progression**, and streak tracking.
* **QR Gym Check-In:** One-tap scanner to log gym attendance and earn XP/points automatically.
* **Workout & Exercise Library:** Browse categorized exercises across **Chest, Back, Legs, Shoulders, Biceps, Triceps, Core, and Cardio**.
* **Personal Analytics:** Weekly summaries, daily step bar chart, water intake goal graph, and 7-day attendance strip.
* **Membership Status & Profile:** Live Active / Days Left indicator, fee plan, join date, and next renewal date.
* **Automatic Access Lock:** `Membership Deactivated` screen prompts members to renew fees and unlocks automatically once renewed by the owner.

---

## 🏗️ Tech Stack

* **Frontend:** Flutter, Dart (Android & Web)
* **Backend & Cloud:** Firebase Authentication, Cloud Firestore (Real-time Streams), Firestore Security Rules
* **Analytics & Fonts:** Firebase Analytics, Google Fonts (`Raleway`, `Rajdhani`)

---

## 📁 Project Structure

```text
gymforge/
├── lib/
│   ├── main.dart
│   ├── firebase_options.dart
│   ├── theme/
│   │   └── app_theme.dart
│   ├── models/
│   │   ├── member_model.dart
│   │   └── staff_model.dart
│   ├── services/
│   │   ├── auth_service.dart
│   │   └── firestore_service.dart
│   └── screens/
│       ├── auth/
│       │   ├── login_screen.dart
│       │   └── register_screen.dart
│       ├── owner/
│       │   ├── owner_shell.dart
│       │   ├── home/          # Dashboard, Analytics, Add Member, QR Code
│       │   ├── members/       # Member List, Member Detail, Renewals
│       │   ├── staff/         # Staff List, Add/Detail Staff
│       │   └── leaderboard/   # Real-time Podium & Prize Editor
│       └── member/            # Activity Rings, Workout Library, Analysis, Profile
├── android/
├── firestore.rules
├── firestore.indexes.json
└── pubspec.yaml
```

---

## 🔥 Firestore Data Model

```text
users/{uid}              → name, email, phone, role, gymId
gyms/{gymId}             → gymName, gymAddress, ownerUid, totalMembers, subscriptionEnd
members/{memberId}       → name, email, phone, planType, joinDate, paymentCycleDate,
                           isActive, totalAttendance, currentStreak, totalPoints, xp, lastVisit
staff/{staffId}          → name, email, phone, role, shift, joinDate, isActive
attendance/{dateKey}     → count
checkin_logs/{logId}     → timestamp, memberId
announcements/{annId}    → message, sentBy, timestamp
achievements/{achId}     → message, memberName, timestamp
payments/{payId}         → amount, memberId, paidAt, planType
```

---

## 🚀 Getting Started

### Prerequisites
* Flutter SDK 3.24+ / Dart SDK 3.3+
* Java 17 (Temurin JDK recommended)
* Firebase CLI & Android Studio / VS Code

### Setup & Run
```bash
# 1. Install dependencies
flutter pub get

# 2. Configure Firebase (add your own google-services.json — never commit real keys)
flutterfire configure

# 3. Deploy Firestore rules & indexes
firebase deploy --only firestore:rules
firebase deploy --only firestore:indexes

# 4. Run app
flutter run
```

> **Security Note:** Always keep a separate Firebase project for development/testing vs. live gyms, and isolate every document read/write by `gymId` in `firestore.rules`.

---

## 🛣️ Roadmap
* **v2.1:** Automated WhatsApp/Push fee renewal reminders
* **v2.2:** Custom workout & diet plans assigned by trainers
* **v3.0:** Multi-branch management & AI churn/attendance predictions

---

## 📄 License
MIT License — built with Flutter & Firebase by [Sudarshan Gaikhe](https://github.com/Sudarshan-101).
