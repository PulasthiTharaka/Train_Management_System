# Train Management System

![Android](https://img.shields.io/badge/Android-3DDC84?style=flat&logo=android&logoColor=white)
![Java](https://img.shields.io/badge/Java-ED8B00?style=flat&logo=openjdk&logoColor=white)
![Retrofit](https://img.shields.io/badge/Retrofit-2.6-48B983?style=flat)
![SQLite](https://img.shields.io/badge/SQLite-003B57?style=flat&logo=sqlite&logoColor=white)
![Built in 2023](https://img.shields.io/badge/built%20in-2023-lightgrey?style=flat)

An Android app for booking train tickets. Travellers register with their NIC, sign in, reserve seats on a train and manage their bookings. Data comes from a REST API, and the signed-in user is kept on the phone in SQLite.

> Team project, built in October 2023. This repository holds the Android client only; the backend API is not included.

## Features

- Register and sign in with an NIC and password
- Dashboard listing your own bookings
- Book up to four tickets, choosing a train from the API and a reservation date
- View a booking, and change it until five days before the reservation date
- Edit your profile or deactivate your account

## Tech stack

| Area | Technology |
|---|---|
| Language | Java |
| Networking | Retrofit 2, OkHttp, Gson |
| Local storage | SQLite |
| UI | Material Components, Lottie, SweetAlert dialogs |
| Android | min SDK 21, target SDK 33 |
| Build | Gradle 7.5, Android Gradle Plugin 7.4.2 |

## Getting started

1. Clone the repository and open it in Android Studio with **JDK 11** as the Gradle JDK.
2. Set your API address in `getBaseURL()` in [`Methods.java`](app/src/main/java/com/example/train_management_system/Methods.java). It currently points to a local network address.
3. Sync Gradle and run the `app` configuration.

The app expects these endpoints under the base URL:

| Method | Endpoint | Purpose |
|---|---|---|
| POST | `User/register`, `User/login` | Create an account, sign in |
| PUT | `User/update` | Edit or deactivate an account |
| GET | `Train` | List trains |
| GET | `Booking` | List bookings |
| POST | `Booking/addBooking` | Add a booking |
| PUT | `Booking/update` | Change a booking |

## Known limitations

- Some screens show a success message even when the request fails.
- All bookings are downloaded and then filtered on the phone.
- Traffic uses plain HTTP, and user details, including the password, are stored unencrypted on the device.

## Contributors

- Pulasthi Gunasekara ([@PulasthiTharaka](https://github.com/PulasthiTharaka))
- Hirosh Koshila ([@HiroshKoshila](https://github.com/HiroshKoshila))
- Ishan
