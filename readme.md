# PearlsBoba Mobile App

A React Native mobile application for the PearsBoba Brand, a local new Boba Brand!

## Features

### 🗺️ Outlet Discovery
- View detailed information about outlet locations
- Real-time distance calculation from your current location
- Integrated maps navigation (iOS Maps & Google Maps)

### 📱 Contact & Communication
- One-tap calling functionality
- SMS messaging with pre-filled templates
- Direct phone number display with tap-to-call

### 📍 Location Services
- Platform-specific map integration
- Native navigation app launch
- Coordinates and address display

### 🎨 User Interface
- Clean, modern design with custom color scheme
- Smooth animations and transitions
- Responsive layout that works on various screen sizes
- Dark status bar styling

## Tech Stack

- **React Native** - Mobile app framework
- **Expo** - Development platform and toolchain
- **@expo/vector-icons (Ionicons)** - Icon library
- **React Navigation** - Navigation framework

## Prerequisites

Before you begin, ensure you have the following installed:
- Node.js (v14 or later)
- npm or yarn
- Expo CLI (`npm install -g expo-cli`)
- iOS Simulator (for Mac) or Android Studio (for Android development)

## Installation

1. Clone the repository:
```bash
git clone <repository-url>
cd outlet-locator-app
```

2. Install dependencies:
```bash
npm install
# or
yarn install
```

3. Start the development server:
```bash
expo start
# or
npm start
```

4. Run on your device:
   - Scan the QR code with Expo Go app (iOS/Android)
   - Press `i` for iOS simulator
   - Press `a` for Android emulator

## Project Structure

```
outlet-locator-app/
├── screens/
│   └── OutletDetailScreen.js    # Main outlet detail view
├── assets/                       # Images and static assets
├── App.js                        # Root component
├── package.json                  # Dependencies
└── README.md                     # Documentation
```


## Features Breakdown

### Contact Actions
- **Call**: Direct phone dialing
- **SMS**: Pre-filled message template
- **Directions**: Opens in native maps app

### UI Components
- Custom header with back navigation
- Icon-based information display
- Action buttons with haptic feedback
- Feature chips for amenities
- Distance badges with location icon

## Future Enhancements

- [ ] Add favorite outlets functionality
- [ ] Implement outlet reviews and ratings
- [ ] Add photo gallery for each outlet
- [ ] Include real-time availability status
- [ ] Add search and filter capabilities
- [ ] Implement offline mode with cached data
- [ ] Add social sharing features

## License

This project is licensed under the MIT License

## Support

For issues and questions, please open an issue in the repository.
Do note that this PearlsBoba is a frictional brand and it is not related to any other business.

---

Made with ❤️ using React Native
