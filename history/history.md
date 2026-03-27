# Project History & Milestones 📜

> [!IMPORTANT]
> **🤖 AI HANDOFF NOTES & CURRENT STATE**
> - **Current State**: Project initialized. Implementation plan for "PixCam" manual camera app is created and approved.
> - **Next Step**: Initialize React Native project and configure dependencies.

**Project Persona**: Professional manual camera app for Pixel 6a (PixCam).
**Tech Stack**: React Native, `react-native-vision-camera` v4, `react-native-reanimated`, Material 3.
**Design Language**: Gcam-inspired, Material 3, clean layout with slide-up manual controls.
**Repository**: Not yet initialized (local only).

### 🛡️ Safety & Push Policy
- **Primary Remote**: N/A
- **Ignore Files**: `history/` is in `.gitignore`.
- **Secret Safety**: No secrets yet.

### ✅ Verification Protocol
- **Linting**: `npm run lint`
- **Build**: `npm run build:android`
- **Visuals**: Browser/Emulator screenshots (limited hardware support).

### 📚 External Intelligence
- **Official Docs**: https://react-native-vision-camera.com/

- [ ] **Next Up**: Initialize React Native project.

---

### 🏗️ Phase 0: Implementation Strategy
**1. Modular Initialization**:
- Using React Native for cross-platform capability with a focus on Android (Pixel 6a) manual features.

**2. Surgical Implementation**:
- Chunking UI into components: Viewfinder, ShutterBar, ManualSliders.

### 📍 Current Architecture & Flow
- (To be defined upon project creation)

### 🚧 What's In Progress
- [ ] **Active Task**: Project Initialization.
- [ ] **Next Up**: Camera Engine Setup.

### 📉 Technical Debt & Gotchas
- **Hardware Limitation**: Manual controls (ISO/Shutter) cannot be fully tested in typical CI/CD or virtual environments.

---

### 📝 Change Log (Git-Style)
- **chore**: [2026-03-27] Created implementation plan and project history file.

### 📅 Future Roadmap
- [ ] **v1.0**: Core manual controls (ISO, Shutter, Focus) + Photo capture.
- [ ] **v1.1**: Video capture + RAW support.
