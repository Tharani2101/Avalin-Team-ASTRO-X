# AVALIN – Women's Health AI Predictor App – Complete Flutter Code Generation Prompt

## 🎯 PROJECT OVERVIEW

**App Name:** Avalin
**Tagline:** "Your personal AI-driven health predictor and guide"
**Platform:** Flutter (iOS, Android, Web, Windows, macOS, Linux)
**Language:** Dart
**Target Users:** Women (Normal & Autistic)
**Purpose:** AI-powered women's health prediction, period tracking, diet planning, doctor consultation, and personalized wellness recommendations

---

## 🎨 DESIGN SPECIFICATIONS (STRICT ADHERENCE)

### Color Palette
- **Primary Pink/Magenta:** #FF1493 or #E91E8C (buttons, CTA, accents)
- **Secondary Accent:** #FF6B9D (softer pink)
- **Orange Accent:** #FF9500 (energy, pregnancy planning)
- **Purple Accent:** #9C27B0 (AI, analytics)
- **Light Gray BG:** #F5F5F7 or #FAFAFA (card backgrounds)
- **Dark Text:** #1A1A1A or #000000
- **Light Text:** #666666 or #888888
- **White:** #FFFFFF (primary background)

### Typography
- **App Name Font:** Bold, Modern (Poppins Bold or Raleway Bold)
- **Heading:** Poppins SemiBold (600) – Size 18-24px
- **Body Text:** Poppins Regular (400) – Size 14-16px
- **Small Text:** Poppins Light (300) – Size 12-14px

### Visual Elements
- **Border Radius:** 16-20px for cards, 8-12px for buttons
- **Spacing:** 16px, 12px, 8px padding/margin
- **Icons:** Rounded, friendly, colorful
- **Shadows:** Soft shadows (elevation 2-4)
- **Illustrations:** Friendly, minimal, accessible

---

## 🔁 COMPLETE APP FLOW

### 1. SPLASH SCREEN (2 seconds)
```
┌─────────────────┐
│  [APP LOGO]     │
│  AVALIN         │
│  (Animation)    │
└─────────────────┘
```
- Display logo with fade-in animation
- Auto-navigate to Mode Selection after 2 seconds

---

### 2. MODE SELECTION SCREEN (NEW – BEFORE LOGIN)

**MANDATORY UPDATE:** Users choose accessibility mode BEFORE login

```
┌──────────────────────────┐
│  Welcome to Avalin       │
│  Choose Your Mode        │
│                          │
│  [🧠 AUTISTIC USER 🧠]   │
│   Visual Guidance        │
│   Easy Instructions      │
│                          │
│  [👤 NORMAL USER 👤]     │
│   Full Features          │
│   Advanced Analytics    │
└──────────────────────────┘
```

**Storage:** Save selection in SharedPreferences + localStorage
**Logic:** Pass `userMode` (normal/autistic) through entire app state

---

### 3. AUTHENTICATION MODULE (SEPARATE MODULAR STRUCTURE)

#### 3.1 SIGN IN SCREEN
```
┌──────────────────────┐
│  Sign In             │
│                      │
│  [Email Input]       │
│  [Password Input]    │
│  [✓ Remember Me]     │
│                      │
│  [SIGN IN Button]    │
│  Create New Account  │
│                      │
│  T&C | Privacy       │
└──────────────────────┘
```

#### 3.2 CREATE ACCOUNT SCREEN
```
┌──────────────────────┐
│  Create Account      │
│                      │
│  [Name Input]        │
│  [Email Input]       │
│  [Password Input]    │
│  [Confirm Pass]      │
│  [Phone Input]       │
│                      │
│  [CREATE Button]     │
└──────────────────────┘
```

**Auth Logic:**
- Use Firebase Authentication
- Store `userId`, `userMode`, `email` in Firestore
- Implement auto-re-sign-in
- Show splash if already logged in → skip auth → go to dashboard

---

### 4. MAIN DASHBOARD STRUCTURE

All dashboards follow this MANDATORY structure:

```
┌────────────────────────────┐
│ ← [Dashboard Name]  [≡]    │
├────────────────────────────┤
│                            │
│     [MAIN CONTENT HERE]    │
│                            │
│                            │
├────────────────────────────┤
│ ♥ 📅 ⚡ 🔔 👤 [Features]    │
│ (Bottom Navigation Bar)    │
└────────────────────────────┘
```

**Bottom Navigation (All Dashboards):**
1. **♥ Favorites** – Saved items
2. **📅 Period Tracker** – Calendar + cycle info
3. **⚡ All Features** – Grid/list of available modules
4. **🔔 Notifications** – Alerts & reminders
5. **👤 Profile** – User settings

**Mandatory Features Bar (Below Main Content):**
Every dashboard has clickable feature tiles below:
- 🏥 Doctor Consultation
- 💬 Chatbot (Multilingual + Voice)
- 📺 Videos (YouTube)
- 📊 Analytics

---

## 📱 MODULE-BY-MODULE IMPLEMENTATION

---

## 🌍 NORMAL MODE (DEFAULT USER)

### MODULE 1: USER PROFILE COLLECTION

**Screen 1: Personal Information**
```
┌──────────────────────────┐
│ Tell Us About You        │
├──────────────────────────┤
│ [Name Input]             │
│ [Age Input: 18-65]       │
│ [Height: ___ cm]         │
│ [Weight: ___ kg]         │
│ [Next →]                 │
└──────────────────────────┘
```

**Screen 2: Lifestyle & Work**
```
┌──────────────────────────┐
│ Lifestyle & Work         │
├──────────────────────────┤
│ Activity Level:          │
│ ◯ Sedentary              │
│ ◯ Moderate               │
│ ◯ Active                 │
│                          │
│ Workplace Temperature:   │
│ ◯ Hot   ◯ Cold  ◯ Mixed  │
│ [Next →]                 │
└──────────────────────────┘
```

**Screen 3: Medical History**
```
┌──────────────────────────┐
│ Medical History          │
├──────────────────────────┤
│ ☐ Diabetes               │
│ ☐ Hypertension           │
│ ☐ PCOD/PCOS              │
│ ☐ Thyroid Issues         │
│ ☐ Other: [___________]   │
│ [Next →]                 │
└──────────────────────────┘
```

---

### MODULE 2: MENSTRUAL DATA COLLECTION

