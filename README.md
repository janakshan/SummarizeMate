# SummarizeMate

A React Native mobile application built with Expo.

## Project Information

- **Name**: summarizemate
- **Version**: 1.0.0
- **Platform**: React Native with Expo
- **React Native Version**: 0.79.3
- **React Version**: 19.0.0
- **Expo SDK**: ~53.0.11

## Dependencies

### Core Dependencies

- **@react-navigation/bottom-tabs** (^7.3.15) - Bottom tab navigation
- **@react-navigation/native** (^7.1.11) - React Navigation core
- **@react-navigation/stack** (^7.3.4) - Stack navigation
- **@react-native-async-storage/async-storage** (^2.2.0) - Local storage solution
- **expo** (~53.0.11) - Expo framework
- **expo-status-bar** (~2.2.3) - Status bar management
- **lucide-react-native** (^0.517.0) - Icon library
- **react** (19.0.0) - React library
- **react-native** (0.79.3) - React Native framework
- **react-native-gesture-handler** (^2.26.0) - Gesture handling
- **react-native-safe-area-context** (^5.4.1) - Safe area handling
- **react-native-svg** (^15.12.0) - SVG support

### Development Dependencies

- **@babel/core** (^7.20.0) - Babel compiler core
- **@babel/preset-env** (^7.28.0) - Babel environment preset
- **@babel/preset-react** (^7.27.1) - Babel React preset
- **@testing-library/jest-native** (^5.4.3) - Jest matchers for React Native
- **@testing-library/react-native** (^13.2.0) - Testing utilities for React Native
- **babel-preset-expo** (^13.2.2) - Babel preset for Expo
- **jest** (^29.7.0) - JavaScript testing framework
- **jest-environment-jsdom** (^29.7.0) - Jest DOM environment
- **react-test-renderer** (^19.0.0) - React test renderer

## Available Scripts

### Development

- `npm start` - Start the Expo development server with dev client
- `npm run android` - Run the app on Android emulator/device
- `npm run ios` - Run the app on iOS simulator/device
- `npm run web` - Run the app in web browser

### Testing

- `npm test` - Run all tests with Jest
- `npm run test:watch` - Run tests in watch mode
- `npm run test:coverage` - Run tests and generate coverage report

## Testing Configuration

The project uses Jest with the following configuration:

- **Preset**: react-native
- **Setup Files**: `jest.setup.js`
- **Transform Ignore Patterns**: Configured to transform React Native, React Navigation, Expo, and related packages

## Getting Started

1. Install dependencies:
   ```bash
   npm install
   ```

2. Start the development server:
   ```bash
   npm start
   ```

3. Run on your preferred platform:
   ```bash
   npm run android  # For Android
   npm run ios      # For iOS
   npm run web      # For Web
   ```

## Testing

Run tests with:
```bash
npm test
```

For continuous testing during development:
```bash
npm run test:watch
```

To generate a test coverage report:
```bash
npm run test:coverage
```
