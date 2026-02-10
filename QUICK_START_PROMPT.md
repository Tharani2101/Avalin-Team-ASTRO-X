# AVALIN – Quick Start Flutter Prompt
## Women's Health AI Predictor App (Based on Figma Design)

---

## 🎯 QUICK OVERVIEW
**Build a Flutter app matching the exact Figma design images provided.**

**Key Modules:** Login → Mode Selection → Dashboard (7 modes) → Features

**Tech:** Flutter + Dart + Firebase + Provider

---

## 🎨 EXACT COLOR PALETTE (FROM IMAGES)
```
Primary Pink/Magenta: #E91E8C (buttons, headers)
Light Pink: #FFD0E8 or #FFE5F0 (backgrounds)
Orange: #FF9500 (accents, pregnancy)
Purple Gradient: #9C27B0 to #7B1FA2 (AI section)
Dark Navy: #1A1A2E (AI analyzer background)
White: #FFFFFF
Gray Text: #888888
```

**Font:** Poppins (SemiBold headers, Regular body)

---

## 📱 SCREEN-BY-SCREEN DESIGN (FROM ATTACHED IMAGES)

### 1️⃣ SPLASH/WELCOME SCREEN (Image 1)
```
┌──────────────────────────┐
│                          │
│      [HEART LOGO ♥]      │
│                          │
│   Welcome to Avalin      │
│   Your personal AI-driven│
│   health predictor and   │
│   guide                  │
│                          │
│   [SIGN IN Button]       │
│   (Bright Pink, Bold)    │
│                          │
│   Create New Account     │
│   (Blue Text Link)       │
│                          │
│   By continuing you agree│
│   Terms | Privacy        │
└──────────────────────────┘
```

---

### 2️⃣ CREATE ACCOUNT SCREEN (If new user)
```
┌──────────────────────────┐
│ Create New Account       │
├──────────────────────────┤
│ [Name Input Field]       │
│ [Email Input Field]      │
│ [Password Input Field]   │
│ [Confirm Pass Field]     │
│                          │
│ [CREATE ACCOUNT Button]  │
│ (Bright Pink)            │
└──────────────────────────┘
```

---

### 3️⃣ MODE SELECTION (Image 2 - NEW REQUIREMENT)
```
┌──────────────────────────┐
│ How Would You Like       │
│ to Experience Avalin?    │
├──────────────────────────┤
│                          │
│ ┌──────────────────────┐ │
│ │ 🧠 AUTISTIC USER     │ │
│ │ Visual Guidance      │ │
│ │ Large Text & Icons   │ │
│ │ Easy Instructions    │ │
│ │ [SELECT ▶]           │ │
│ └──────────────────────┘ │
│                          │
│ ┌──────────────────────┐ │
│ │ 👤 NORMAL USER       │ │
│ │ Full Features        │ │
│ │ Advanced Analytics   │ │
│ │ [SELECT ▶]           │ │
│ └──────────────────────┘ │
│                          │
└──────────────────────────┘
```

---

### 4️⃣ MAIN DASHBOARD - NORMAL CARE (Image 3)
```
┌──────────────────────────────┐
│ ← Normal Care          ≡     │
├──────────────────────────────┤
│ [Pink Bar] Diet Fitness      │
│  Cycle Trend                 │
│  "Next: Feb 14" 🏷️ (pink)   │
│                              │
│  📈 [PINK CURVE GRAPH]       │
│  Day 2  Day 3  Day 4  Day 5  │
│                              │
│  ⚡ Cramps: 4/10             │
│  💧 Flow: [Blue slider]      │
│                              │
│ Height: 165 cm               │
│ Weight: 58 kg                │
│                              │
│ ┌──────────────────────────┐ │
│ │  ♥  📅  ⚡  🔔  👤   │ │
│ │ Bottom Navigation        │ │
│ └──────────────────────────┘ │
└──────────────────────────────┘
```

---

