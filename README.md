# 🚀 EventPulse

**EventPulse** is a modern Android application designed to help students discover, explore, and participate in events happening across their college campus.

Built using **Kotlin, Jetpack Compose, Firebase Authentication, and Cloud Firestore**, EventPulse provides separate experiences for students and event organizers through a modern, attractive, and student-friendly interface.

---

## 📌 Project Overview

EventPulse aims to create a centralized platform for campus event discovery and management.

Students can explore events, register for activities, manage their registrations, and interact with the integrated EventPulse AI Assistant.

Organizers can create and publish events, manage registrations, view event statistics, and manage their profiles.

---

# 🚀 Project Development Progress

## Phase 0 — Project Setup

- Project created in Android Studio.
- Project name: **EventPulse**
- Application ID: `com.eventpulse.app`
- Kotlin selected as the development language.
- Jetpack Compose used for UI development.
- Material 3 integrated.
- Off-white and sky-blue theme selected.
- EventPulse branding and logo finalized.
- Initial project structure configured.

---

## 🔐 Phase 1 — Authentication System

EventPulse provides separate authentication experiences for students and organizers.

### Student Authentication

- Student email and password login.
- Student registration.
- Full name field.
- Student email field.
- Student ID field.
- Password and confirm password fields.
- Password visibility toggle.
- Forgot password functionality.
- Google login/signup option.
- Form validation.
- Authentication loading states.
- Login and registration navigation.

### Organizer Authentication

- Organizer email and password login.
- Organizer registration.
- Organization name.
- Organizer name.
- Organizer email.
- Phone number.
- Organization type.
- Password and confirm password fields.
- Password visibility toggle.
- Forgot password functionality.
- Google login/signup option.
- Form validation.
- Login and registration navigation.

---

## 🔥 Phase 2 — Firebase Backend Integration

Firebase is integrated into EventPulse to provide authentication and cloud database functionality.

### Firebase Setup

- Firebase project created.
- Android application connected to Firebase.
- Application ID configured.
- `google-services.json` added.
- Google Services Gradle plugin configured.
- Firebase Android BoM integrated.
- Firebase Authentication integrated.
- Cloud Firestore integrated.

### Authentication Features

- Student account creation.
- Student email/password login.
- Organizer account creation.
- Organizer email/password login.
- Firebase authentication verification.
- Login loading states.
- Authentication error handling.
- Forgot password functionality.
- Firebase Console user management.

### Firestore Database

Cloud Firestore is used to store and manage application data.

| Collection | Purpose |
|---|---|
| `users` | User information |
| `events` | Event details |
| `registrations` | Student event registrations |
| `savedEvents` | Saved event information |
| `clubs` | Club information |
| `clubMembers` | Club membership information |
| `notifications` | Notification data |

### Backend Architecture

```text
             EventPulse Android App
                       |
             +---------+---------+
             |                   |
      Firebase Auth        Cloud Firestore
             |                   |
       User Accounts       Application Data
             |                   |
             +---------+---------+
                       |
                Firebase Backend
```

---

## 🏠 Phase 3 — Student Home & Dashboard

A personalized Student Home screen is implemented after authentication.

### Student Dashboard Features

- Personalized greeting using the logged-in student's name.
- Modern EventPulse dashboard.
- Off-white and sky-blue visual theme.
- Animated background decorative elements.
- Animated search interaction.
- Featured events section.
- Live events section.
- Upcoming events section.
- Event cards.
- Event dates and locations.
- Event categories.
- Category filtering interface.
- Clubs section.
- Communities section.
- Hobbies section.
- Event memories section.
- Bottom navigation.
- Floating AI Assistant launcher.

### Student Navigation

- Home
- Explore
- My Events
- Clubs
- Profile

### Event Discovery

- Published events retrieved from Firestore.
- Event information displayed in the student interface.
- Event categories and filtering.
- Event-related search experience.

### Student Event Registration

- Students can register for published events.
- Registration information is stored in Firestore.
- Student registration details are saved.
- Students can view their registered events.
- Registration information is retrieved from Firebase.

### Saved Events

- Saved event data structure configured in Firestore.
- Student-specific saved event information.

---

