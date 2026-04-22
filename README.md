# BEACON 
## Broadcast Emergency Alerts Community Offline Network

A revolutionary disaster response communication app that enables resilient peer-to-peer communication when traditional infrastructure fails.

---

##  Application Interface

### Key Screens & Features

| | | | |
|---|---|---|---|
| ![Screen 1](img0.jpeg) | ![Dashboard](img1.jpeg) | ![Chat](img2.jpeg) | ![Resources](img3.jpeg) |
| ![Profile](img4.jpeg) | ![Cluster Setup](img5.jpeg) | ![Network Connection](img6.jpeg) | ![Screen 8](img7.jpeg) |

---

## Project Overview

**BEACON** is a sophisticated Flutter-based mobile application designed to revolutionize emergency communication during disasters, power outages, and network failures. When traditional communication channels go dark, BEACON automatically creates mesh networks of connected smartphones, enabling users to:

-  Share critical information in real-time
-  Coordinate resources and emergency response
-  Request help without cellular or internet connectivity
-  Receive emergency alerts across the network
-  Communicate hands-free with voice commands

The app features an **intuitive, emergency-optimized interface** designed for high-stress situations, ensuring users can communicate effectively when it matters most.

---

##  Core Features

### 1. **Dashboard & Network Management**
- **Intelligent Role Selection**: Users can join existing clusters or create new ones as cluster owners
- **Real-time Network Status**: Visual representation of connected devices and network health
- **Cluster Management**: Create, manage, and monitor peer-to-peer clusters
- **Device Discovery**: Automatic detection and connection of nearby devices using Bluetooth Low Energy (BLE) technology
- **Ownership Transfer**: Seamlessly transfer cluster leadership to maintain network resilience

### 2. **Emergency Chat System**
- **Real-time Messaging**: Send and receive emergency messages instantly across the P2P network
- **Dual Chat Modes**:
  - **Private Chats**: Direct device-to-device communication
  - **Group Chats**: Cluster-wide messaging for coordinated responses
- **Message Persistence**: All messages are securely stored locally with encryption
- **Unread Message Tracking**: Know when new messages arrive with visual indicators
- **Online/Offline Status**: Real-time device status monitoring

### 3. **Resource Coordination Center**
- **Resource Request & Fulfillment System**: 
  - Post requests for critical resources (Food/Water, Medical supplies, Shelter)
  - Coordinate resource allocation across the network
- **Resource Types Supported**:
  -  Food & Water supplies
  -  Medical assistance and supplies
  -  Temporary shelter
- **Status Tracking**: Monitor resources through lifecycle (Requested → Fulfilled → Posted → Delivered)
- **Network-Wide Availability**: Share and discover resources across all connected devices
- **Critical Resource Prioritization**: Highlight urgent resource needs during emergencies

### 4. **Voice-Enabled Communication**
- **Voice Commands**: Hands-free operation using natural language voice commands
- **Speech-to-Text**: Convert spoken words to messages for accessibility
- **Text-to-Speech**: Automatic voice feedback and message reading for critical information
- **Accessibility First**: Designed for high-stress situations where typing may be difficult
- **Multi-language Support Ready**: Foundation for multilingual voice support

### 5. **User Profile Management**
- **Device Profile**: Store and display device name, unique identifier, and user information
- **Device Information**: Access to device specifications and capabilities
- **Profile Persistence**: Secure local storage of user preferences and settings
- **Device UUID**: Unique identifier for reliable peer-to-peer connections

### 6. **Advanced Security & Data Protection**
- **End-to-End Encryption**: SQLCipher integration for encrypted local database storage
- **Secure Credential Storage**: Flutter Secure Storage for sensitive data protection
- **Permission Management**: Fine-grained control over app permissions (Bluetooth, location, notifications)
- **Data Isolation**: Each user's data is isolated and protected locally
- **Automatic Key Derivation**: Secure key management for encrypted communications

### 7. **Notification & Alert System**
- **Push Notifications**: Receive critical emergency alerts and messages
- **Smart Notification Routing**: Notifications intelligently route to relevant screens
- **Foreground Alerts**: In-app notification display for active users
- **Background Service**: Notifications work even when the app is backgrounded
- **Non-intrusive Design**: Alert fatigue prevention with intelligent notification management

