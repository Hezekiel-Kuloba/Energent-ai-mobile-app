# Energent MOBILE APP POC - Main Summary & Essential Flutter Commands

## Download Mobile App APK - https://drive.google.com/file/d/124JMDPxpZGOagxJE8CDBLptH132tj0e2/view?usp=sharing

## 📱 **App Screenshots**

| | | |
|---|---|---|
| <img width="320" height="720" alt="Chat Interface" src="https://github.com/user-attachments/assets/5e3ad4f3-afe4-464c-95b7-76c5a9a867b9" /> | <img width="320" height="720" alt="Message Flow" src="https://github.com/user-attachments/assets/7bd960e0-927c-4bac-bdc4-c2d51dbd5232" /> | <img width="320" height="720" alt="Desktop Control" src="https://github.com/user-attachments/assets/98f71745-ccb0-4390-94c8-2690579bccff" /> |
| <img width="320" height="720" alt="VNC Viewer" src="https://github.com/user-attachments/assets/aae9db0c-24e4-4ab0-bd72-93db48e46a79" /> | <img width="320" height="720" alt="Tool Panel" src="https://github.com/user-attachments/assets/20214b26-526e-4816-9593-27b7901ea6a3" /> | <img width="320" height="720" alt="Debug Panel" src="https://github.com/user-attachments/assets/8f92a5d4-cda3-4804-8434-346e4c63ec9a" /> |
| <img width="320" height="720" alt="Session Manager" src="https://github.com/user-attachments/assets/0390784a-ff4f-4b8b-b4ff-0f82379cf146" /> | <img width="320" height="720" alt="Web Search Results" src="https://github.com/user-attachments/assets/276351cd-f822-4f1e-8207-fe0baa564f34" /> | |

---

## 📱 **App Summary**

**Energent POC** is a Flutter mobile app that enables natural language control of a remote desktop via AI chat. Users can:
- Chat with an AI agent (Claude via Next.js backend)
- Send commands to manipulate a remote desktop (E2B sandbox) (Still in development)
- Get real-time web search results
- Manage multiple chat sessions
- Monitor tool executions via debug panel

## 🏗️ **Key Architecture**
- **Frontend**: Flutter with Riverpod state management
- **Backend**: Next.js API with Anthropic Claude + E2B SDK
- **Communication**: NDJSON streaming (not SSE)
- **Data Flow**: User → Flutter → Next.js → Claude → Tools → Stream back

## 🔧 **Core Features**
1. **Chat Interface** - Real-time message streaming with NDJSON parsing
2. **Desktop Control** - 12+ tools (screenshots, clicks, typing, bash, etc.)
3. **Web Search** - Integrated via Serper API
4. **Session Management** - Multi-chat with persistence
5. **VNC Viewer** - Desktop screen display
6. **Debug Panel** - Tool execution monitoring

## 🚀 **MAIN FLUTTER COMMANDS**

### 1. **Run the App**
```bash
# Basic run (auto-detects device)
flutter run

# Run on specific platform
flutter run -d chrome      # Web
flutter run -d android     # Android
flutter run -d ios         # iOS

# Run with hot reload (default)
flutter run --hot-reload
```

### 2. **Build Commands**
```bash
# Build APK for Android
flutter build apk --release

# Build App Bundle (Play Store)
flutter build appbundle --release

# Build for iOS
flutter build ios --release

# Build for Web
flutter build web --release
```

### 3. **Project Setup**
```bash
# Get dependencies
flutter pub get

# Update dependencies
flutter pub upgrade

# Clean project
flutter clean

# Analyze code
flutter analyze
```

### 4. **Testing**
```bash
# Run all tests
flutter test

# Run with coverage
flutter test --coverage
```

### 5. **Essential Maintenance**
```bash
# Check Flutter installation
flutter doctor

# Update Flutter SDK
flutter upgrade

# Format code
dart format lib/
```

## ⚙️ **Quick Start**
```bash
# 1. Start backend server (separate terminal)
cd backend && npm run dev

# 2. Run Flutter app
flutter run -d chrome

# 3. Or for mobile
flutter run -d android
```

## 📡 **API Response Format**
App expects **NDJSON** streaming:
```
f:{"messageId":"msg-123"}   # First message with ID
0:"Hello"                    # Text chunks
0:" world!"
e:{...}                      # End marker
```

**Key Files**:
- `api_service.dart` - NDJSON stream handling
- `dashboard_screen.dart` - Main UI
- `session_provider.dart` - State management
- `backend/route.ts` - Tool execution logic