## 🔎 Search Experience

The Student Home screen includes an animated search interaction.

### Features

- Compact search icon.
- Animated search bar.
- Search input for events, clubs, and communities.
- Search and filtering interface.

The search experience is designed to make campus event discovery easier and more convenient.

---

# 🧑‍💼 Phase 4 — Organizer Dashboard & Event Management

A dedicated organizer dashboard is implemented to help organizers manage their campus events.

## Organizer Dashboard

Implemented features:

- Organizer dashboard.
- Total events count.
- Published events count.
- Draft events count.
- Manage Events navigation.
- View Registrations navigation.
- Event Analytics navigation.
- Organizer Profile navigation.
- Logout functionality.

## Event Management

Organizers can manage their own events using Firestore.

### Implemented Features

- Create new events.
- Add event title and description.
- Select event category.
- Set event date.
- Set event time.
- Add event venue.
- Set total available seats.
- Set registration deadline.
- Add organizer information.
- Publish events.
- Save events as drafts.
- Edit existing events.
- Delete events with confirmation.
- Publish and unpublish events.
- Search organizer events.
- Filter organizer events.

### Event Status

Events support the following statuses:

- `published`
- `draft`

Published events are available for students to discover.

## Organizer Registration Management

Organizers can view and manage student registrations for their events.

### Implemented Features

- Event-wise registration lists.
- Registered student names.
- Student email addresses.
- Registration dates.
- Total registration count.
- Seat availability information.
- Search registered students.
- Filter registrations.
- Update registration status.
- Export registration information as CSV.

## Organizer Analytics

- Total events information.
- Published and draft event statistics.
- Event-wise registration counts.
- Basic registration analytics.

## Organizer Profile

- Organizer information.
- Registered email address.
- Organizer account details.
- Logout functionality.

---

# 🤖 Phase 5 — EventPulse AI Assistant

EventPulse includes an integrated **rule-based AI Assistant** designed to help students interact with campus event information and their registration data.

The assistant uses predefined intent detection and Firebase Firestore data to process supported queries.

**No Gemini API or external AI API is used.**

## Implemented Features

- Custom EventPulse AI robot mascot.
- Animated floating chatbot launcher.
- Full-screen AI Assistant interface.
- Personalized greeting.
- Chat input interface.
- Suggested query chips.
- Rule-based intent detection.
- Firebase-connected student registration queries.
- Retrieval of registered event information.
- Event-related query handling.
- Personalized responses using application data.

## Current Working Capabilities

### 1. My Registrations

Students can ask the assistant about their registrations.

The assistant retrieves registration information from Firebase and displays registered event details.

### 2. Find Events for Me

Students can use the assistant to discover relevant campus events through supported event discovery queries.

### 3. Event Information

The assistant can process supported event-related queries using available application data.

## AI Assistant Architecture

```text
              Student Query
                    |
                    v
          EventPulse AI Assistant
                    |
                    v
             Intent Detection
                    |
                    v
           Firebase Firestore
                    |
                    v
           Response Generation
                    |
                    v
          Display Response in Chat
```

## Future AI Improvements

- More advanced natural-language understanding.
- Improved personalized recommendations.
- Additional Firebase-connected commands.
- Voice interaction.
- Speech recognition.
- Text-to-speech responses.

---

# 🎨 Design System

EventPulse follows a consistent and modern visual design across the application.

### Theme & Styling

- Off-white background.
- Sky-blue primary color.
- Dark navy text.
- Rounded cards and buttons.
- Soft shadows.
- Modern layouts.
- Smooth animations.
- Student-focused interface.
- Consistent EventPulse branding.
- Custom AI Assistant mascot.

The same design language is maintained across Student, Organizer, Event, and AI Assistant screens.

---

# 🛠️ Technology Stack

| Technology | Purpose |
|---|---|
| Kotlin | Android application development |
| Android Studio | Development environment |
| Jetpack Compose | UI development |
| Material 3 | Modern UI components |
| Firebase Authentication | User authentication |
| Cloud Firestore | Cloud database |
| Gradle | Build system |
| Android SDK | Android application platform |

---

# 📱 Application Architecture

