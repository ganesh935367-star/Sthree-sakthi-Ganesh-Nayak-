# Sthree Sakthi - Women's Safety Application

## Project Report & Documentation

---

## 1. Executive Summary

**Sthree Sakthi** is a comprehensive women's safety application designed to provide instant emergency assistance through multiple activation methods. The app combines voice detection, shake detection, silent panic modes, and live location tracking to ensure women can access help in any dangerous situation.

### Key Highlights
- **Multiple SOS Triggers**: Voice, shake, silent panic, manual button
- **Auto Emergency Response**: Automatic calling, SMS, and location sharing
- **Real-time Tracking**: Live GPS tracking with minute-by-minute updates
- **Evidence Capture**: Audio, video, and photo recording during emergencies
- **Disguise Mode**: Hides app as a calculator for discrete use
- **Safety Score**: Gamified protection level dashboard

---

## 2. Technology Stack

| Component | Technology |
|-----------|------------|
| Frontend Framework | React 18.3.1 |
| Build Tool | Vite |
| Styling | Tailwind CSS |
| Language | TypeScript |
| UI Components | shadcn/ui + Radix UI |
| Routing | React Router DOM 6.30 |
| State Management | React Hooks + localStorage |
| Maps | Mapbox GL |
| Animations | Tailwind CSS Animate |
| Icons | Lucide React |

---

## 3. Features Overview

### 3.1 Emergency SOS System

#### Manual SOS Button
- Large, prominent red button on dashboard
- 5-second countdown before activation (allows cancellation)
- Visual and audio feedback

#### Voice Detection
- Continuous speech recognition using Web Speech API
- Emergency keywords detected:
  - English: "help", "help me", "save me", "emergency", "danger", "police", "fire", "attack", "assault", "stop"
  - Hindi: "bachao", "madad"
- Audio level visualization
- Real-time transcript display

#### Shake Detection
- Accelerometer-based detection
- Triggers on 3 rapid shakes
- Configurable sensitivity
- Works even when screen is locked (on supported devices)

#### Silent Panic Mode
- Discrete 5-tap trigger pattern
- No visible/audible indicators
- Ideal for dangerous situations where phone use might be noticed

### 3.2 Emergency Response Actions

When SOS is triggered, the system automatically:

1. **Auto-Call** - Immediately calls the primary emergency contact
2. **SMS Alert** - Sends emergency SMS with location to all contacts
3. **Location Sharing** - Shares live location every minute
4. **WhatsApp Integration** - Opens WhatsApp with pre-filled emergency message
5. **Browser Notifications** - Persistent emergency alerts
6. **Evidence Recording** - Can capture audio/video/photos

### 3.3 Live Location Tracking

- **Real-time GPS tracking** using Mapbox
- **Location history** stored during emergencies
- **Path visualization** showing movement trail
- **Minute-by-minute updates** to emergency contacts
- **Google Maps integration** for shareable links

### 3.4 Safety Score System

Gamified protection scoring (0-100 points):

| Feature | Points |
|---------|--------|
| Voice Detection Enabled | 20 |
| Shake Alert Enabled | 20 |
| Silent Panic Enabled | 20 |
| 2+ Emergency Contacts | 25 |
| Has Primary Contact | 15 |

**Score Levels:**
- 80-100: Excellent (Green)
- 60-79: Good (Blue)
- 40-59: Fair (Yellow)
- 0-39: Needs Improvement (Red)

### 3.5 Additional Safety Features

#### Fake Call
- Simulates incoming phone call
- Customizable caller name
- Realistic ringtone and vibration
- Helps escape uncomfortable situations

#### Safety Check-In
- Timed check-in reminders
- Auto-triggers SOS if check-in is missed
- Configurable intervals (15min to 2hrs)

#### Evidence Capture
- Photo capture with timestamp
- Video recording
- Audio recording
- Stored locally for evidence

#### Disguise Mode
- Transforms app into calculator interface
- Secret code to reveal real app
- Protects user if abuser checks phone

#### Trusted Contacts Management
- Add/edit/delete emergency contacts
- Set primary contact for auto-call
- Relationship labels
- Persistent storage

### 3.6 Resources Section

- **Women's Helplines** - India-specific emergency numbers
- **Safety Tips** - Personal safety guidelines
- **Legal Resources** - Rights and procedures
- **Support Organizations** - NGOs and support groups

---

## 4. Application Architecture

