# 🤫 WhisperChat

**WhisperChat** is a state-of-the-art, end-to-end ephemeral private messaging platform designed for instant, zero-footprint communications. It provides maximum security and privacy by storing messages in a completely temporary memory space and purging them immediately upon session termination.

🚀 **Live Demos:**
- **Netlify Deploy**: [privatechatbysujal.netlify.app](https://privatechatbysujal.netlify.app/)
- **GitHub Pages Deploy**: [sujalashish.github.io/Whisper-Chat](https://sujalashish.github.io/Whisper-Chat/)

---

## ✨ Features

- **🔐 Dynamic Passwords**: Option to add a secure passcode to any room. Members must enter the correct password before they are granted access.
- **🚫 Room Locking**: The room creator can lock the room (`🔒 Closed`) at any time, preventing new members from joining even if they have the code and password.
- **🔢 6-Digit Codes**: Lightweight, random, and collision-free numeric room codes that trigger the native numeric keyboard on mobile devices for seamless entry.
- **👥 Multi-User Rooms**: Configure participant limits (from 2 up to 100). The layout handles both private 1-on-1 chats and small groups flawlessly.
- **🧹 Epic Ephemerality**:
  - If a member leaves or disconnects, they are cleanly removed from the room.
  - If the **room creator** leaves or closes their browser tab, the entire room structure and all message histories are **permanently wiped** from the server instantly.
- **📷 Media Sharing & Progress Tracker**:
  - Share images and videos securely.
  - Real-time progress updates for both sender and receiver: shows percentage completed, current speed, and remaining time (ETA).
- **🎨 Modern Dark Glassmorphism UI**: Beautiful, fully responsive layout tailored for mobile devices with high-contrast color-coded nickname badges for each member.

---

## 🛠️ Tech Stack

- **Frontend**: Clean Semantic HTML5, CSS Custom Variables, Modern Typography (Inter & Outfit).
- **Backend/Realtime database**: Firebase Realtime Database & Firebase Client Authentication.
- **Hosting/Deployment**: Netlify (`netlify.toml` included).
- **File Sharing API**: Free, CORS-enabled anonymous upload storage.

---

## 🚀 How to Run Locally

1. **Clone this repository**:
   ```bash
   git clone https://github.com/YOUR_USERNAME/whisper-chat.git
   cd whisper-chat
   ```
2. **Launch a local server**:
   Use VS Code **Live Server** or any static host:
   ```bash
   npx serve .
   ```
3. **Register your localhost origin**:
   Ensure you add `http://localhost:5500` (or your local origin) inside your Firebase Console under **Authentication -> Settings -> Authorized domains** to allow Google Sign-In to function locally.

---

## 🔒 Firebase Realtime Database Rules Configuration

To prevent unauthorized access to your messages, configure the following rules in your Firebase Console:

```json
{
  "rules": {
    "rooms": {
      "$roomCode": {
        ".read": "auth != null",
        ".write": "auth != null && (!data.exists() || data.child('users').hasChild(auth.uid))",
        "messages": {
          ".read": "auth != null && data.parent().child('users').hasChild(auth.uid)",
          ".write": "auth != null && data.parent().child('users').hasChild(auth.uid)"
        }
      }
    }
  }
}
```