```
┌──────────────────────────┐
│ Your Cycle               │
├──────────────────────────┤
│ Last Period Date:        │
│ [DATE PICKER]            │
│                          │
│ Average Cycle Length:    │
│ [SLIDER: 21-35 days]     │
│                          │
│ [Calculate & Analyze →]  │
└──────────────────────────┘
```

**Logic:**
- Use `DateTime` for period date
- Calculate next period = lastDate + cycleLengthDays
- Flag abnormalities (irregular cycles)

---

### MODULE 3: NORMAL MODE DASHBOARD

#### MAIN DISPLAY
```
┌─────────────────────────────┐
│ ← Normal Care        ≡      │
├─────────────────────────────┤
│                             │
│ 🟣 CYCLE TREND              │
│ [Graph: Pink line chart]    │
│ Next: Feb 14 🏷️             │
│                             │
│ ⚡ CRAMPS: 4/10             │
│ ⚡ FLOW: 🩸 Medium           │
│                             │
│ 📊 Height: 165 cm           │
│ 📊 Weight: 58 kg            │
│                             │
│ 🍽️ DIET PLAN                │
│ [Pie Chart - Macros]        │
│                             │
├─────────────────────────────┤
│ ♥ 📅 ⚡ 🔔 👤              │
└─────────────────────────────┘
```

---

### FEATURE 1: AI NEXT PERIOD PREDICTION

**Display:**
```
┌──────────────────────────┐
│ AI CYCLE ANALYSIS        │
├──────────────────────────┤
│ Last Period: Jan 16      │
│ Cycle Length: 28 days    │
│ Regular: ✓               │
│                          │
│ 📅 NEXT PERIOD:          │
│ Feb 13, 2026             │
│ (2 days away)            │
│                          │
│ Confidence: 94%          │
└──────────────────────────┘
```

---

### FEATURE 2: DIET PLAN (UPDATED – FOOD UPLOAD)

**Main Screen:**
```
┌────────────────────────────┐
│ 🍽️ Diet Plan              │
├────────────────────────────┤
│ [📸 UPLOAD FOOD IMAGE]     │
│ (Camera / Gallery)         │
│                            │
│ Calories Consumed: 520 kcal│
│ Recommended Daily: 2000    │
│ Remaining: 1480 kcal ✓     │
│                            │
│ 📊 MACROS (Pie Chart)      │
│ Protein: 35%  🟢           │
│ Carbs: 45%    🟡           │
│ Fats: 20%     🔴           │
│                            │
│ 📈 DAILY TRACKER (Bar)     │
│ [Bar chart: 7 days]        │
│                            │
│ 💡 AI SUGGESTIONS          │
│ • Add more water           │
│ • Increase protein intake  │
│                            │
│ ➕ [ADD FOOD]              │
└────────────────────────────┘
```

**Upload & AI Analysis Logic:**
```dart
1. User taps [📸 UPLOAD FOOD IMAGE]
2. Image picker opens
3. Send image to AI service (mock: food-api.ai)
4. Get response: { food_name, calories, macros }
5. Update daily calorie tracker
6. Show chart updates
7. Generate AI suggestion based on goals
```

**Example API Mock:**
```dart
Future<FoodAnalysis> analyzeFoodImage(File imageFile) async {
  // In production: Send to Google Vision AI or food-detection service
  // Mock response:
  return FoodAnalysis(
    foodName: 'Chicken Biryani',
    calories: 520,
    protein: 35,
    carbs: 45,
    fats: 20,
  );
}
```

---

### FEATURE 3: CYCLE TRACKING CALENDAR

```
┌──────────────────────────┐
│ 📅 Cycle Calendar       │
├──────────────────────────┤
│ Feb 2026                │
│ Su Mo Tu We Th Fr Sa    │
│ 1  2  3  4  5  6  7    │
│ 8  9  10 11 12 13 14   │
│ [●] = Menstruation     │
│ [◐] = Fertile Window   │
│ [○] = Normal Days      │
│                         │
│ Legend:                 │
│ 🔴 Period (Feb 13-18)  │
│ 🟠 Fertile (Feb 24-27) │
│ ⚪ Regular             │
└──────────────────────────┘
```

---

### FEATURE 4: FLOW TRACKING (1–10 SCALE + EMOJI)

```
┌────────────────────────────┐
│ YOUR FLOW TODAY            │
├────────────────────────────┤
│ How is your flow today?    │
│                            │
│ 🟤 🟤 🟤 🟤 💧 💧 💧 💧 💧 💧│
│ 1  2  3  4  5  6  7  8  9  10
│                            │
│ [Selected: 7 - HEAVY]      │
│ [TAP TO CONFIRM]           │
│                            │
│ ⚠️ Alert: If flow > 7 for  │
│ > 6 days, consult doctor   │
└────────────────────────────┘
```

**Abnormality Detection:**
```dart
if (flowLevels.where((f) => f > 7).length > 6) {
  showAlert("Your flow seems heavy. Please consult a doctor.");
}
```

---

### FEATURE 5: CRAMP LEVEL TRACKING (1–10 EMOJI)

```
┌────────────────────────────┐
│ CRAMP LEVEL TODAY          │
├────────────────────────────┤
│ How are your cramps?       │
│                            │
│ 😊 😌 😐 😕 😣 😩 😫 😫 😫 😫
│ 1  2  3  4  5  6  7  8  9  10
│                            │
│ [Selected: 4 - MILD]       │
│ [TAP TO CONFIRM]           │
└────────────────────────────┘
```

---

### FEATURE 6: EXERCISE & YOGA

```
┌────────────────────────────┐
│ 🏃 Exercise & Yoga        │
├────────────────────────────┤
│ ✓ Daily Reminder Enabled   │
│ Set Time: [08:00 AM] ⏰    │
│                            │
│ 📺 VIDEOS                  │
│ • Stretching (5 min)       │
│ • Yoga for Periods (10m)   │
│ • Walking (20 min)         │
│ • Pilates (15 min)         │
│                            │
│ [TAP TO WATCH ON YOUTUBE]  │
│                            │
│ 📊 This Week:              │
│ Mon: ✓ 30 min              │
│ Tue: ✗ 0 min               │
│ Wed: ✓ 45 min              │
│ Thu: ✓ 20 min              │
│ Fri: ✗ 0 min               │
│ Sat: ✓ 60 min              │
│ Sun: ✓ 15 min              │
└────────────────────────────┘
```

**Notification Logic:**
```dart
scheduleExerciseReminder(time: '08:00 AM', message: 'Time to exercise! 💪');
```

---

