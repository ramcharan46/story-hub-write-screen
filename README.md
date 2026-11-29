# Story Hub — Write Screen — PRO-C71

An Expo story entry prototype with title, author and story fields, plus a placeholder reading screen.

## Local setup

Use a Node.js and Expo toolchain compatible with the checked-in Expo SDK **40**. A current Expo Go client may require the project to be upgraded before it can load.

The app imports screen filenames using different capitalization from the checked-in files, references missing tab icons and imports a missing root `config.js`. Restore those imports and supply a Firestore configuration before starting.

Run from the repository root.

```sh
yarn install
yarn start
```

## Source guide

- [App.js](App.js) is the app entry point.
- [package.json](package.json) lists the Expo, React Native and related dependencies.
- Screens and navigation: [screens/ReadStoryScreen.js](screens/ReadStoryScreen.js), [screens/WriteStoryScreen.js](screens/WriteStoryScreen.js).
