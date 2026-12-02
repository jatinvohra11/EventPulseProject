# EventPulse 🚀

**EventPulse** is a modern Android application designed to help students discover, explore, and participate in events happening across their college campus.

Built using **Kotlin, Jetpack Compose, Firebase Authentication, and Cloud Firestore**, EventPulse provides separate experiences for students and event organizers, with a modern and student-friendly interface.

---

## 🚀 Project Progress

### Phase 0 — Project Setup

- Android project created in Android Studio.
- Project name: **EventPulse**
- Application ID: `com.eventpulse.app`
- Kotlin selected as the development language.
- Jetpack Compose and Material 3 used for UI development.
- Off-white and sky-blue theme selected.
- EventPulse branding and logo finalized.

---

## 🔐 Phase 1 — Authentication System

EventPulse includes separate authentication flows for students and organizers.

### Student Authentication

- Student registration.
- Student email and password login.
- Full name and student ID fields.
- Password and confirm password fields.
- Password visibility toggle.
- Forgot password functionality.
- Google Sign-In option.
- Form validation and error handling.
- Navigation between login and registration screens.

### Organizer Authentication

- Organizer registration.
- Organizer email and password login.
- Organization name and organizer name fields.
- Phone number and organization type fields.
- Password and confirm password fields.
- Password visibility toggle.
- Forgot password functionality.
- Google Sign-In option.
- Navigation between organizer login and registration screens.

---

## 🔥 Phase 2 — Firebase Backend Integration

Firebase is integrated as the backend foundation of EventPulse.

### Firebase Services

- Firebase project configured.
- Android application connected to Firebase.
- Firebase Authentication integrated.
- Cloud Firestore integrated.
- Google Services Gradle plugin configured.
- Firebase Android BoM configured.

### Authentication Features

- Student account creation.
- Student login verification.
- Organizer account creation.
- Organizer login verification.
- Firebase user authentication.
- Login loading states.
- Authentication error handling.
- Forgot password flow.
- Firebase Console user management.

### Firestore Database

The application uses Cloud Firestore to store and manage application data.

Current collections include:

| Collection | Purpose |
|---|---|
| `users` | User information |
| `events` | Event details |
| `registrations` | Student event registrations |
| `savedEvents` | Saved events |
| `clubs` | Club information |
| `clubMembers` | Club membership data |
| `notifications` | Notification data |

---

## 🏠 Phase 3 — Student Home & Dashboard

The Student Home screen provides a personalized dashboard after authentication.

### Student Dashboard Features

- Personalized greeting using the logged-in student's name.
- Modern EventPulse dashboard.
- Off-white and sky-blue visual theme.
- Animated background elements.
- Animated search interaction.
- Featured events section.
- Live and upcoming events sections.
- Event cards with dates and locations.
- Event categories and filtering.
- Clubs and communities sections.
- Hobbies section.
- Event memories section.
- Bottom navigation.
- Floating EventPulse AI Assistant button.

### Student Navigation

- Home
- Explore
- My Events
- Clubs
- Profile

### Event Discovery & Registration

- Published events are retrieved from Firestore.
- Event information is displayed in the student interface.
- Students can register for events.
- Registration information is stored in Firestore.
- Students can view their registered events.
- Saved event functionality is connected to the Firestore data structure.

---

## 🔎 Search Experience

The Student Home screen includes an animated search interaction.

### Current Search UI

- Compact search icon.
- Animated search bar.
- Search input for events, clubs, and communities.
- Search and filtering interface.

The event discovery experience is connected with the application's event data.

---

## 🧑‍💼 Phase 4 — Organizer Dashboard & Event Management

A dedicated organizer dashboard has been implemented to manage campus events.

### Organizer Dashboard

- Organizer dashboard.
- Total events count.
- Published events count.
- Draft events count.
- Navigation to event management.
- Navigation to registrations.
- Organizer analytics section.
- Organizer profile.
- Logout functionality.

### Event Management

Organizers can manage their own events through Firestore.

Implemented features:

- Create new events.
- Add event title and description.
- Select event category.
- Add event date and time.
- Add event venue.
- Set total available seats.
- Set registration deadline.
- Add organizer details.
- Publish events.
- Save events as drafts.
- Edit existing events.
- Delete events with confirmation.
- Publish and unpublish events.
- Search and filter organizer events.

### Event Status

Events support two main statuses:

- `published`
- `draft`

Published events are available for students to discover.

### Organizer Registration Management

Organizers can view and manage registrations for their events.

Implemented features:

- View event-wise registrations.
- View registered student names.
- View student email addresses.
- View registration dates.
- Registration count.
- Seat availability information.
- Search registered students.
- Filter registrations.
- Update registration status.
- Export registration data as CSV.