### FEATURE 7: WEIGHT LOSS TRACKING

```
┌────────────────────────────┐
│ 📊 Weight Tracking        │
├────────────────────────────┤
│ Current: 58 kg             │
│ Target: 52 kg              │
│ Progress: 6/10 kg ✓        │
│                            │
│ 📈 WEIGHT GRAPH            │
│ [Line Chart: 3 months]     │
│                            │
│ 💡 AI RECOMMENDATIONS      │
│ • Protein: 1.2g × weight   │
│ • Calories: 1800 kcal/day  │
│ • Cardio: 30 min, 5x/week  │
│ • Water: 3L daily          │
│                            │
│ ➕ [LOG NEW WEIGHT]        │
└────────────────────────────┘
```

---

### FEATURE 8: ABNORMAL CYCLE DETECTION & ALERT

**Alert Logic:**
```dart
bool isAbnormal(lastPeriod, cycleLengths) {
  // Abnormal if:
  // 1. Cycle < 21 days or > 35 days
  // 2. Bleeding > 7 days
  // 3. No period for > 90 days
  // 4. Extreme pain (cramps > 8/10)
  
  if (cycleLengths.last < 21 || cycleLengths.last > 35) {
    return true;
  }
  return false;
}

if (isAbnormal) {
  showAlert(
    title: "⚠️ Abnormal Cycle Detected",
    message: "Please consult a doctor.",
    action: "Contact Doctor"
  );
}
```

---

### FEATURE 9: PAD REMINDER (3 DAYS BEFORE PERIOD)

```
┌────────────────────────────┐
│ 🧴 Pad Reminder            │
├────────────────────────────┤
│                            │
│ ⏰ Your period starts in    │
│    3 DAYS (Feb 13)        │
│                            │
│ 📌 Don't forget pads!      │
│                            │
│ [✓ DISMISS]  [SET ALERT]   │
└────────────────────────────┘
```

**Notification Trigger:**
```dart
if (daysUntilPeriod == 3) {
  sendNotification(
    title: "🧴 Period Coming Soon!",
    body: "Don't forget to get pads. Period starts in 3 days.",
    importance: NotificationImportance.high,
  );
}
```

---

### FEATURE 10: CHATBOT (MULTILINGUAL + VOICE)

```
┌────────────────────────────┐
│ 💬 Chat Assistant         │
├────────────────────────────┤
│                            │
│ Assistant: Hi! I'm here    │
│ to help. What's your      │
│ question?                  │
│                            │
│ [User]: Do I have PCOD?   │
│                            │
│ Assistant: Based on your  │
│ symptoms, PCOD is         │
│ possible. Please consult  │
│ a doctor. [Doctor👇]     │
│                            │
│ [Input Field...]           │
│ 🎤 [Speak] 🔤 [Type]     │
│                            │
│ 🌍 Language:               │
│ [English ▼] (dropdown)     │
└────────────────────────────┘
```

**Features:**
- Text + voice input (speech-to-text)
- Text + voice output (text-to-speech)
- 10+ language support (Hindi, Tamil, Bengali, etc.)
- Mock AI responses (expand for production)

---

### FEATURE 11: DOCTOR CONSULTATION

```
┌────────────────────────────┐
│ 🏥 Doctor Consultation    │
├────────────────────────────┤
│ Available Doctors:         │
│                            │
│ 👩‍⚕️ Dr. Sarah              │
│ MBBS, Gynecologist         │
│ Apollo Hospital            │
│ ₹500/consultation          │
│ ⭐ 4.8 (250 reviews)       │
│ 📞 Audio | 📹 Video        │
│ [BOOK APPOINTMENT]         │
│                            │
│ 👩‍⚕️ Dr. Priya              │
│ MBBS, DGO                  │
│ Fortis Hospital            │
│ ₹700/consultation          │
│ ⭐ 4.9 (180 reviews)       │
│ 📞 Audio | 📹 Video        │
│ [BOOK APPOINTMENT]         │
│                            │
│ ➕ [VIEW MORE DOCTORS]     │
└────────────────────────────┘
```

**Doctor Profile Modal:**
```
┌────────────────────────────┐
│ Dr. Sarah Patel            │
├────────────────────────────┤
│ [Profile Photo]            │
│                            │
│ Qualifications:            │
│ • MBBS (Delhi Univ.)       │
│ • MD Gynecology            │
│ • DGO Fellowship           │
│                            │
│ Hospital: Apollo Hospital  │
│ Experience: 12 years       │
│ Languages: EN, Hindi       │
│ Consultation Fee: ₹500     │
│                            │
│ Reviews: ⭐⭐⭐⭐⭐ 4.8   │
│ "Very helpful and kind"    │
│                            │
│ 📞 [AUDIO CALL]            │
│ 📹 [VIDEO CALL]            │
│ 💬 [CHAT]                  │
│                            │
│ Payment: 🚀 GPay | 📱 PhonePay
└────────────────────────────┘
```

**Booking Flow:**
1. Select doctor
2. Confirm consultation fee
3. Select consultation mode (audio/video)
4. Make payment (GPay/PhonePay mock)
5. Join call at scheduled time
6. End call → save medical record

---

---

## 🧬 PCOD MODE (POLYCYSTIC OVARY DISORDER)

**Includes ALL Normal features + PCOD-specific:**

### ADDITIONAL SCREENS

#### 1. MEDICAL REPORTS UPLOAD
```
┌────────────────────────────┐
│ 📋 Upload Medical Reports │
├────────────────────────────┤
│                            │
│ 📄 Ultrasound Report      │
│ ☐ Uploaded | [UPLOAD]      │
│                            │
│ 🧬 Blood Test Report       │
│ ☐ Uploaded | [UPLOAD]      │
│                            │
│ 🩺 Doctor's Diagnosis      │
│ ☐ Uploaded | [UPLOAD]      │
│                            │
│ 📸 [Camera] [Gallery]      │
│                            │
│ ✓ All PDFs/Images accepted │
└────────────────────────────┘
```

---

#### 2. SUPPLEMENTS & MEDICINE TRACKING
```
┌────────────────────────────┐
│ 💊 Daily Supplements      │
├────────────────────────────┤
│ ✓ Inositol                │
│   2g • With Breakfast      │
│   [Took Today]             │
│                            │
│ ✓ Omega-3                 │
│   1000mg • With Lunch      │
│   [Took Today]             │
│                            │
│ ✗ Metformin               │
│   500mg • With Dinner      │
│   [PENDING - Mark Done]    │
│                            │
│ ⚠️ Reminder: Take Metformin│
│    at 7 PM                 │
│                            │
│ ➕ [ADD NEW SUPPLEMENT]    │
└────────────────────────────┘
```

