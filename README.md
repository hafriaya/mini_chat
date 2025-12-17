# MiniChat

A simple chat application built with React Native and Expo.

## Features

- Real-time message display using FlatList
- User and bot message differentiation with styled bubbles
- Keyboard-aware input handling
- TypeScript support

## Getting Started

### Prerequisites

- Node.js installed
- Expo CLI installed globally: `npm install -g expo-cli`
- Expo Go app on your mobile device (iOS or Android)

### Installation

1. Install dependencies:
```bash
npm install
```

2. Start the development server:
```bash
npm start
```

3. Scan the QR code with:
   - **iOS**: Camera app
   - **Android**: Expo Go app

## Project Structure

```
mini_chat/
├── src/
│   ├── screens/
│   │   └── ChatScreen.tsx    # Main chat interface
│   └── types.ts               # TypeScript type definitions
├── assets/                    # Images and other assets
├── App.tsx                    # Main app component
├── package.json
└── app.json                   # Expo configuration
```

## Usage

- Type a message in the input field at the bottom
- Press Enter or submit to send the message
- Messages appear in styled bubbles (blue for user, gray for bot)

## Technologies

- React Native
- Expo
- TypeScript
- React Hooks (useState)

