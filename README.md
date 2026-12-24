# SQLite CRUD with Ionic

An Ionic mobile app for managing a list of names stored locally on the device with SQLite.

## Features

- Add, view, edit, and delete names
- Rejection of names that already exist
- Edit and delete actions through a swipe gesture on the list

## Tech Stack

- Ionic 5
- Angular 10
- Cordova Android 9
- SQLite through `@ionic-native/sqlite`

## Getting Started

Prerequisites: a Node.js version compatible with Angular 10, the Ionic CLI, Cordova, and the Android SDK.

```bash
git clone https://github.com/rifkihariyanto25/ionic-sqlite-crud.git
cd ionic-sqlite-crud
npm install
ionic cordova run android
```

## Notes

- The SQLite plugin requires a device or emulator, so database features do not work with `ionic serve` in a browser.