### 8. **Offline-First Architecture**
- **No Internet Required**: Complete functionality without cellular or internet connectivity
- **Peer-to-Peer Mesh Network**: Uses Nearby Connections API for device-to-device communication
- **Automatic Sync**: When connectivity is restored, changes synchronize automatically
- **Graceful Degradation**: Feature set adapts based on available network conditions

---

## Technical Architecture

### Technology Stack

| Category | Technology |
|----------|-----------|
| **Framework** | Flutter (Dart) |
| **State Management** | Provider |
| **Navigation** | GoRouter |
| **Database** | SQLite with SQLCipher encryption |
| **P2P Connectivity** | Nearby Connections API |
| **Voice Processing** | Google Speech-to-Text, Flutter TTS |
| **Local Storage** | SharedPreferences, Flutter Secure Storage |
| **Notifications** | Flutter Local Notifications |
| **Platform Support** | Android, iOS, Windows, macOS, Linux, Web |


### Architecture Patterns

- **MVVM Pattern**: ViewModels manage business logic and UI state
- **Repository Pattern**: Abstract data access with multiple implementations
- **Strategy Pattern**: Payload handling strategies for different message types
- **Dependency Injection**: Provider for efficient dependency management
- **Separation of Concerns**: Clear boundaries between UI, business logic, and data layers


##  Key Features Deep Dive

### Peer-to-Peer Communication
- Leverages **Nearby Connections API** for Bluetooth-based mesh networking
- Automatic device discovery and connection
- Payload strategy pattern for handling different message types
- Real-time synchronization of cluster state across connected devices

### Resilient Cluster Architecture
- **Cluster Owner**: Manages network topology and resource coordination
- **Cluster Members**: Contribute to network by relaying messages and resources
- **Ownership Transfer**: Automatically promotes new owners if current owner disconnects
- **Self-Healing Network**: System automatically adapts to device disconnections

### Emergency-Optimized UX
- **Large Touch Targets**: Designed for operation during high-stress situations
- **Voice-First Interaction**: Hands-free operation for accessibility
- **Clear Visual Hierarchy**: Critical information is immediately visible
- **High Contrast UI**: Easy to read in various lighting conditions

### Data Integrity & Privacy
- All sensitive data encrypted at rest using SQLCipher
- User data never leaves the device
- Credentials securely stored using platform-specific secure storage
- HTTPS-ready for future cloud sync features

### Multi-Device Two-Way Testing
The project includes sophisticated integration tests for multi-device scenarios, ensuring reliable P2P communication and synchronization across multiple connected devices.

### Smart Notification Routing
Notifications intelligently navigate to the correct screen based on content type:
- Chat messages route to the chat screen
- Resource updates route to the resources screen
- System alerts display globally

### Voice Command Integration
Natural language voice commands allow users to:
- Initiate chats ("Call John")
- Request resources ("I need medical help")
- Update status ("Mark me as safe")

---

##  Testing & Quality Assurance

The project includes comprehensive test coverage:

```
test/
├── dashboard_view_model_test.dart      # State management tests
├── dashboard_widget_test.dart          # UI component tests
├── nearby_connections_test.dart        # P2P networking tests
├── speech_to_text_test.dart            # Voice feature tests
├── widget_test.dart                    # General widget tests
└── view_models/                        # Business logic tests

integration_test/
├── app_flow_test.dart                  # Full app workflow
├── app_navigation_test.dart            # Navigation testing
├── app_test.dart                       # General app tests
├── profile_flow_test.dart              # Profile management flow
├── two_device_test.dart                # Multi-device scenarios
└── helpers/test_helpers.dart           # Test utilities
```

---



### Getting Started

```bash
# Clone the repository
git clone https://github.com/kiwi107/BEACON---Broadcast-Emergency-Alerts-Community-Offline-Network
cd beacon-project

# Get dependencies
flutter pub get

# Run the app
flutter run

# Run tests
flutter test

# Run integration tests
flutter test integration_test/

# Build release APK (Android)
flutter build apk --release

# Build release app (iOS)
flutter build ios --release
```








