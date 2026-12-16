# Architecture Overview

https://madhub.io

## Project Structure

This SDK provides multiple interfaces for Android-based social media automation:

```
madhub-social-media-automation-sdk/
├── android/                    # Native Android SDK (Java/Kotlin)
│   ├── MadhubAutomation.java  # Core automation class
│   ├── FacebookAutomation.java
│   ├── InstagramAutomation.java
│   ├── TikTokAutomation.java
│   └── build.gradle           # Android build configuration
│
├── facebook_automation.py      # Python API wrapper
├── instagram_automation.py     # Python API wrapper
├── tiktok_automation.py        # Python API wrapper
├── index.js                    # JavaScript/Node.js API wrapper
│
└── README.md                   # Main documentation
```

## Architecture Layers

### 1. Android Native Layer (Core)

**Location**: `android/` directory

The native Android SDK provides the core automation capabilities:

- **Language**: Java/Kotlin
- **Platform**: Android 7.0+ (API 24+)
- **Purpose**: Direct integration with Android devices
- **Use Case**: Native Android app development

**Key Classes**:
- `MadhubAutomation`: Base automation class
- `FacebookAutomation`: Facebook-specific automation
- `InstagramAutomation`: Instagram-specific automation
- `TikTokAutomation`: TikTok-specific automation

### 2. Python API Wrapper Layer

**Location**: `*_automation.py` files

The Python SDK provides a high-level API for automation control:

- **Language**: Python 3.8+
- **Purpose**: Server-side automation control and monitoring
- **Use Case**: 
  - Automation orchestration
  - Data analysis and reporting
  - Integration with Python-based systems
  - Remote control of Android devices running MadHub

**Note**: Python code acts as an API wrapper/controller that communicates with Android devices running the MadHub app. It does NOT run automation directly on Android - it controls and monitors the Android automation.

### 3. JavaScript/Node.js API Wrapper Layer

**Location**: `index.js`

The JavaScript SDK provides Node.js integration:

- **Language**: JavaScript (Node.js 14+)
- **Purpose**: Web-based automation control
- **Use Case**:
  - Web dashboard integration
  - Node.js backend services
  - Remote automation management

## How It Works

### Native Android Automation (Primary)

```
Android Device
    ↓
MadHub Android App (Native)
    ↓
Automation Execution (Java/Kotlin)
    ↓
Social Media Platforms (Facebook/Instagram/TikTok)
```

### Python/JavaScript Control (Secondary)

```
Python/JavaScript Script
    ↓
API Communication
    ↓
Android Device (Running MadHub App)
    ↓
Automation Execution
    ↓
Social Media Platforms
```

## Why Python/JavaScript?

While the core automation runs natively on Android, Python and JavaScript SDKs provide:

1. **Remote Control**: Control Android devices from servers/computers
2. **Orchestration**: Manage multiple Android devices simultaneously
3. **Monitoring**: Collect automation data and generate reports
4. **Integration**: Integrate with existing Python/JavaScript systems
5. **Automation**: Schedule and manage automation workflows

## Installation Priority

1. **First**: Install MadHub Android app on Android device
   - Download from: https://madhub.io
   - Install APK on Android device/emulator

2. **Then**: Use SDKs for advanced control
   - Android SDK: For native Android app development
   - Python SDK: For server-side control and monitoring
   - JavaScript SDK: For web-based integration

## For Complete Android App

The **MadHub Android app** provides the full automation solution with:
- ✅ Intuitive UI (no coding required)
- ✅ All automation features
- ✅ 24/7 operation
- ✅ Cloud phone and emulator support

**Visit**: https://madhub.io

---

**Keywords**: android automation, android sdk, social media automation, facebook automation, instagram automation, tiktok automation, android app development, java android, kotlin android