---

#### 3. MONTHLY PROGRESS TRACKING
```
┌────────────────────────────┐
│ 📊 Monthly Progress       │
├────────────────────────────┤
│ Month: FEB 2026            │
│                            │
│ Weight: 58 kg (↓ 2 kg) ✓   │
│ Cycle Gap: 28 days (∆ -5d) │
│ Supplement Adherence: 92%  │
│                            │
│ Condition Status:          │
│ ◉ IMPROVING ✓              │
│ "Your cycle gap has        │
│ reduced by 5 days! Great   │
│ job on supplements!"       │
│                            │
│ 📈 Weight Graph            │
│ [Line chart: Weight trend] │
│                            │
│ 📈 Cycle Gap Graph         │
│ [Bar chart: Monthly]       │
│                            │
│ 🎯 Next Month Goals        │
│ • Weight: 56 kg            │
│ • Adherence: 95%           │
│ • Exercise: 5 days/week    │
└────────────────────────────┘
```

---

#### 4. OBESITY DETECTION & DIET PLAN
```
┌────────────────────────────┐
│ ⚠️ Obesity Alert          │
├────────────────────────────┤
│                            │
│ BMI: 26.5 (Overweight)     │
│                            │
│ AI RECOMMENDATION:         │
│ "Based on your BMI and     │
│ PCOD, personalized diet +  │
│ workout plan needed."       │
│                            │
│ 🍽️ Suggested Diet Plan     │
│ • Calories: 1800 kcal/day  │
│ • Protein: 100g (high)     │
│ • Carbs: Low GI only       │
│ • Fats: 50g (healthy)      │
│                            │
│ 🏃 Workout Blueprint       │
│ • Cardio: 30 min, 4x/week  │
│ • Strength: 20 min, 3x/wk  │
│ • Yoga: Daily              │
│                            │
│ 💡 Tips:                   │
│ • Avoid refined sugars     │
│ • Increase fiber intake    │
│ • Walk after meals         │
│                            │
│ [✓ ACCEPT PLAN]            │
└────────────────────────────┘
```

---

## 🧠 AUTISTIC MODE (VISUAL-FIRST INTERFACE)

**Key Changes from Normal:**
- **Larger fonts**
- **Bright, happy colors**
- **Emoji-based indicators**
- **Simplified language**
- **Large tap targets** (buttons ≥ 48x48 dp)
- **No complex charts** (replace with pictorial only)
- **Clear step-by-step instructions**
- **High contrast**

### AUTISTIC DASHBOARD
```
┌────────────────────────────┐
│  ← Your Health Today  ≡    │
├────────────────────────────┤
│                            │
│ HI JANE! 😊                │
│ Let's check in.            │
│                            │
│ YOUR FLOW                  │
│ 🟤 🟤 💧 💧 💧 💧 💧 💧 💧│
│ Tap to select (1-10)       │
│ [Selected: 7 - HEAVY] ✓    │
│                            │
│ YOUR PAIN                  │
│ 😊 😌 😐 😕 😣 😩 😫 😫 😫 😫
│ Tap to select (1-10)       │
│ [Selected: 4 - MILD] ✓     │
│                            │
│ 🧴 PAD RECOMMENDATION      │
│ Based on your flow:        │
│ "Use HEAVY ABSORPTION"     │
│ 👉 [See Pad Options]       │
│                            │
│ 📅 Next Period             │
│ [Calendar visualization]   │
│ Feb 13 🔴 (3 days away)   │
│                            │
│ ⏰ DOCTOR REMINDER         │
│ Next checkup: Feb 20      │
│ 👉 [Set Reminder]          │
│                            │
├────────────────────────────┤
│ ♥ 📅 ⚡ 🔔 👤              │
└────────────────────────────┘
```

### AUTISTIC-FRIENDLY FEATURES
1. **No complex graphs** → Replace with emoji scales + pictorial only
2. **Large buttons** → Min 48x48 dp
3. **Clear titles** → 12-14px minimum
4. **Visual feedback** → Animations, color changes, sounds
5. **Voice support** → All text has audio version
6. **Predictable layout** → Consistent screen structure
7. **Doctor alerts enabled by default** → Auto-schedule checkups

---

## 🤰 PREGNANCY PLAN MODE

### FERTILE WINDOW PREDICTION
```
┌────────────────────────────┐
│ 🍼 Pregnancy Plan         │
│ Fertile Window Predictor   │
├────────────────────────────┤
│                            │
│ INPUT DATA:                │
│ Last Cycle: Jan 16, 2026   │
│ Cycle Length: 28 days      │
│ Regularity: Regular ✓      │
│ Basal Temp: 36.4°C         │
│                            │
│ 🎯 FERTILE WINDOW:         │
│ Feb 24 - Feb 27, 2026      │
│ Success Rate: 95%          │
│                            │
│ [UPDATE BASAL TEMP] →      │
│ [📈 TEMP GRAPH]            │
│                            │
│ 💡 TIPS:                   │
│ • Best day: Feb 25         │
│ • Track BBT daily          │
│ • Monitor cervical mucus   │
│ • Stay hydrated            │
│                            │
│ 📅 [VISUAL CALENDAR]       │
│ Green = Fertile Days       │
│ Yellow = Possible          │
│ Blue = Low Fertility       │
└────────────────────────────┘
```

---

### BASAL BODY TEMPERATURE TRACKING
```
┌────────────────────────────┐
│ 🌡️ Basal Body Temp        │
├────────────────────────────┤
│ Today: [36.4°C] [Save]     │
│                            │
│ 📈 TEMPERATURE GRAPH       │
│ [Line chart showing temp]  │
│ Y-axis: 36.0 - 37.2°C      │
│ X-axis: 28-day cycle       │
│                            │
│ Pattern:                   │
│ Pre-ovulation: 36.2-36.4   │
│ Ovulation dip, then rise   │
│ Post-ovulation: 36.8-37.0  │
│                            │
│ 💡 Rise detected = Ovulation
│    happened!                │
│                            │
│ [✓ RECORD TEMPERATURE]     │
└────────────────────────────┘
```

---