### 5️⃣ PCOD MANAGEMENT DASHBOARD (Image 4)
```
┌──────────────────────────────┐
│ ← PCOD Management      ≡     │
├──────────────────────────────┤
│                              │
│ ┌──────────────────────────┐ │
│ │ [PURPLE GRADIENT CARD]   │ │
│ │ Condition Status         │ │
│ │ 🟢 Improving ✓✓          │ │
│ │ "Your cycle gap has      │ │
│ │  reduced by 4 days!"     │ │
│ └──────────────────────────┘ │
│                              │
│ [📋 Wellness Features]       │
│ [📤 Upload Reports]          │
│                              │
│ Weight & Severity            │
│ [Blue slider: Feb-Mar-Apr]   │
│ [Red slider: Feb-Mar-Apr]    │
│                              │
│ ┌──────────────────────────┐ │
│ │  ♥  📅  ⚡  🔔  👤   │ │
│ └──────────────────────────┘ │
└──────────────────────────────┘
```

---

### 6️⃣ TODAY CHECK-IN (Image 5)
```
┌──────────────────────────────┐
│ ← TODAY               ≡      │
├──────────────────────────────┤
│ 🙂 Hi Jane!                  │
│ Let's check in.              │
│                              │
│ YOUR FLOW                    │
│ [🟤 🟤 💧 💧 💧 💧 💧 💧 💧] │
│  NONE  LIGHT MEDIUM  HEAVY  │
│                              │
│ YOUR PAIN                    │
│ [😊 😌 😐 😕 😣 😩 😫 😫 😫 😫] │
│  1  2  3  4  5  6  7  8  9  10
│ [TAP TO LOG PAIN LEVEL]      │
│                              │
│ ┌──────────────────────────┐ │
│ │  ♥  📅  ⚡  🔔  👤   │ │
│ └──────────────────────────┘ │
└──────────────────────────────┘
```

---

### 7️⃣ PREGNANCY PLAN (Image 6)
```
┌──────────────────────────────┐
│ ← Pregnancy Plan       ≡     │
├──────────────────────────────┤
│ TEMPERATURE TRACKING         │
│ FOR OVULATION                │
│ [ORANGE CURVE GRAPH]         │
│                              │
│ AI PERSONALIZED TIPS         │
│ 🧠 "Nutrition for Low        │
│    Fertility: Increase        │
│    Zinc & Vitamin D..."      │
│                              │
│ Need Expert Advice?          │
│ 💬 [Chatbot]                 │
│ 🎥 [Consult Doctor]          │
│                              │
│ ┌──────────────────────────┐ │
│ │  ♥  📅  ⚡  🔔  👤   │ │
│ └──────────────────────────┘ │
└──────────────────────────────┘
```

---

### 8️⃣ PREGNANCY JOURNEY (Image 7)
```
┌──────────────────────────────┐
│ ← Pregnancy Journey   ☎️     │
├──────────────────────────────┤
│ [PINK BG SECTION]            │
│ 🎤 Contact Dr. Sarah Now     │
│ [RED Button]                 │
│                              │
│ ⏯️ Pregnancy-Safe Yoga       │
│ [Yoga video thumbnail]       │
│ "Pelvic Floor Relaxation"    │
│ 12 min • Moderate            │
│                              │
│ UPCOMING TASKS               │
│ 📅 Anomaly Scan              │
│    Feb 20, 10:30 AM          │
│    City Hospital              │
│                              │
│ ┌──────────────────────────┐ │
│ │  ♥  📅  ⚡  🔔  👤   │ │
│ └──────────────────────────┘ │
└──────────────────────────────┘

Second View:
┌──────────────────────────────┐
│ ← Pregnancy Journey   ☎️     │
├──────────────────────────────┤
│ [BABY ICON] 🤰               │
│          WEEK 24             │
│ Second Trimester             │
│ "Your baby is size of        │
│  Ear of Corn 🌽"             │
│                              │
│ ⚖️ WEIGHT                    │
│    62.5 kg (↑2.4 kg)         │
│                              │
│ 👣 KICKS                     │
│    12 today ⭐                │
│                              │
│ 🚨 EMERGENCY SUPPORT         │
│ [RED Button]                 │
│ "Immediate access to doctor" │
│                              │
│ ┌──────────────────────────┐ │
│ │  ♥  📅  ⚡  🔔  👤   │ │
│ └──────────────────────────┘ │
└──────────────────────────────┘
```

