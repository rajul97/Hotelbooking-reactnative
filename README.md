# Hotel Booking App (React Native front end)

**The complete user-facing front end of a hotel booking app: onboarding, sign-up with OTP, destination search, room details, trips and profile, with bottom-tab navigation.**

![React Native](https://img.shields.io/badge/React_Native-0.73-61DAFB?style=flat-square&logo=react&logoColor=black)
![React Navigation](https://img.shields.io/badge/React_Navigation-6-6B52AE?style=flat-square)
![Paper](https://img.shields.io/badge/UI-React_Native_Paper-6200EE?style=flat-square)
![License](https://img.shields.io/badge/license-Apache_2.0-blue?style=flat-square)

---

## Screens and user flow

```
Splash ─► Welcome ─► Sign up ─► OTP verification ─► Create password
                └──► Log in ─► Forgot password
                         │
                         ▼
          ┌──────── Bottom tabs ─────────┐
     Home · Upcoming stay · Trips · Top destinations · Profile
          │
          ├── Search and map
          ├── Room details (living room views)
          └── Social wall
```

| Group | Screens |
|---|---|
| Onboarding and auth | `Splashscreen`, `Welcomescreen`, `Signup`, `Login`, `OTPVerification`, `Createpassword`, `Forgetpassword` |
| Discover | `Homepage`, `Searchpage`, `Mapscreen`, `Topdestination` |
| Stay | `Livingroom`, `Livingroom1` |
| Account | `Trippage`, `Profile`, `Socialwall` |

## Tech stack

React Native 0.73 · React Navigation 6 (native stack, bottom tabs, drawer, top tabs) · React Native Paper · react-native-calendars · Reanimated and Gesture Handler · Vector Icons · Slider · Shadow 2

## Run it locally

```bash
git clone https://github.com/rajul97/Hotelbooking-reactnative.git
cd Hotelbooking-reactnative
npm install
npx react-native start
```

The repository holds the JavaScript app (screens and navigation). To run on a device, create a React Native 0.73 project, copy `App.js`, `navigation/` and `screens/` into it, then run `npx react-native run-android` or `run-ios`.

## Project structure

```
Hotelbooking-reactnative/
├── App.js               root navigator
├── navigation/Bottom.js bottom-tab navigator
└── screens/             16 screens
```

## Next steps

- Connect to a booking API (availability, pricing, reservations)
- Real OTP delivery and token-based auth
- Form validation and accessibility labels

---

**[Rajul Gupta](https://github.com/rajul97)** · React Native developer, 2024