### PREGNANCY PLAN FEATURES
```
┌────────────────────────────┐
│ 🤰 Pregnancy Plan         │
├────────────────────────────┤
│                            │
│ 🌡️ Temperature Tracking    │
│ 💊 Supplements (Folic Acid)│
│ 🧘 Stress-Relief Yoga      │
│ 🥗 Fertility Nutrition     │
│ 📊 Symptom Tracking        │
│ 🧬 PCOD Indicator          │
│ 💬 Doctor Chat             │
│ 🏥 Book Consultation       │
│                            │
│ [Each tile is clickable]   │
└────────────────────────────┘
```

**Key AI Features:**
- Predict fertile window from cycle + BBT
- Suggest best days for intercourse
- Recommend prenatal vitamins
- Alert if PCOD affects fertility
- Stress-reducing exercise videos
- Nutrition tips for conception

---

## 🤱 PREGNANT MODE

### TRIMESTER TRACKING
```
┌────────────────────────────┐
│ 👶 Pregnancy Journey      │
├────────────────────────────┤
│ Weeks: 24/40              │
│ Status: SECOND TRIMESTER  │
│                            │
│ [Baby illustration]        │
│ "Baby is size of EAR! 🌽" │
│                            │
│ Weight: 62.5 kg (+2.4 kg)  │
│ Kicks: 12 today ⭐         │
│                            │
│ UPCOMING TASKS:            │
│ • Anomaly Scan (Feb 20)   │
│ • Blood Test (Mar 5)      │
│ • Doctor Checkup (Mar 10) │
│                            │
│ 🏥 [EMERGENCY SUPPORT]     │
│ Immediate access to doctor │
```

---

### MEDICINE & CHECKUP REMINDERS
```
┌────────────────────────────┐
│ 💊 Medicine Tracking      │
├────────────────────────────┤
│ ✓ Folic Acid (5mg)         │
│   • Daily at 8 AM          │
│   • Took today: ✓          │
│                            │
│ ✗ Iron Supplement          │
│   • Daily at 1 PM          │
│   • Pending reminder: ⏰    │
│                            │
│ ✗ Calcium + Magnesium      │
│   • Daily at 7 PM          │
│   • Not yet taken          │
│                            │
│ ⏰ UPCOMING CHECKUPS        │
│ • OB/GYN: Feb 20, 2 PM    │
│ • Ultrasound: Mar 5       │
│ • Blood Test: Mar 5       │
│                            │
│ [🔔 Enable notifications]  │
└────────────────────────────┘
```

---

### PREGNANCY EXERCISE & NUTRITION
```
┌────────────────────────────┐
│ 🧘 Safe Exercise         │
└────────────────────────────┘

Videos:
• Prenatal Yoga (10 min) - Stretching, breathing
• Safe Walking (20 min) - Low impact
• Pelvic Floor Exercises (5 min) - Kegel exercises
• Breathing Techniques (8 min) - Labor prep
• Relaxation (15 min) - Stress relief

┌────────────────────────────┐
│ 🥗 Nutrition             │
└────────────────────────────┘

Daily Goals:
• Calories: 2500 kcal (+300)
• Protein: 70g
• Calcium: 1000 mg
• Iron: 27 mg
• Folic Acid: 600 mcg

Meal Suggestions:
Mon: Paneer curry + Rice + Veggies + Milk
Tue: Grilled chicken + Sweet potato + Salad
...
```

---

### EMERGENCY BUTTON
```
┌────────────────────────────┐
│ 🚨 EMERGENCY ALERT       │
├────────────────────────────┤
│                            │
│ [RED BUTTON - LARGE]       │
│ "TAP FOR IMMEDIATE HELP"  │
│                            │
│ Actions:                   │
│ 1. Call assigned doctor    │
│ 2. Nearest hospital info   │
│ 3. Ambulance number        │
│ 4. Emergency contacts      │
└────────────────────────────┘
```

---

## 👩‍⚕️ DOCTOR MODE (DOCTOR APP VIEW)

### DOCTOR LOGIN & PROFILE
```
┌────────────────────────────┐
│ Doctor Sign In             │
│ (Medical Certificate Needed)│
├────────────────────────────┤
│ Email: [_________]         │
│ Password: [_________]      │
│ Verify Certificate: [Upload]
│ [SIGN IN]                  │
└────────────────────────────┘

After login → Doctor Dashboard:
```

### DOCTOR DASHBOARD
```
┌────────────────────────────┐
│ ← Dr. Sarah - Dashboard    │
├────────────────────────────┤
│                            │
│ My Profile:                │
│ Name: Dr. Sarah Patel      │
│ Qual: MBBS, MD (Gyn)      │
│ Hospital: Apollo Hospital  │
│ Consultation Fee: ₹500     │
│ Specialization: Gynec.     │
│ Experience: 12 years       │
│                            │
│ 👥 My Patients: 24         │
│ 📅 Appointments:           │
│   Today: 3                 │
│   This Week: 8             │
│ 💰 Earnings (Feb): ₹12000  │
│ ⭐ Rating: 4.8 (250 reviews)
│                            │
│ [TODAY'S SCHEDULE]         │
│ 09:00 - Jane Smith (Audio) │
│ 10:30 - Priya Sharma (Video)
│ 02:00 - Neha Gupta (Chat)  │
│                            │
│ [PATIENT LIST] [EARNINGS]  │
│ [SETTINGS] [DOCUMENTS]     │
└────────────────────────────┘
```

### PATIENT MANAGEMENT
```
┌────────────────────────────┐
│ My Patients                │
├────────────────────────────┤
│                            │
│ Jane Smith                 │
│ Age: 28 | PCOD             │
│ Last Visit: Feb 8          │
│ Next: Feb 20, 2 PM         │
│ Status: ⚠️ Requires checkup │
│ [VIEW RECORDS]             │
│                            │
│ Priya Sharma               │
│ Age: 32 | Pregnant (35 wks)│
│ Last Visit: Jan 28         │
│ Next: Feb 14, 10 AM        │
│ Status: ✓ On track         │
│ [VIEW RECORDS]             │
│                            │
│ [SORT] [FILTER] [SEARCH]   │
└────────────────────────────┘
```

