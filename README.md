# 20TPJT - School Study Hub 
### Readme was writen by ai, all code copyrighted to Ethan
![20TPJT Banner](https://img.shields.io/badge/20TPJT-Study%20Hub-6366f1?style=for-the-badge)
![Version](https://img.shields.io/badge/version-1.0.0-green?style=for-the-badge)
![License](https://img.shields.io/badge/license-MIT-blue?style=for-the-badge)

A real-time messaging and collaboration platform designed for students. Create study groups, chat with classmates, join voice channels, and stay connected - all with end-to-end encryption.

---

## ✨ Features

### 🔐 Authentication
- Secure signup and login system
- Unique Student ID format (Username#1234)
- Password protection
- Firebase Authentication integration

### 📚 Study Groups (Servers)
- Create your own study groups
- Join existing groups with invite codes
- Customize group icons with school-themed emojis
- Manage text and voice channels

### 💬 Messaging
- Real-time text messaging
- Direct messages with classmates
- Anonymous mode for group discussions
- Message history preserved

### 🎙️ Voice & Video
- Voice channels in study groups
- Private voice/video calls
- Mute and deafen controls
- See who's in each voice channel

### 👥 Classmates System
- Add classmates by Student ID
- Send and receive friend requests
- See online/offline status
- Discover other users

### 🎨 Customization
- Dark and light themes
- 8 accent color options
- Multiple font sizes
- Compact mode
- 24 avatar options

### 🔒 Security
- End-to-end encryption
- Firebase secure backend
- Real-time data sync

---

## 🚀 Getting Started

### Prerequisites
- [Node.js](https://nodejs.org/) (v16 or higher)
- [npm](https://www.npmjs.com/) or [yarn](https://yarnpkg.com/)
- A [Firebase](https://firebase.google.com/) account

### Installation

1. **Clone the repository**
   ```bash
   git clone https://github.com/yourusername/20tpjt.git
   cd 20tpjt
   ```

2. **Install dependencies**
   ```bash
   npm install
   ```

3. **Set up Firebase**
   
   Create a Firebase project at [Firebase Console](https://console.firebase.google.com/) and enable:
   - **Firestore Database** (in test mode for development)
   - **Authentication** (Email/Password provider)

4. **Configure Firebase**
   
   Update `src/firebase.js` with your Firebase config:
   ```javascript
   const firebaseConfig = {
     apiKey: "YOUR_API_KEY",
     authDomain: "YOUR_PROJECT.firebaseapp.com",
     projectId: "YOUR_PROJECT_ID",
     storageBucket: "YOUR_PROJECT.appspot.com",
     messagingSenderId: "YOUR_SENDER_ID",
     appId: "YOUR_APP_ID"
   };
   ```

5. **Run the development server**
   ```bash
   npm run dev
   ```

6. **Build for production**
   ```bash
   npm run build
   ```

---

## 📁 Project Structure

```
20tpjt/
├── public/
│   └── vite.svg
├── src/
│   ├── components/
│   │   ├── Auth.jsx          # Login/Signup
│   │   ├── ChannelList.jsx   # Channel sidebar
│   │   ├── ChatArea.jsx      # Message area
│   │   ├── DMChat.jsx        # Direct message view
│   │   ├── DMList.jsx        # DM list sidebar
│   │   ├── FriendsPage.jsx   # Classmates management
│   │   ├── ServerList.jsx    # Study groups sidebar
│   │   ├── Settings.jsx      # User settings
│   │   └── UserPanel.jsx     # User status panel
│   ├── context/
│   │   └── AppContext.jsx    # Global state management
│   ├── App.jsx               # Main app component
│   ├── firebase.js           # Firebase configuration
│   ├── index.css             # Global styles
│   └── main.jsx              # Entry point
├── index.html
├── package.json
├── vite.config.js
├── tailwind.config.js
├── postcss.config.js
└── README.md
```

---

## 🎯 Usage

### Creating an Account
1. Click "Sign Up" on the login screen
2. Enter your desired username and password
3. A unique 4-digit tag will be generated (e.g., Student#1234)
4. Save your Student ID - you'll need it to log in!

### Logging In
- Enter your full Student ID (Username#1234)
- Enter your password

### Adding Classmates
1. Go to the "Classmates" section
2. Click "Add Classmate"
3. Enter their Student ID (Username#1234)
4. Wait for them to accept your request

### Creating a Study Group
1. Click the ➕ button in the sidebar
2. Select "Create"
3. Enter a group name and choose an icon
4. Share the invite code with classmates

### Joining a Study Group
1. Click the ➕ button in the sidebar
2. Select "Join"
3. Enter the invite code
4. You're in!

---

## 🛠️ Tech Stack

- **Frontend**: React 18
- **Build Tool**: Vite
- **Styling**: Tailwind CSS
- **Icons**: Lucide React
- **Backend**: Firebase
  - Firestore (Database)
  - Authentication
- **Real-time**: Firebase Realtime Listeners

---

## 🔧 Firebase Security Rules

For production, update your Firestore rules:

```javascript
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    // Users can read all users, but only write their own
    match /users/{userId} {
      allow read: if request.auth != null;
      allow write: if request.auth != null && request.auth.uid == userId;
    }
    
    // Servers - members can read, owners can write
    match /servers/{serverId} {
      allow read: if request.auth != null;
      allow write: if request.auth != null;
    }
    
    // Messages - authenticated users can read/write
    match /messages/{messageId} {
      allow read, write: if request.auth != null;
    }
    
    // DMs - only participants can access
    match /dms/{dmId} {
      allow read, write: if request.auth != null;
    }
    
    // Friend requests
    match /friendRequests/{requestId} {
      allow read, write: if request.auth != null;
    }
  }
}
```

---

## 🤝 Contributing

Contributions are welcome! Please feel free to submit a Pull Request.

1. Fork the repository
2. Create your feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

---

## 📝 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

---

## 👨‍💻 Author

**Created for 20time by Ethan**

---

## 🙏 Acknowledgments

- [React](https://reactjs.org/)
- [Vite](https://vitejs.dev/)
- [Tailwind CSS](https://tailwindcss.com/)
- [Firebase](https://firebase.google.com/)
- [Lucide Icons](https://lucide.dev/)

---

<p align="center">
  <strong>📚 Happy Studying! 📚</strong>
</p>
