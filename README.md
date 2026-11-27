# 🛒 Kutuku | eCommerce Mobile App

<div align="center">
  <img src="assets/images/kutuku-thumbnail.jpeg" alt="Kutuku eCommerce Mobile App" width="70%" />
</div>

<p align="center">
  <b>Kutuku</b> is a modern cross-platform eCommerce mobile app for browsing products, viewing stores, managing carts, tracking orders, and handling user profiles.
</p>

<p align="center">
  Built with React Native, Expo, and React Navigation.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Expo-SDK%2054-000020?style=for-the-badge&logo=expo&logoColor=white" alt="Expo SDK 54" />
  <img src="https://img.shields.io/badge/React%20Native-0.81-61DAFB?style=for-the-badge&logo=react&logoColor=black" alt="React Native" />
  <img src="https://img.shields.io/badge/TypeScript-007ACC?style=for-the-badge&logo=typescript&logoColor=white" alt="TypeScript" />
  <img src="https://img.shields.io/badge/React%20Navigation-7-61DAFB?style=for-the-badge&logo=react&logoColor=black" alt="React Navigation" />
  <img src="https://img.shields.io/badge/License-MIT-green?style=for-the-badge" alt="MIT License" />
</p>

## Features

- Product browsing with categories and featured items.
- Store profile screen with products and follow action.
- Search experience with recent searches, suggestions, and filters.
- Cart screen with item quantity management.
- Checkout flow with address selection and order summary.
- Order tracking screen with map and delivery progress.
- User authentication screens.
- Profile and settings screens.
- Clean reusable UI components.
- Responsive layouts for different device sizes.

## Tech Stack

- Expo SDK 54
- React Native
- React Navigation 7
- TypeScript
- Expo Vector Icons
- React Native Maps
- Supabase
- Expo SQLite
- Expo Secure Store
- Google Fonts via Expo Font

## Project Structure

```
assets/
src/
  components/
  constants/
  context/
  hooks/
  navigation/
  screens/
  tabs/
  types/
  utils/
```

## Getting Started

### Prerequisites

- Node.js.
- npm or yarn.
- Expo CLI.
- Android Studio or Xcode for native emulators.

### Installation

1. Clone the repository.

```bash
git clone https://github.com/frankiefab100/ecommerce-expo-app
cd ecommerce-expo-app
```

1. Install dependencies.

```bash
npm install
```

1. Start the app.

```bash
npx expo start
```

You can then open the app in:

- Expo Go.
- Android emulator.
- iOS simulator.
- Development build.

## Running on a Device

### Android

- Make sure an Android emulator is running.
- Run `npx expo start`.
- Press `a` in the terminal to open Android.

### iOS

- Make sure the simulator is available on macOS.
- Run `npx expo start`.
- Press `i` in the terminal to open iOS.


## Screenshots

| Onboarding | Home | Favorite |
| --- | --- | --- |
| <img src="assets/screenshots/onboarding.PNG" alt="Onboarding" width="220" /> | <img src="assets/screenshots/home.PNG" alt="Home" width="220" /> | <img src="assets/screenshots/favorite.PNG" alt="Favorite" width="220" /> |

| Create Account| Verification | Store |
| --- | --- | --- |
| <img src="assets/screenshots/signup.PNG" alt="Signup" width="220" /> | <img src="assets/screenshots/verification-success.PNG" alt="verification" width="220" /> | <img src="assets/screenshots/store.PNG" alt="Store" width="220" /> |

| Order | Order Tracking | Notification |
| --- | --- | --- |
| <img src="assets/screenshots/my-order.PNG" alt="Order" width="220" /> | <img src="assets/screenshots/order-tracking.PNG" alt="Order Tracking" width="220" /> | <img src="assets/screenshots/notification.PNG" alt="Notification" width="220" /> |

| Address | Add New card | Order Successful |
| --- | --- | --- |
| <img src="assets/screenshots/address.PNG" alt="Address" width="220" /> | <img src="assets/screenshots/add-new-card.PNG" alt="Add New Card" width="220" /> | <img src="assets/screenshots/order-success.PNG" alt="order Successful" width="220" /> |

| Cart | Search | Security |
| --- | --- | --- |
| <img src="assets/screenshots/my-cart.PNG" alt="Cart" width="220" /> | <img src="assets/screenshots/search.PNG" alt="Search" width="220" /> | <img src="assets/screenshots/security.PNG" alt="Security" width="220" /> |

| Message | Inbox | Settings |
| --- | --- | --- |
| <img src="assets/screenshots/message.PNG" alt="Message" width="220" /> | <img src="assets/screenshots/inbox.PNG" alt="Inbox" width="220" /> | <img src="assets/screenshots/settings.PNG" alt="Settings" width="220" /> |

## Design Credits

The UI is inspired by the [Kutuku eCommerce mobile app](https://www.figma.com/community/file/1336401686330952405) design system from Figma Community.

## License

This project is licensed under the MIT License.