### PATIENT HEALTH RECORDS
```
┌────────────────────────────┐
│ Patient: Jane Smith        │
├────────────────────────────┤
│                            │
│ Medical History:           │
│ • PCOD (Diagnosed 2020)    │
│ • Weight: 58 kg            │
│ • BMI: 26.5 (Overweight)   │
│ • Cycle: Irregular (28-45d)│
│                            │
│ Recent Data:               │
│ • Weight Trend: ↓ improving│
│ • Flow: Heavy (7/10)       │
│ • Supplements: 92% adherent│
│ • Next Period: Feb 13      │
│                            │
│ Consultation Notes:        │
│ "Continue current plan.    │
│ Recheck in 1 month."       │
│                            │
│ 📎 Attachments:            │
│ • Ultrasound (Jan 20)      │
│ • Blood Test (Feb 1)       │
│ • Doctor Notes (Feb 8)     │
│                            │
│ [ADD NOTE] [PRESCRIBE]     │
└────────────────────────────┘
```

---

## 🤖 AI ANALYZE MODULE (ALL USERS ACCESS)

### AI ANALYZER DASHBOARD
```
┌────────────────────────────┐
│ ← AI Analyzer       ≡      │
├────────────────────────────┤
│                            │
│ 📊 HEALTH SCORE: 84/100    │
│ "TOP 15% of users! 👏"     │
│                            │
│ 🔍 PREDICTIVE INSIGHTS     │
│ ⚠️ Abnormality Alert:      │
│ "Early signs of hormone    │
│ spike detected. Reduce     │
│ salt intake."              │
│                            │
│ ✓ Stability Confirmed:     │
│ "Your metabolic rate is    │
│ stabilizing. Great         │
│ adherence to plan!" 🎯     │
│                            │
│ 📈 CYCLE VARIATION TREND   │
│ [Bar chart: 5 months]      │
│ Showing cycle consistency  │
│                            │
│ 🧬 HORMONAL BALANCE        │
│ [Radar chart]              │
│ Cycle Regulation: 85% ✓    │
│ Stress Level: 40% (Normal) │
│ Exercise Rate: 60% ✓       │
│ Nutrition: 75% ✓           │
│ Sleep: 50% (Improvable)    │
│                            │
│ 💡 AI RECOMMENDATIONS:     │
│ • Increase sleep to 7+ hrs │
│ • Add omega-3 supplement   │
│ • Reduce caffeine         │
│ • Meditate 10 min daily    │
│                            │
│ [DETAILED ANALYSIS]        │
└────────────────────────────┘
```

---

## 🧩 TECHNICAL REQUIREMENTS

### PROJECT STRUCTURE
```
avalinn/
├── lib/
│   ├── main.dart
│   ├── config/
│   │   ├── theme.dart (Colors, Typography)
│   │   ├── constants.dart
│   │   └── routes.dart
│   │
│   ├── models/
│   │   ├── user_model.dart
│   │   ├── health_data_model.dart
│   │   ├── doctor_model.dart
│   │   ├── appointment_model.dart
│   │   └── food_model.dart
│   │
│   ├── services/
│   │   ├── auth_service.dart (Firebase Auth)
│   │   ├── database_service.dart (Firestore)
│   │   ├── notification_service.dart (Push alerts)
│   │   ├── ai_service.dart (Predictions)
│   │   ├── food_ai_service.dart (Calorie detection)
│   │   ├── payment_service.dart (GPay/PhonePay mock)
│   │   ├── video_call_service.dart (Mock)
│   │   ├── chatbot_service.dart (Multilingual)
│   │   └── storage_service.dart (File uploads)
│   │
│   ├── providers/
│   │   ├── auth_provider.dart
│   │   ├── user_provider.dart
│   │   ├── health_data_provider.dart
│   │   ├── appointment_provider.dart
│   │   └── notification_provider.dart
│   │
│   ├── screens/
│   │   ├── splash_screen.dart
│   │   ├── mode_selection_screen.dart
│   │   │
│   │   ├── auth/
│   │   │   ├── sign_in_screen.dart
│   │   │   ├── sign_up_screen.dart
│   │   │   └── auth_wrapper.dart
│   │   │
│   │   ├── normal/
│   │   │   ├── normal_dashboard.dart
│   │   │   ├── profile_creation.dart
│   │   │   ├── menstrual_data.dart
│   │   │   ├── cycle_tracking.dart
│   │   │   ├── diet_plan.dart
│   │   │   ├── exercise_yoga.dart
│   │   │   ├── weight_loss.dart
│   │   │   ├── flow_tracking.dart
│   │   │   └── cramp_tracking.dart
│   │   │
│   │   ├── pcod/
│   │   │   ├── pcod_dashboard.dart
│   │   │   ├── medical_reports.dart
│   │   │   ├── supplement_tracking.dart
│   │   │   └── progress_tracking.dart
│   │   │
│   │   ├── autistic/
│   │   │   ├── autistic_dashboard.dart
│   │   │   ├── autistic_flow_tracker.dart
│   │   │   ├── autistic_pain_tracker.dart
│   │   │   └── pad_recommendation.dart
│   │   │
│   │   ├── pregnancy_plan/
│   │   │   ├── pregnancy_plan_dashboard.dart
│   │   │   ├── fertile_window.dart
│   │   │   ├── bbt_tracking.dart
│   │   │   └── nutrition_plan.dart
│   │   │
│   │   ├── pregnant/
│   │   │   ├── pregnant_dashboard.dart
│   │   │   ├── trimester_tracking.dart
│   │   │   ├── medicine_reminder.dart
│   │   │   ├── pregnancy_exercise.dart
│   │   │   └── emergency_support.dart
│   │   │
│   │   ├── doctor/
│   │   │   ├── doctor_dashboard.dart
│   │   │   ├── patient_list.dart
│   │   │   ├── patient_records.dart
│   │   │   ├── appointment_management.dart
│   │   │   └── earnings_view.dart
│   │   │
│   │   ├── ai_analyze/
│   │   │   └── ai_analyzer_dashboard.dart
│   │   │
│   │   ├── common/
│   │   │   ├── doctor_consultation.dart
│   │   │   ├── chatbot_screen.dart
│   │   │   ├── video_call_screen.dart
│   │   │   └── notification_screen.dart
│   │   │
│   │   └── modals/
│   │       ├── doctor_profile_modal.dart
│   │       ├── appointment_booking_modal.dart
│   │       └── payment_modal.dart
│   │
│   ├── widgets/
│   │   ├── custom_bottom_nav.dart
│   │   ├── cycle_calendar.dart
│   │   ├── flow_selector.dart (1-10 emoji)
│   │   ├── cramp_selector.dart (1-10 emoji)
│   │   ├── food_upload_widget.dart
│   │   ├── chart_widgets.dart (fl_chart)
│   │   ├── doctor_card.dart
│   │   ├── appointment_card.dart
│   │   ├── notification_card.dart
│   │   └── reusable_buttons.dart
│   │
│   └── utils/
│       ├── validators.dart
│       ├── date_utils.dart
│       ├── notification_utils.dart
│       └── localization.dart (i18n)
│
├── pubspec.yaml
├── ios/
├── android/
└── web/
```

