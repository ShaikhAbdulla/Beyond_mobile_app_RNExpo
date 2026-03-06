📱 Beyond Gallery - Mobile App
A high-performance React Native application built with Expo, featuring secure authentication, offline media storage, and a seamless user experience.

🚀 Core Features & Technical Requirements
This project satisfies the following technical assessment criteria:

Secure Authentication: Implemented using JWT (JSON Web Tokens) with a dual-token system (Access & Refresh).

Auto-Refresh Token: Includes a custom Axios Interceptor that silently handles 401 Unauthorized errors by fetching a new access token via the /refresh endpoint without interrupting the user.

Media Management: Supports uploading and viewing both Images and Videos using the latest expo-image-picker.

Offline Persistence (Requirement 8): Uses SQLite via expo-sqlite to cache gallery data and favorites, allowing the app to function without an internet connection.

Secure Storage: Sensitive tokens are stored using expo-secure-store, providing hardware-encrypted security (Keychain/Keystore).

Performance UI: Features Skeleton Loaders, FlatList for smooth scrolling of 100+ items, and custom Toasts for user feedback.

🛠️ Tech Stack
Framework: Expo (React Native)

State Management: React Context API

Networking: Axios with Interceptors

Database: SQLite (Local)

Storage: Expo SecureStore

Icons: Lucide React / Expo Vector Icons

📦 Installation & Setup
Clone the repository:

Bash
git clone <your-repo-url>
cd Beyond_mobile
Install dependencies:

Bash
npm install
Configure Environment:
Update the BASE_URL in src/api/apiClient.js to point to your live backend:
https://beyond-backend-qzew.onrender.com/api

Start the app:

Bash
npx expo start
🤖 APK Build Instructions
The application was built using EAS (Expo Application Services).

Build Profile: preview

Build Type: apk

Command used: eas build -p android --profile preview

Note to Examiner: To install the APK, download the file from the provided Expo link, allow "Install from Unknown Sources" on your Android device, and run the installer.

🧹 Cleanup & Security
Logout: On logout, the app securely clears all JWT tokens from SecureStore and truncates the local SQLite database to ensure data privacy.