---

### 9️⃣ AI ANALYZER (Image 8)
```
Left View:
┌──────────────────────────────┐
│ ← AI Analyzer          ≡     │ (Dark Navy BG)
├──────────────────────────────┤
│ Predictive Insights          │
│                              │
│ 🟠 Abnormality Detected      │
│ "Early signs of hormone      │
│ spike detected. Reduce       │
│ salt intake & track next     │
│ 48 hours."                   │
│                              │
│ 🟢 Stability Confirmed       │
│ "Your metabolic rate is      │
│ stabilizing. New diet        │
│ plan is working!"            │
│                              │
│ Cycle Variation Trend        │
│ [PURPLE BAR CHART]           │
│ Jul Aug Sep Oct Nov Dec Jan  │
│                              │
│ ┌──────────────────────────┐ │
│ │  ♥  📅  ⚡  🔔  👤   │ │
│ └──────────────────────────┘ │
└──────────────────────────────┘

Right View (HEALTH SCORE):
┌──────────────────────────────┐
│ ← AI Analyzer          ≡     │ (Dark Navy BG)
├──────────────────────────────┤
│                              │
│ ┌──────────────────────────┐ │
│ │ [PURPLE GRADIENT CARD]   │ │
│ │ HEALTH SCORE             │ │
│ │ 84/100                   │ │
│ │ "Your health is in       │ │
│ │ top 15% of users! 👏"    │ │
│ └──────────────────────────┘ │
│                              │
│ Hormonal Balance             │
│ [PURPLE RADAR/PENTAGON]      │
│ • Cycle Regulation: 85% ✓    │
│ • Stress Level: 40%          │
│ • Exercise: 60% ✓            │
│ • Nutrition: 75% ✓           │
│ • Sleep: 50% (Improvable)    │
│                              │
│ ┌──────────────────────────┐ │
│ │  ♥  📅  ⚡  🔔  👤   │ │
│ └──────────────────────────┘ │
└──────────────────────────────┘
```

---

## 🧩 CORE MODULES TO BUILD

### Module 1: AUTHENTICATION
- Sign In Screen
- Create Account Screen
- Firebase Auth integration

### Module 2: MODE SELECTION
- User picks "Autistic" or "Normal"
- Store preference locally
- Pass through app state

### Module 3: NORMAL CARE DASHBOARD
- Cycle Trend Graph (pink curve)
- Cramps (1-10 slider)
- Flow (1-10 slider with emoji)
- Height & Weight display
- Period date prediction

### Module 4: PCOD MANAGEMENT
- Purple gradient "Condition Status" card
- Wellness Features + Upload Reports
- Weight & Severity graphs (blue & red sliders)

### Module 5: TODAY CHECK-IN
- Flow selector (NONE, LIGHT, MEDIUM, HEAVY)
- Pain level (1-10 emoji faces)
- Store daily logs

### Module 6: PREGNANCY PLAN
- Temperature tracking graph (orange curve)
- AI personalized tips card (blue)
- Chatbot + Doctor consultation buttons

### Module 7: PREGNANCY JOURNEY
- Contact Doctor button (red)
- Yoga video recommendations
- Upcoming tasks/appointments
- Emergency support button
- Trimester tracking with baby size

### Module 8: AI ANALYZER
- Dark navy background
- Predictive insights cards (orange, green alerts)
- Health score card (purple gradient)
- Hormonal balance radar chart
- Cycle variation bar chart

### Module 9: DOCTOR CONSULTATION
- Doctor list with fees + ratings
- Book appointment modal
- Payment mock (GPay/PhonePay)
- Audio/Video call interface

### Module 10: CHATBOT
- Multilingual support (English, Hindi, Tamil, Bengali, Marathi)
- Voice input/output buttons (🎤)
- Language selector dropdown

### Module 11: CYCLE CALENDAR
- Monthly calendar with period dates marked
- Fertile window shown
- Visual legend

---

## 🎬 APP FLOW