---

### PUBSPEC.YAML DEPENDENCIES

```yaml
dependencies:
  flutter:
    sdk: flutter
  
  # State Management
  provider: ^6.0.0
  riverpod: ^2.0.0
  
  # Firebase
  firebase_core: ^2.0.0
  firebase_auth: ^4.0.0
  cloud_firestore: ^4.0.0
  firebase_storage: ^11.0.0
  firebase_messaging: ^14.0.0
  
  # UI & Design
  flutter_svg: ^2.0.0
  intl: ^0.18.0
  
  # Charts & Graphics
  fl_chart: ^0.62.0
  shimmer: ^3.0.0
  
  # Calendar
  table_calendar: ^3.0.0
  
  # Image & File Handling
  image_picker: ^1.0.0
  file_picker: ^5.0.0
  cached_network_image: ^3.2.0
  
  # Video & Audio
  chewie: ^1.7.0
  youtube_player_flutter: ^8.1.0
  audio_service: ^0.18.10
  speech_to_text: ^6.1.0
  text_to_speech: ^0.2.3
  
  # Video Calls (Mock)
  agora_rtc_engine: ^6.0.0
  
  # Payment
  upi_india: ^1.2.0
  
  # Local Storage
  shared_preferences: ^2.0.0
  hive: ^2.2.0
  
  # Notifications
  flutter_local_notifications: ^14.0.0
  
  # Animations
  lottie: ^2.0.0
  
  # Networking
  http: ^1.1.0
  
  # Other Utilities
  get_it: ^7.5.0
  logging: ^1.1.0

dev_dependencies:
  flutter_test:
    sdk: flutter
  flutter_lints: ^2.0.0
```

---

### KEY LOGIC IMPLEMENTATIONS

#### 1. PERIOD PREDICTION ALGORITHM
```dart
class PeriodPredictionService {
  DateTime predictNextPeriod(DateTime lastPeriod, int cycleLength) {
    return lastPeriod.add(Duration(days: cycleLength));
  }
  
  bool isAbnormalCycle(List<int> cycleLengths) {
    return cycleLengths.any((length) => length < 21 || length > 35);
  }
  
  int daysUntilPeriod(DateTime lastPeriod, int cycleLength) {
    DateTime nextPeriod = predictNextPeriod(lastPeriod, cycleLength);
    return nextPeriod.difference(DateTime.now()).inDays;
  }
}
```

#### 2. DIET TRACKING & AI ANALYSIS
```dart
class FoodAnalysisService {
  Future<FoodAnalysis> analyzeFoodImage(File imageFile) async {
    // Mock implementation (replace with real API)
    // In production: Send to Google Vision AI, AWS Rekognition, or food-detection API
    
    final mockFoodData = FoodAnalysis(
      foodName: 'Detected Food Item',
      calories: 520,
      protein: 35,
      carbs: 45,
      fats: 20,
      timestamp: DateTime.now(),
    );
    
    return mockFoodData;
  }
}

class DailyCalorieTracker {
  double dailyGoal = 2000;
  List<FoodAnalysis> foodLogs = [];
  
  double getTotalCaloriesConsumed() {
    return foodLogs.fold(0, (sum, food) => sum + food.calories);
  }
  
  double getRemainingCalories() {
    return dailyGoal - getTotalCaloriesConsumed();
  }
}
```

#### 3. NOTIFICATION SCHEDULING
```dart
class NotificationService {
  Future<void> schedulePadReminder(DateTime periodDate) async {
    DateTime remindDate = periodDate.subtract(Duration(days: 3));
    // Use flutter_local_notifications to schedule
  }
  
  Future<void> scheduleExerciseReminder(TimeOfDay exerciseTime) async {
    // Schedule daily notification at specified time
  }
  
  Future<void> scheduleAbnormalityAlert() async {
    if (isAbnormal) {
      sendAlert("Your cycle seems abnormal. Please consult a doctor.");
    }
  }
}
```

#### 4. MULTILINGUAL CHATBOT
```dart
class ChatbotService {
  final Map<String, String> responses = {
    'en': {
      'greeting': 'Hello! How can I help you today?',
      'period_question': 'Your next period is predicted on Feb 13, 2026.',
      // ... more responses
    },
    'hi': {
      'greeting': 'नमस्ते! मैं आपकी कैसे मदद कर सकता हूं?',
      'period_question': 'आपकी अगली अवधि 13 फरवरी, 2026 को अपेक्षित है।',
      // ... more responses
    },
    'ta': {
      'greeting': 'வணக்கம்! நான் உங்களுக்கு எவ்வாறு உதவ முடியும்?',
      // ... Tamil responses
    },
  };
  
  String getResponse(String userInput, String languageCode) {
    // Match user input to response, use TTS/STT
    return responses[languageCode]?['greeting'] ?? '';
  }
}
```

#### 5. FERTILE WINDOW PREDICTION
```dart
class FertileWindowService {
  FertileWindow calculateFertileWindow(
    DateTime lastPeriod,
    int cycleLength,
    double basalBodyTemperature,
  ) {
    // Ovulation typically occurs 14 days before next period
    int ovulationDay = cycleLength - 14;
    DateTime ovulationDate = lastPeriod.add(Duration(days: ovulationDay));
    
    // Fertile window: 5 days before + ovulation day
    DateTime fertilityStart = ovulationDate.subtract(Duration(days: 5));
    DateTime fertilityEnd = ovulationDate.add(Duration(days: 1));
    
    return FertileWindow(
      start: fertilityStart,
      end: fertilityEnd,
      ovulationDate: ovulationDate,
      successRate: 0.95,
    );
  }
}
```

---

### FIREBASE SCHEMA (FIRESTORE STRUCTURE)

