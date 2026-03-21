📸 React Native Camera App

A high-performance mobile camera application built with React Native. This app provides real-time camera preview, photo capture, and media handling with a smooth and responsive user experience.

🚀 Features
📷 Real-time camera preview
📸 Capture high-quality photos
🔄 Front / back camera switching
💡 Flash control (on/off/auto)
🖼️ Image preview after capture
💾 Save images to device storage
📱 Fully responsive UI (optimized for mobile devices)
⚡ Fast and lightweight performance
🧰 Tech Stack
React Native
Expo / React Native CLI (depending on setup)
react-native-vision-camera or expo-camera
TypeScript (optional but recommended)
AsyncStorage / FileSystem for storage handling
📦 Installation
1. Clone the repository
git clone https://github.com/your-username/camera-app.git
cd camera-app
2. Install dependencies
npm install
# or
yarn install
3. Install native dependencies (if using Vision Camera)
npx pod-install
▶️ Running the App
For Expo
npx expo start
For React Native CLI
npx react-native run-android
npx react-native run-ios
🔐 Permissions

Make sure to configure permissions for camera and storage:

Android (AndroidManifest.xml)
<uses-permission android:name="android.permission.CAMERA" />
<uses-permission android:name="android.permission.WRITE_EXTERNAL_STORAGE" />
iOS (Info.plist)
<key>NSCameraUsageDescription</key>
<string>This app requires access to your camera</string>

<key>NSPhotoLibraryAddUsageDescription</key>
<string>This app saves photos to your gallery</string>
