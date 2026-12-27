# HelloWorld

ReScript React Native app bootstrapped from
[`@rescript-react-native/template`](https://github.com/rescript-react-native/template).

## Getting Started

> **Note**: Make sure you have completed the
> [Set Up Your Environment](https://reactnative.dev/docs/set-up-your-environment)
> guide before proceeding.

### Step 1: Start Metro and the ReScript watcher

```sh
# Terminal 1 — compile ReScript on change
npm run res:watch

# Terminal 2 — Metro
npm start
```

### Step 2: Build and run your app

With Metro running, open a new terminal:

```sh
# Android
npm run android

# iOS (macOS)
npm run ios
```

iOS dependencies are managed with Swift Package Manager: you don't need to run
`pod install`. When you add or remove a native library, the next iOS build picks up
the change. To refresh the setup by hand:

```sh
npx react-native spm update
```

If `init` printed a warning that the Swift Package Manager setup failed, run:

```sh
npx react-native spm add --deintegrate
```

To use CocoaPods instead, create the app with `--skip-spm`, or switch an existing one:

```sh
npx react-native spm deinit
bundle install
cd ios && bundle exec pod install
```

Edit `src/App.res` to change the UI. Docs:
[ReScript React Native](https://rescript-react-native.github.io/).

## Learn more

- [React Native docs](https://reactnative.dev)
- [ReScript docs](https://rescript-lang.org)
- [ReScript React Native](https://rescript-react-native.github.io/)