### Organizer Analytics

- Event-wise registration counts.
- Basic event registration analytics.

### Organizer Profile

- Organizer information.
- Registered email address.
- Organizer account details.
- Logout functionality.

---

## 🤖 Phase 5 — EventPulse AI Assistant

EventPulse includes a rule-based AI Assistant designed to help students interact with event information stored in the application's Firebase database.

**Implementation approach:** The assistant uses predefined intent detection and application data. It does not depend on Gemini or an external AI API.

### Current Features

- AI Assistant interface.
- Animated chatbot launcher.
- Custom EventPulse robot mascot.
- Personalized greeting.
- Chat input interface.
- Suggested query options.
- Rule-based query handling.
- My Registrations query.
- Retrieval of registered event information from Firebase.

### Planned Improvements

- More natural-language query support.
- Better event recommendations.
- More personalized event discovery.
- Additional Firebase-based assistant commands.
- Registration actions with explicit user confirmation.

---

## 🎨 Design System

EventPulse follows a consistent visual design across the application.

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

The same design language is maintained across student and organizer screens.

---

## 🛠️ Technology Stack

| Technology | Purpose |
|---|---|
| Kotlin | Android application development |
| Android Studio | Development environment |
| Jetpack Compose | UI development |
| Material 3 | UI components and design |
| Firebase Authentication | User authentication |
| Cloud Firestore | Cloud database |
| Gradle | Build system |
| Android SDK | Android platform development |

---

## 📱 Current Application Modules

```text
                    EventPulse
                        |
             +----------+----------+
             |                     |
       Student Module        Organizer Module
             |                     |
       Student Login          Organizer Login
             |                     |
       Student Home          Organizer Dashboard
             |                     |
       Explore Events         Create Events
             |                     |
       Event Registration     Manage Events
             |                     |
       My Registrations       View Registrations
             |                     |
       Saved Events           Event Analytics
             |                     |
       AI Assistant           Organizer Profile
             |                     |
             +----------+----------+
                        |
                   Firebase
                        |
             +----------+----------+
             |                     |
       Firebase Auth          Cloud Firestore
```

---

## 📂 Project Structure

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

*Note: This is a simplified overview of the main project components.*

---

## 📌 Current Project Status

| Phase / Module | Status |
|---|---|
| Phase 0 — Project Setup | ✅ Completed |
| Phase 1 — Authentication System | ✅ Completed |
| Phase 2 — Firebase Integration | ✅ Completed |
| Phase 3 — Student Home & Dashboard | ✅ Implemented |
| Phase 4 — Organizer Dashboard | ✅ Implemented |
| Event Creation & Management | ✅ Implemented |
| Student Event Registration | ✅ Implemented |
| Organizer Registration Management | ✅ Implemented |
| Organizer Analytics & Profile | ✅ Implemented |
| EventPulse AI Assistant | 🚧 In Progress |
| Advanced AI Features | ⏳ Planned |
| QR-Based Event Entry Verification | ⏳ Planned |

---

## 🔮 Future Enhancements

The following features are planned for upcoming development phases:

### Student Experience

- Advanced event search and filtering.
- Improved personalized recommendations.
- Enhanced saved events experience.
- Notification system.

### Event Management

- Event poster uploads.
- Advanced event analytics.
- Improved registration management.
- QR-based event entry verification.

### Additional Android Features

- Bottom sheets and dialogs.
- MVVM architecture.
- Repository pattern.
- Kotlin Coroutines and Flow.
- Room Database and offline support.
- Location services and Google Maps integration.
- Unit testing and UI testing.

### AI Assistant

- Advanced natural-language interaction.
- Improved event recommendations.
- Additional assistant commands.
- Voice interaction.
- Text-to-speech responses.

---

## 🎯 Project Goal

EventPulse aims to provide a centralized campus platform where students and organizers can manage the complete campus event experience.

Students will be able to:

- Discover campus events.
- Explore clubs and communities.
- Search for activities.
- Register for events.
- Manage registered events.
- Save interesting events.
- Get personalized assistance.

Organizers will be able to:

- Create and publish events.
- Manage existing events.
- View student registrations.
- Monitor event registration statistics.
- Manage their organizer profiles.

The long-term goal is to make EventPulse a complete **campus event discovery and management platform**.

---

## 👨‍💻 Development

EventPulse is being developed as an Android application using Kotlin, Jetpack Compose, and Firebase.

**Project Name:** EventPulse  
**Platform:** Android  
**Language:** Kotlin  
**UI Framework:** Jetpack Compose  
**Backend:** Firebase  
**Database:** Cloud Firestore

---

⭐ If you find this project interesting, feel free to explore the repository and follow its development journey.
