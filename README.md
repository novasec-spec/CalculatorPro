# Calculator Pro

A calculator and finance app for Android and iOS, built with **React Native** and **Expo**. It combines a clean everyday calculator with live currency exchange and crypto prices, plus a home-screen rates widget.

![Expo](https://img.shields.io/badge/Expo-SDK%2054-000020?logo=expo&logoColor=white)
![React Native](https://img.shields.io/badge/React_Native-20232A?logo=react&logoColor=61DAFB)
![Platform](https://img.shields.io/badge/platform-Android%20%7C%20iOS-blue)

## Screenshots

| Calculator | Currency exchange | Crypto prices |
| --- | --- | --- |
| ![Calculator screen](./assets/images/calculator.jpg) | ![Currency exchange screen](./assets/images/currency.jpg) | ![Crypto screen](./assets/images/crypto.jpg) |

## Features

- **Calculator** with calculation history
- **Currency converter** using live USD-based exchange rates ([ExchangeRate-API](https://www.exchangerate-api.com/))
- **Crypto prices** for Bitcoin and Ethereum ([CoinGecko API](https://www.coingecko.com/en/api))
- **Home-screen widget** showing the latest rates (Android)
- **Haptic feedback** and optional key sounds

## Tech stack

React Native, Expo SDK 54, Expo Router, expo-haptics, expo-audio, axios, react-native-android-widget, EAS Build.

## Getting started

### Prerequisites

- Node.js 18 or newer
- The [Expo Go](https://expo.dev/go) app on your phone, or an Android emulator / iOS simulator

### Run locally

```bash
git clone https://github.com/novasec-spec/CalculatorPro.git
cd CalculatorPro
npm install
npx expo start
```

Scan the QR code with Expo Go (Android) or the Camera app (iOS). You can also press `a` to open an Android emulator or `i` for the iOS simulator.

> The home-screen widget needs a [development build](https://docs.expo.dev/develop/development-builds/introduction/); it does not run inside Expo Go.

### Build an APK

```bash
npm install -g eas-cli
eas build -p android --profile preview
```

## Project structure

```
app/          # Screens (Expo Router)
components/   # Reusable UI components
widget/       # Android home-screen rates widget
hooks/        # Theme and colour-scheme hooks
utils/        # Sound helpers
assets/       # Icons, splash and screenshots
```

## Contact

Built by [John Munga (novasec-spec)](https://github.com/novasec-spec) · [technologiesnovasec@gmail.com](mailto:technologiesnovasec@gmail.com)