```
src/
├── components/
│   ├── ui/                    # shadcn/ui components
│   ├── AuthForm.tsx           # Login/Signup form
│   ├── DisguiseMode.tsx       # Calculator disguise
│   ├── EmergencyAlertBanner.tsx # Active SOS banner
│   ├── EmergencyContact.tsx   # Contact display
│   ├── EvidenceCapture.tsx    # Media recording
│   ├── FakeCall.tsx           # Fake call feature
│   ├── LiveTrackingMap.tsx    # Mapbox integration
│   ├── LocationSharing.tsx    # Manual location share
│   ├── Logo.tsx               # App branding
│   ├── NavLink.tsx            # Navigation
│   ├── SafetyCheckIn.tsx      # Timed check-ins
│   ├── SafetyScore.tsx        # Protection scoring
│   ├── SafetyTipsSection.tsx  # Safety guidelines
│   ├── ShakeDetector.tsx      # Accelerometer SOS
│   ├── SilentPanicMode.tsx    # Discrete SOS
│   ├── SOSButton.tsx          # Main SOS button
│   ├── SOSCountdown.tsx       # 5-sec countdown
│   ├── StatusCard.tsx         # Dashboard cards
│   ├── TrustedContacts.tsx    # Contact management
│   ├── VoiceDetector.tsx      # Speech recognition
│   └── WomenHelplines.tsx     # Emergency numbers
├── pages/
│   ├── Auth.tsx               # Authentication page
│   ├── Dashboard.tsx          # Main app dashboard
│   ├── Index.tsx              # Router handler
│   ├── Landing.tsx            # Public landing page
│   ├── NotFound.tsx           # 404 page
│   └── Resources.tsx          # Safety resources
├── services/
│   └── EmergencyService.ts    # Core emergency logic
├── hooks/
│   ├── use-mobile.tsx         # Mobile detection
│   └── use-toast.ts           # Toast notifications
└── lib/
    └── utils.ts               # Utility functions
```

---

## 5. Emergency Service API

### Core Methods

```typescript
class EmergencyService {
  // Get current GPS location
  getCurrentLocation(): Promise<{lat: number, lng: number} | null>
  
  // Generate shareable Google Maps URL
  generateLocationUrl(location): string
  
  // Auto-call emergency contact
  autoCall(contact: Contact): Promise<void>
  
  // Send SMS to all contacts
  sendEmergencySMS(contacts, location): Promise<void>
  
  // Share via WhatsApp
  shareLocationViaWhatsApp(contacts, location): Promise<void>
  
  // Start periodic location updates (every minute)
  startPeriodicLocationSharing(contacts, interval): void
  
  // Start periodic alert notifications
  startPeriodicAlerts(interval): void
  
  // Activate full emergency mode
  activateEmergency(contacts): Promise<void>
  
  // Deactivate emergency mode
  deactivateEmergency(): void
  
  // Check if emergency is active
  isActive(): boolean
  
  // Get current state
  getState(): EmergencyState
}
```

---

## 6. Data Storage

### Local Storage Keys

| Key | Purpose |
|-----|---------|
| `user` | Current user session |
| `emergency_contacts` | Saved emergency contacts |
| `emergency_location_updates` | Location history during emergency |
| `mapbox_token` | Mapbox API token |

---

## 7. Browser APIs Used

| API | Purpose |
|-----|---------|
| Geolocation API | GPS location tracking |
| Web Speech API | Voice recognition |
| DeviceMotion API | Shake detection |
| MediaDevices API | Camera/microphone access |
| Notifications API | Browser notifications |
| Web Share API | Native sharing |
| Clipboard API | Copy to clipboard |

---

## 8. Limitations & Requirements

### Browser Requirements
- Modern browser (Chrome, Edge, Safari, Firefox)
- HTTPS required for location and media APIs
- Microphone permission for voice detection
- Location permission for GPS tracking

### Current Limitations
1. **No native SMS sending** - Opens SMS app with pre-filled message
2. **No background operation** - App must be open for detection
3. **No direct phone access** - Uses tel: and sms: URL schemes
4. **Voice detection requires network** - For speech recognition

### Recommended for Full Functionality
- Convert to native app using Capacitor for:
  - Background operation
  - Direct SMS sending
  - True push notifications
  - Always-on detection

---

## 9. Security Considerations

- User data stored locally (no cloud sync by default)
- No sensitive data transmitted without user action
- Disguise mode for privacy protection
- No tracking of user location when emergency not active

---

## 10. Future Enhancements

1. **Cloud Backend** - Sync contacts and settings across devices
2. **Push Notifications** - Alert contacts even when app closed
3. **Native Mobile App** - Full device integration via Capacitor
4. **Community Features** - Connect with nearby verified users
5. **AI Enhancement** - Smarter threat detection
6. **Wearable Integration** - Smartwatch SOS trigger

---

## 11. Installation & Setup

### Web App (Current)
1. Visit the application URL
2. Create an account or sign in
3. Add emergency contacts
4. Enable desired safety features
5. Grant necessary permissions (location, microphone)

### Native App (Future - Capacitor)
1. Export to GitHub
2. Run `npm install`
3. Run `npx cap add ios` or `npx cap add android`
4. Run `npx cap sync`
5. Open in Xcode/Android Studio
6. Build and deploy

---

## 12. Contact & Support

**App Name:** Sthree Sakthi  
**Tagline:** Women's Safety  
**Version:** 1.0.0  

### Emergency Helplines (India)
- Women Helpline: **181**
- Police: **100**
- Emergency: **112**
- NCW Helpline: **7827-170-170**

---

*This document was auto-generated for the Sthree Sakthi Women's Safety Application.*
