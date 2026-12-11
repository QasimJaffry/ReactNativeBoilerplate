> **Archived.** Built in 2023 as my React Native project template. Kept for reference and no longer maintained. My current work is on [my profile](https://github.com/QasimJaffry).

# React Native Template

This project is a React Native boilerplate that can be used to kickstart a mobile application.

The boilerplate provides an optimized architecture for building solid cross-platform mobile applications through separation of concerns between the UI and business logic. It is fully documented so that each piece of code that lands in your application can be understood and used.

# Requirements

Node 14 or greater is required. Development for iOS requires a Mac and Xcode 10 or up, and will target iOS 11 and up.

You also need to install the dependencies required by React Native.
Go to the React Native environment setup, then select React Native CLI Quickstart tab.
Follow instructions for your given development OS and target OS.

# Quick start

To create a new project using the boilerplate simply run :

npx react-native init MyApp --template https://github.com/QasimJaffry/ReactNativeBoilerplate
Assuming you have all the requirements installed, you can run the project by running:

# First Step

Initialize git by using git init (Important) then npm install to install dependencies

Before starting metro, run following commands

yarn prepare-commit-msg
yarn pre-commit
yarn pre-push

yarn start or npm start to start the metro bundler, in a dedicated terminal

For Android
npm run a (Start project for Android)
npm run c (Clean project for Android)
npm run u (Uninstall project for Android)
npm run b (Create build for Android)

For iOS
Install Pods by cd ios/pod install
