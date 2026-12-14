# MyDoctor

![React Native](https://img.shields.io/badge/React_Native-0.70-61DAFB?logo=react&logoColor=black)
![Firebase](https://img.shields.io/badge/Firebase-Auth_·_Realtime_DB-FFCA28?logo=firebase&logoColor=black)
![Redux](https://img.shields.io/badge/Redux-764ABC?logo=redux&logoColor=white)

A doctor-consultation mobile app for Android and iOS, built with **React Native** and **Firebase**. Patients can sign up, browse doctors by category, view doctor profiles, and **chat with a doctor in real time**.

> I built this during a React Native training program (Oct–Nov 2022) to practise component architecture, navigation, state management and Firebase integration end to end.

## Features

- **Authentication**: email/password sign-up and login with Firebase Auth, with the session persisted locally
- **Profile**: upload a profile photo from the gallery, and edit name, job and password
- **Doctors**: browse doctor categories, see top-rated doctors (ordered by rating), and open doctor profiles
- **Real-time chat**: one-to-one patient ↔ doctor chat on Firebase Realtime Database `on('value')` listeners. The message list groups messages by date, and the inbox shows the latest message for each conversation
- **News** loaded from the database, plus a hospitals screen
- Loading overlay and flash-message error handling shared across the app via Redux

## Tech stack

| Concern     | Library                                        |
| ----------- | ---------------------------------------------- |
| UI          | React Native 0.70, `react-native-svg`          |
| Navigation  | React Navigation 6 (native stack + bottom tabs) |
| State       | Redux (global loading state)                   |
| Backend     | Firebase Auth, Firebase Realtime Database      |
| Media       | `react-native-image-picker`                    |
| Storage     | `@react-native-async-storage/async-storage`    |

## Project structure

The UI follows **atomic design**:

```
src/
├── components/
│   ├── atoms/        Button, Input, Gap, Link, …
│   └── molecules/    Header, ChatItem, DoctorCategory, RatedDoctor, BottomNavigator, Loading, …
├── pages/            one folder per screen (Splash, Login, Register, Doctor, Chatting, Messages, …)
├── router/           navigation stacks and tabs
├── config/Fire/      Firebase initialisation
└── utils/            colors, fonts, date helpers, form hook, local storage, flash messages
```

## Data model (Realtime Database)

```
users/{uid}                                   patient profile (name, profession, email, photo)
doctors/{uid}                                 doctor profile, category, rating
category_doctor/                              doctor categories shown on the home screen
news/                                         health news items
chatting/{patientUid_doctorUid}/allChat/{date}/   messages, grouped by day
messages/{uid}/{chatId}                       last message per conversation (inbox) for both sides
```

## Getting started

Requires the [React Native development environment](https://reactnative.dev/docs/environment-setup) (Node 16+, Android Studio and/or Xcode).

```bash
yarn install
cd ios && pod install && cd ..   # iOS only
yarn android                     # or: yarn ios
```

The app connects to the Firebase project configured in `src/config/Fire/index.js`. To use your own, create a Firebase project with **Email/Password Auth** and **Realtime Database** enabled, and replace that config.

## What I'd improve today

- Move to the modular Firebase v9+ SDK and TypeScript
- Lock down Realtime Database security rules per user and conversation
- Paginate chat history instead of loading the whole conversation
- Add push notifications for new messages (FCM)