```
1. Splash Screen (2 sec) 
           ↓
2. Welcome/Sign In Screen
           ↓
3. Create Account (if new)
           ↓
4. MODE SELECTION (Autistic vs Normal) ⭐ NEW
           ↓
5. Main Dashboard (shows 7 buttons below)
   - Normal Care
   - PCOD Management
   - Autistic Mode
   - Pregnancy Plan
   - Pregnant
   - AI Analyzer
   - Doctor

6. Each module opens respective dashboard
   + All have period calendar
   + All have doctor + chatbot access
   + All have notifications
```

---

## 📦 MINIMAL PUBSPEC.YAML

```yaml
dependencies:
  flutter: sdk: flutter
  provider: ^6.0.0
  firebase_core: ^2.0.0
  firebase_auth: ^4.0.0
  cloud_firestore: ^4.0.0
  image_picker: ^1.0.0
  fl_chart: ^0.62.0
  table_calendar: ^3.0.0
  youtube_player_flutter: ^8.1.0
  intl: ^0.18.0
  google_fonts: ^4.0.0
  flutter_local_notifications: ^14.0.0
  shared_preferences: ^2.0.0
  http: ^1.1.0
```

---

## 🎨 QUICK DESIGN RULES

1. **Colors:** Use exact hex codes from images
2. **fonts:** Poppins SemiBold (headers), Poppins Regular (body)
3. **Cards:** Border radius 16px, soft shadow
4. **Buttons:** Full width, min height 48px, pink with white text
5. **Icons:** Material Design or custom SVGs
6. **Charts:** Use fl_chart with pink/orange/purple colors
7. **Bottom Nav:** Always visible, 5 items (♥ 📅 ⚡ 🔔 👤)
8. **Responsive:** Max width 600px for web, full-width mobile

---

## 🚀 CODE STRUCTURE

```
lib/
├── main.dart
├── config/
│   ├── colors.dart
│   ├── fonts.dart
│   └── routes.dart
├── screens/
│   ├── splash_screen.dart
│   ├── welcome_screen.dart
│   ├── mode_selection_screen.dart
│   ├── normal_dashboard.dart
│   ├── pcod_dashboard.dart
│   ├── today_checkin.dart
│   ├── pregnancy_plan.dart
│   ├── pregnancy_journey.dart
│   ├── ai_analyzer.dart
│   └── doctor_consultation.dart
├── widgets/
│   ├── custom_bottom_nav.dart
│   ├── cycle_graph.dart
│   ├── flow_selector.dart
│   ├── pain_selector.dart
│   ├── doctor_card.dart
│   └── chatbot_widget.dart
├── services/
│   ├── auth_service.dart
│   ├── database_service.dart
│   ├── ai_service.dart
│   └── notification_service.dart
└── models/
    ├── user_model.dart
    ├── health_data_model.dart
    └── doctor_model.dart
```

---

## 💬 FOR COPILOT

**Use this prompt with Copilot:**

> "Generate a complete Flutter app for Avalin women's health app. Match the exact design from the provided images. Follow this structure:
> 
> 1. Splash screen → Welcome screen → Mode selection (Normal/Autistic)
> 2. Auth (Sign In + Create Account)
> 3. Main dashboard with 7 modules below
> 4. Each module has: cycle calendar + doctor access + chatbot + notifications
> 5. Use exact colors from images (pink #E91E8C, orange #FF9500, purple #9C27B0)
> 6. Font: Poppins (SemiBold headers, Regular body)
> 7. Charts: fl_chart with pink/orange colors
> 8. Bottom navigation: ♥ 📅 ⚡ 🔔 👤
> 9. Firebase Auth + Firestore
> 10. All screens responsive and match images exactly"

---

**Figma Image Details Used:**
- Image 1: Welcome/Sign In screen
- Image 2: Mode Selection (Autistic vs Normal) 
- Image 3: Normal Care dashboard
- Image 4: PCOD Management
- Image 5: Today Check-in
- Image 6: Pregnancy Plan
- Image 7: Pregnancy Journey
- Image 8: AI Analyzer (dark navy with health score)

---

**END OF QUICK START PROMPT**