```text
                       EventPulse
                           |
             +-------------+-------------+
             |                           |
       Student Module              Organizer Module
             |                           |
       Student Login               Organizer Login
             |                           |
       Student Home                Organizer Dashboard
             |                           |
       Explore Events              Create Events
             |                           |
       Event Details               Manage Events
             |                           |
       Event Registration          View Registrations
             |                           |
       My Registrations            Event Analytics
             |                           |
       Saved Events                Organizer Profile
             |
       AI Assistant
             |
             +-------------+-------------+
                           |
                        Firebase
                           |
                +----------+----------+
                |                     |
          Firebase Auth          Firestore
```

---

# 📂 Project Structure

The project is organized into the main activity, UI screens, and theme components.

```text
com.eventpulse.app
│
├── MainActivity.kt
│
└── ui
    ├── screens
    │   ├── login
    │   │   ├── StudentLoginScreen.kt
    │   │   ├── StudentRegistrationScreen.kt
    │   │   ├── OrganizerLoginScreen.kt
    │   │   └── OrganizerRegistrationScreen.kt
    │   │
    │   ├── home
    │   │   └── StudentHomeScreen.kt
    │   │
    │   └── organizer
    │       ├── OrganizerDashboardScreen.kt
    │       ├── OrganizerEventsPage.kt
    │       ├── OrganizerAnalyticsPage.kt
    │       └── OrganizerProfilePage.kt
    │
    └── theme
        ├── Color.kt
        ├── Theme.kt
        └── Type.kt
```

*Note: This is a simplified overview of the main project components. Additional implementation files may exist in the repository.*

---

# 📌 Current Project Status

| Module | Status |
|---|---|
| Phase 0 — Project Setup | ✅ Completed |
| Phase 1 — Authentication System | ✅ Completed |
| Phase 2 — Firebase Integration | ✅ Completed |
| Phase 3 — Student Dashboard | ✅ Implemented |
| Student Event Registration | ✅ Implemented |
| Saved Events Data Structure | ✅ Implemented |
| Phase 4 — Organizer Dashboard | ✅ Implemented |
| Event Creation & Management | ✅ Implemented |
| Organizer Registration Management | ✅ Implemented |
| Organizer Analytics | ✅ Implemented |
| Organizer Profile | ✅ Implemented |
| Phase 5 — EventPulse AI Assistant | ✅ Implemented |
| Advanced AI Improvements | ⏳ Planned |

---

# 🔮 Future Enhancements

The following features are planned for upcoming development phases.

### Android Architecture & Performance

- MVVM architecture.
- Repository pattern.
- Kotlin Coroutines and Flow.
- Improved state management.
- UI performance optimization.

### Local Database & Offline Support

- Room Database integration.
- Offline-first functionality.
- Local data synchronization.

### Location & Maps

- Runtime location permissions.
- Current location functionality.
- Google Maps integration.
- Location-based event discovery.

### Additional Features

- Enhanced notification system.
- Event poster uploads.
- Advanced event analytics.
- Improved event recommendations.
- Advanced AI Assistant capabilities.
- Voice interaction.

---

# 🎯 Project Goal

EventPulse aims to provide a centralized campus platform where students and organizers can manage the complete campus event experience.

### Students Can

- Discover campus events.
- Explore clubs and communities.
- Search for campus activities.
- Register for events.
- View registered events.
- Save interesting events.
- Interact with the EventPulse AI Assistant.

### Organizers Can

- Create and publish events.
- Manage existing events.
- View student registrations.
- Update registration statuses.
- Export registration data.
- Monitor event registration statistics.
- Manage organizer profiles.

The long-term goal is to make EventPulse a complete **Campus Event Discovery and Management Platform**.

---

# 👨‍💻 Development Information

| Detail | Information |
|---|---|
| Project Name | EventPulse |
| Platform | Android |
| Language | Kotlin |
| UI Framework | Jetpack Compose |
| Design System | Material 3 |
| Backend | Firebase |
| Database | Cloud Firestore |
| Authentication | Firebase Authentication |
| Application ID | `com.eventpulse.app` |

---

⭐ **EventPulse — Discover. Explore. Participate.**

A smarter way to experience campus life.