```
firestore/
├── users/
│   └── {userId}/
│       ├── email: string
│       ├── name: string
│       ├── age: number
│       ├── userMode: string (normal/autistic)
│       ├── height: number
│       ├── weight: number
│       ├── createdAt: timestamp
│       └── updatedAt: timestamp
│
├── health_data/
│   └── {userId}/
│       ├── lastPeriodDate: timestamp
│       ├── cycleLength: number
│       ├── flowLevel: number (1-10)
│       ├── crampLevel: number (1-10)
│       ├── basalTemp: number
│       ├── medicalHistory: array
│       └── date: timestamp
│
├── food_logs/
│   └── {userId}/
│       └── {foodLogId}/
│           ├── foodName: string
│           ├── calories: number
│           ├── protein: number
│           ├── carbs: number
│           ├── fats: number
│           ├── imageUrl: string
│           └── timestamp: timestamp
│
├── doctors/
│   └── {doctorId}/
│       ├── name: string
│       ├── email: string
│       ├── qualifications: array
│       ├── specialization: string
│       ├── hospital: string
│       ├── consultationFee: number
│       ├── certificate: string (URL)
│       ├── rating: number
│       ├── reviews: array
│       └── languages: array
│
├── appointments/
│   └── {appointmentId}/
│       ├── userId: string
│       ├── doctorId: string
│       ├── dateTime: timestamp
│       ├── mode: string (audio/video/chat)
│       ├── fee: number
│       ├── status: string (booked/completed/cancelled)
│       ├── notes: string
│       └── recordUrl: string
│
└── supplements/
    └── {userId}/
        └── {supplementId}/
            ├── name: string
            ├── dosage: string
            ├── frequency: string
            ├── adherenceRate: number
            └── lastTaken: timestamp
```

---

## 🎨 COLOR & DESIGN SPECIFICATIONS (STRICT)

Use exact colors from Figma:

```dart
// lib/config/theme.dart

class AppColors {
  static const Color primaryPink = Color(0xFFE91E8C);
  static const Color primaryPinkLight = Color(0xFFFF6B9D);
  static const Color orange = Color(0xFFFF9500);
  static const Color purple = Color(0xFF9C27B0);
  static const Color white = Color(0xFFFFFFFF);
  static const Color darkGray = Color(0xFF1A1A1A);
  static const Color lightGray = Color(0xFFF5F5F7);
  static const Color lightGrayBG = Color(0xFFFAFAFA);
  static const Color mediumGray = Color(0xFF888888);
}

class AppTypography {
  static const TextStyle heading1 = TextStyle(
    fontFamily: 'Poppins',
    fontSize: 24,
    fontWeight: FontWeight.w600,
  );
  
  static const TextStyle heading2 = TextStyle(
    fontFamily: 'Poppins',
    fontSize: 18,
    fontWeight: FontWeight.w600,
  );
  
  static const TextStyle bodyText = TextStyle(
    fontFamily: 'Poppins',
    fontSize: 16,
    fontWeight: FontWeight.w400,
  );
  
  static const TextStyle smallText = TextStyle(
    fontFamily: 'Poppins',
    fontSize: 14,
    fontWeight: FontWeight.w300,
  );
}
```

---

## 🎯 IMPLEMENTATION CHECKLIST

- [ ] Splash Screen with logo animation
- [ ] Mode Selection (Autistic / Normal)
- [ ] Firebase Auth setup (Sign In + Sign Up)
- [ ] Main Dashboard with Bottom Navigation
- [ ] Normal Mode: Profile + Menstrual Data Collection
- [ ] Period Prediction Algorithm
- [ ] Cycle Tracking Calendar
- [ ] Flow & Cramp Tracking (1-10 emoji scale)
- [ ] Diet Plan with Food Upload & AI Calorie Detection
- [ ] Exercise & Yoga Reminder System
- [ ] Weight Loss Tracking
- [ ] PCOD Mode: Supplement Tracking + Monthly Progress
- [ ] Autistic Mode: Visual-first, large buttons, emoji scales
- [ ] Pregnancy Plan: Fertile Window Prediction + BBT Tracking
- [ ] Pregnant Mode: Trimester tracking + Medicine reminders
- [ ] Doctor Mode: Profile, patient list, appointments
- [ ] Doctor Consultation (Audio/Video mock + payment)
- [ ] Chatbot with Multilingual Support
- [ ] Notifications & Reminders
- [ ] AI Analyzer Dashboard
- [ ] Responsive Design for all screen sizes
- [ ] Firebase Firestore integration
- [ ] Local notifications
- [ ] Video embedding (YouTube)

---

## DESIGN & COLOR MATCHING

**Font Family:** Poppins (Google Fonts)
```dart
// pubspec.yaml
google_fonts:
  - Poppins
  - Raleway

// Usage:
return Text(
  'Your Health',
  style: GoogleFonts.poppins(
    fontSize: 24,
    fontWeight: FontWeight.bold,
    color: AppColors.primaryPink,
  ),
);
```

**Image Assets:**
Create `/assets/images/` folder with:
- Logo (PNG, SVG)
- Icons for all modes
- Illustrations for onboarding
- Background patterns

**Icons:**
Use Material Design Icons + custom SVGs for:
- Period (🩸)
- Heart (♥)
- Calendar (📅)
- Lightning (⚡)
- Bell (🔔)
- User (👤)
- Doctor (👨‍⚕️)
- Chatbot (💬)
- Food (🍽️)
- Baby (👶)
- Pregnancy (🤰)
- Etc.

---

## 📝 NOTES FOR COPILOT

1. **Follow the exact flow:** Splash → Mode Selection → Auth → Dashboard
2. **Strict design compliance:** Colors, fonts, spacing must match Figma
3. **Modular architecture:** Each module (normal, pcod, etc.) should be separate
4. **Responsive design:** Works on all devices (mobile-first)
5. **Autistic-friendly:** Large text, high contrast, simple UI in autistic mode
6. **Production-ready:** Error handling, loading states, offline support
7. **AI services:** Start with mock APIs, ready for real integration
8. **Notifications:** Push notifications for all alerts & reminders
9. **Multilingual:** Support minimum 6 languages (English + Indian languages)
10. **Accessibility:** Follow WCAG 2.1 AA standards

---

**END OF PROMPT**

---

## 🚀 HOW TO USE THIS PROMPT

1. **Copy this entire markdown**
2. **Open GitHub Copilot in VS Code**
3. **Paste the prompt into Copilot chat**
4. **Ask Copilot:** "Generate a complete Flutter app using this specification"
5. **Copilot will generate:** Complete project structure with all modules
6. **You can then ask:** "Add feature X", "Fix bug Y", "Improve Z"

---

This prompt is **detailed, structured, and production-ready**. It includes all requirements, flows, features, and technical specifications needed for Copilot to generate a complete, functional Flutter app matching your Figma designs.
