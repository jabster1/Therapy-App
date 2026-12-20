
# My Therapy Hour – Mental Health Companion App

## Overview

My Therapy Hour is a cross-platform mobile application designed to improve accessibility to mental health services and support client engagement outside of therapy sessions.

Built using React Native and Expo, the application provides a centralized platform for exploring therapist profiles, accessing appointment scheduling, maintaining personal journal entries, and viewing therapeutic resources.

## Key Features

### Therapist Directory
- Browse therapist profiles and professional specialties.
- Access the practice's external appointment scheduling portal.
- Explore mental health services through a unified interface.

### Personal Journaling
- Create journal entries with custom titles and descriptions.
- Save entries locally using persistent storage.
- Retrieve and delete previous journal entries.
- Maintain entries across application sessions.

### Therapeutic Resource Library
- Challenging negative thoughts.
- Understanding core beliefs.
- Gratitude exercises.
- Gratitude journaling.
- Interactive document previews within the application.

### Cross-Platform Interface
- Designed for iOS, Android, and web.
- Custom bottom navigation component.
- Screen-based navigation using React Navigation.
- Consistent visual design tailored to a mental wellness application.

## Technology Stack

| Technology | Purpose |
|---|---|
| React Native | Cross-platform application development |
| Expo | Development and application runtime |
| JavaScript / JSX | Application logic and UI components |
| React Navigation | Screen navigation |
| AsyncStorage | Persistent local data storage |
| React Native Web | Browser compatibility |
| Node.js / npm | Dependency management |

## Application Architecture

The application follows a component-based architecture organized around three primary screens:

- **Home:** Therapist directory and appointment scheduling.
- **Journal:** Journal creation, retrieval, and deletion.
- **Resources:** Therapeutic worksheets and interactive document previews.

React Hooks manage application state, while AsyncStorage provides local data persistence.

## Getting Started

Clone the repository:

```bash
git clone https://github.com/jabster1/Therapy-App.git
cd Therapy-App
npm install
```

Launch the application:

```bash
npm start
```

Alternatively, run on a specific platform:

```bash
npm run web
npm run ios
npm run android
```

## Future Improvements

- User authentication and account management.
- Encrypted journal storage.
- Cloud synchronization across devices.
- Integrated appointment scheduling.
- Appointment reminders and push notifications.
- Therapist-client resource sharing.
- Improved accessibility and automated testing.

## Project Objective

This project explores how cross-platform software engineering can improve accessibility to mental health resources and support engagement between therapy sessions.

## Disclaimer

This application is a prototype and is not intended to replace professional mental health services or serve as a clinical records system.

