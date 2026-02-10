# AVALIN DESIGN SYSTEM
## Colors, Typography, Components (From Figma Images)

---

## 🎨 COLOR PALETTE

### Primary Colors
```
Pink/Magenta (Calls-to-Action)
  Hex: #E91E8C
  RGB: (233, 30, 140)
  Usage: Sign In button, headers, primary buttons, active states

Light Pink (Card backgrounds)
  Hex: #FFD0E8 or #FFE5F0
  RGB: (255, 208, 232) or (255, 229, 240)
  Usage: Light backgrounds, card fills, alert backgrounds

Orange (Accents, Pregnancy)
  Hex: #FF9500
  RGB: (255, 149, 0)
  Usage: Pregnancy section, graphs, emphasis accents

Purple (AI Analyzer)
  Hex: #9C27B0 to #7B1FA2 (Gradient)
  RGB: (156, 39, 176) to (123, 31, 162)
  Usage: AI section, health score card, gradients
```

### Dark Theme (AI Analyzer)
```
Navy/Dark Blue (Background)
  Hex: #1A1A2E
  RGB: (26, 26, 46)
  Usage: AI Analyzer dark mode background
```

### Neutral Colors
```
White
  Hex: #FFFFFF
  Usage: Primary background, card backgrounds, text backgrounds

Light Gray (Subtle backgrounds)
  Hex: #FAFAFA or #F5F5F7
  Usage: Section dividers, disabled states

Medium Gray (Secondary text)
  Hex: #888888
  Usage: Helper text, descriptions, timestamps

Dark Text
  Hex: #1A1A1A
  Usage: Primary text, headers
```

---

## 🔤 TYPOGRAPHY

### Font Family
**Primary:** Poppins (Google Fonts)
```dart
// Import in pubspec.yaml
google_fonts:
  Poppins

// Or use Flutter Google Fonts package
import 'package:google_fonts/google_fonts.dart';
```

### Text Styles

#### Headers
```
Size: 24px
Weight: SemiBold (600)
Color: #1A1A1A
Letter Spacing: 0.5px
Usage: Screen titles ("Normal Care", "PCOD Management")

Example:
TextStyle heading1 = GoogleFonts.poppins(
  fontSize: 24,
  fontWeight: FontWeight.w600,
  color: Color(0xFF1A1A1A),
);
```

#### Subheaders
```
Size: 18px
Weight: SemiBold (600)
Color: #1A1A1A
Usage: Section titles, card headers

Example:
TextStyle heading2 = GoogleFonts.poppins(
  fontSize: 18,
  fontWeight: FontWeight.w600,
  color: Color(0xFF1A1A1A),
);
```

#### Body Text
```
Size: 16px
Weight: Regular (400)
Color: #1A1A1A or #888888
Usage: Normal paragraph text, descriptions

Example:
TextStyle bodyText = GoogleFonts.poppins(
  fontSize: 16,
  fontWeight: FontWeight.w400,
  color: Color(0xFF1A1A1A),
);
```

#### Small Text / Captions
```
Size: 14px
Weight: Regular (400)
Color: #888888
Usage: Helper text, timestamps, secondary info

Example:
TextStyle smallText = GoogleFonts.poppins(
  fontSize: 14,
  fontWeight: FontWeight.w400,
  color: Color(0xFF888888),
);
```

---

## 🧱 COMPONENTS

### Buttons

#### Primary Button (Sign In, Next, etc.)
```
Background: #E91E8C (Pink)
Text Color: White
Text Style: Poppins SemiBold 16px
Height: 56px
Border Radius: 12px
Width: Full width minus 32px padding
Shadow: Elevation 2

Example Flutter Code:
ElevatedButton(
  onPressed: () {},
  style: ElevatedButton.styleFrom(
    backgroundColor: Color(0xFFE91E8C),
    minimumSize: Size(double.infinity, 56),
    shape: RoundedRectangleBorder(
      borderRadius: BorderRadius.circular(12),
    ),
    elevation: 2,
  ),
  child: Text(
    'Sign In',
    style: GoogleFonts.poppins(
      fontSize: 16,
      fontWeight: FontWeight.w600,
      color: Colors.white,
    ),
  ),
)
```

#### Text Link (Create Account)
```
Text Color: #1A1A1A
Text Style: Poppins Regular 14px
Underline: Optional
Usage: Secondary actions

Example:
TextButton(
  onPressed: () {},
  child: Text(
    'Create New Account',
    style: GoogleFonts.poppins(
      fontSize: 14,
      fontWeight: FontWeight.w400,
      color: Color(0xFF1A1A1A),
    ),
  ),
)
```

#### Secondary Button (Chatbot, Doctor)
```
Background: Transparent or Light background
Border: 2px solid pink
Text Color: #E91E8C
Height: 48px
Border Radius: 8px

Example:
OutlinedButton(
  onPressed: () {},
  style: OutlinedButton.styleFrom(
    side: BorderSide(color: Color(0xFFE91E8C), width: 2),
    shape: RoundedRectangleBorder(
      borderRadius: BorderRadius.circular(8),
    ),
  ),
  child: Text('Chatbot'),
)
```

#### Icon Button
```
Size: 48x48 dp minimum (accessibility)
Color: Pink for active, Gray for inactive
Background: Optional light background
Border Radius: 8px or circular

Example:
IconButton(
  onPressed: () {},
  icon: Icon(Icons.favorite, color: Color(0xFFE91E8C)),
  iconSize: 32,
)
```

### Cards

#### Standard Card (Module tiles)
```
Background: White or Light Pink #FFE5F0
Border Radius: 16px
Padding: 16px
Shadow: Elevation 2
Border: None (or 1px light gray)

Example:
Card(
  elevation: 2,
  shape: RoundedRectangleBorder(
    borderRadius: BorderRadius.circular(16),
  ),
  child: Container(
    padding: EdgeInsets.all(16),
    child: Column(...),
  ),
)
```

#### Alert/Status Card (PCOD "Improving" card)
```
Background: Purple gradient (#9C27B0 to #7B1FA2)
Text Color: White
Border Radius: 16px
Padding: 20px
Icon: Green checkmark or emoji
Shadow: Elevation 3

Example:
Container(
  decoration: BoxDecoration(
    gradient: LinearGradient(
      colors: [Color(0xFF9C27B0), Color(0xFF7B1FA2)],
      begin: Alignment.topLeft,
      end: Alignment.bottomRight,
    ),
    borderRadius: BorderRadius.circular(16),
  ),
  padding: EdgeInsets.all(20),
  child: Column(
    children: [
      Icon(Icons.check_circle, color: Colors.white),
      Text('Improving ✓', style: TextStyle(color: Colors.white)),
    ],
  ),
)
```

### Sliders

#### Flow/Cramp Selector (1-10)
```
Color: Pink (#E91E8C)
Active Thumb: Pink
Inactive Track: Light Gray #FAFAFA
Min: 1, Max: 10
Height: 4px

Example:
Slider(
  value: _crampLevel.toDouble(),
  onChanged: (value) {
    setState(() => _crampLevel = value.toInt());
  },
  min: 1,
  max: 10,
  activeColor: Color(0xFFE91E8C),
  inactiveColor: Color(0xFFFAFAFA),
)
```

#### Weight/Severity Graph Slider
```
Color: Blue for weight, Red for severity
Visual: Line slider with dots per month
Grid: Shows data points (Feb, Mar, Apr labels)
```

### Charts

#### Line Chart (Cycle Trend, Temperature)
```
Line Color: Pink (#E91E8C) or Orange (#FF9500)
Background: Light gradient (pink to transparent)
Grid Lines: Light gray or none
X-axis: Labels (Day 2, Day 3, etc.)
Y-axis: Values or none
Border Radius: 12px card container

Use: fl_chart LineChart
```

#### Pie Chart (Diet Plan - Macros)
```
Protein: Green (#4CAF50)
Carbs: Yellow (#FFC107)
Fats: Red (#F44336)
Center: Transparent or percentage
Legend: Below or right side

Use: fl_chart PieChart
```

#### Bar Chart (Cycle Variation, Weight)
```
Bar Color: Purple (#9C27B0) or Blue (#2196F3)
Background: Transparent
Grid: Light lines
Spacing: 12px between bars
X-axis: Month labels (Jul, Aug, Sep...)

Use: fl_chart BarChart
```

#### Radar/Pentagon Chart (Hormonal Balance)
```
Lines: Purple (#9C27B0)
Fill: Light purple with transparency
Points: 5 (Cycle Regulation, Stress, Exercise, Nutrition, Sleep)
Labels: Outside vertices
Color: Purple for filled area

Use: fl_chart RadarChart or custom draw
```

### Input Fields

#### Text Input
```
Background: White
Border: 1px solid #FAFAFA
Border Radius: 8px
Padding: 12px
Font: Poppins Regular 16px
Cursor Color: Pink #E91E8C
Focus Border: Pink 2px

Example:
TextField(
  decoration: InputDecoration(
    border: OutlineInputBorder(
      borderRadius: BorderRadius.circular(8),
    ),
    focusedBorder: OutlineInputBorder(
      borderSide: BorderSide(color: Color(0xFFE91E8C), width: 2),
    ),
    hintStyle: GoogleFonts.poppins(),
    contentPadding: EdgeInsets.all(12),
  ),
)
```

---

## 🎯 SPACING & LAYOUT

### Padding/Margin Standard Sizes
```
Extra Small: 4px
Small: 8px
Regular: 12px
Medium: 16px
Large: 20px
Extra Large: 24px
Huge: 32px
```

### Common Margins
```
Page padding: 16px left/right
Card padding: 16px
Section spacing: 20px
Bottom nav spacing: 16px bottom

Entire screen width: 100%
Max content width (Web): 600px
Safe area: 16px from edges
```

---

## 🏗️ LAYOUT STRUCTURE (All Screens)

```
┌───────────────────────────────┐
│ [← Title] [Hamburger ≡]       │  Header (56px height)
├───────────────────────────────┤
│                               │
│     MAIN CONTENT AREA         │  Scrollable (vertically)
│     (Padding 16px)            │
│                               │
│                               │
├───────────────────────────────┤
│ ♥  📅  ⚡  🔔  👤            │  Bottom Navigation (60px height)
└───────────────────────────────┘
```

---

## 🎬 ICON USAGE (FROM IMAGES)

### Bottom Navigation Icons
```
♥ (Heart) - Favorites
  Material: Icons.favorite
  Color: Pink when active, Gray when inactive
  Size: 28px

📅 (Calendar) - Period Tracker
  Material: Icons.calendar_month
  Color: Pink when active, Gray when inactive
  Size: 28px

⚡ (Lightning) - Features/Energy
  Material: Icons.lightning_bolt or Icons.electric_bolt
  Color: Pink when active, Gray when inactive
  Size: 28px

🔔 (Bell) - Notifications
  Material: Icons.notifications
  Color: Pink when active, Gray when inactive
  Size: 28px

👤 (User) - Profile
  Material: Icons.person
  Color: Pink when active, Gray when inactive
  Size: 28px
```

### Other Icons
```
📊 Chart / Analytics: Icons.bar_chart
📈 Graph: Icons.trending_up
💊 Medicine: Icons.medication
🩸 Period/Blood: Custom emoji or SVG
⚠️ Alert: Icons.warning
✓ Check: Icons.check_circle
📱 Phone: Icons.phone
📹 Video: Icons.video_call
🎤 Voice: Icons.mic
🔒 Lock: Icons.lock
```

---

## 📱 RESPONSIVE DESIGN

### Screen Breakpoints
```
Mobile: 360px - 599px (Portrait)
Tablet: 600px - 904px (Portrait)
Web: 905px+ (Landscape)
```

### Adjustments
```
Mobile (360px):
  - Font sizes: -2px
  - Padding: 12px
  - Card height: Full width

Tablet (600px):
  - Font sizes: Normal
  - Padding: 16px
  - Max width: 600px, centered

Web (1200px+):
  - Font sizes: Normal or +2px
  - Padding: 20px
  - Max width: 600px, centered
  - Sidebar: Optional
```

---

## 🌙 DARK MODE (Optional)

If applying dark mode:
```
Background: #1A1A2E or #121212
Card Background: #2A2A4E or #1E1E1E
Text: #FFFFFF
Secondary Text: #AAAAAA
Accent: #E91E8C (unchanged)
```

---

## ♿ ACCESSIBILITY

- Minimum button/touch target: 48x48 dp
- Minimum text size: 14px (body), 16px (clickable)
- Color contrast ratio: 4.5:1 (WCAG AA)
- All interactive elements: Keyboard accessible
- Icons: Always have text labels or aria-labels
- SVGs: Include alt text

---

## 🎨 THEME CONFIGURATION (Dart Code)

```dart
// lib/config/theme.dart

class AppColors {
  static const Color primaryPink = Color(0xFFE91E8C);
  static const Color lightPink = Color(0xFFFFE5F0);
  static const Color orange = Color(0xFFFF9500);
  static const Color purple = Color(0xFF9C27B0);
  static const Color purpleDark = Color(0xFF7B1FA2);
  static const Color white = Color(0xFFFFFFFF);
  static const Color darkGray = Color(0xFF1A1A1A);
  static const Color mediumGray = Color(0xFF888888);
  static const Color lightGray = Color(0xFFFAFAFA);
  static const Color darkBg = Color(0xFF1A1A2E);
}

class AppTheme {
  static ThemeData lightTheme = ThemeData(
    useMaterial3: true,
    brightness: Brightness.light,
    primaryColor: AppColors.primaryPink,
    scaffoldBackgroundColor: AppColors.white,
    fontFamily: 'Poppins',
    appBarTheme: AppBarTheme(
      backgroundColor: AppColors.white,
      titleTextStyle: GoogleFonts.poppins(
        fontSize: 24,
        fontWeight: FontWeight.w600,
        color: AppColors.darkGray,
      ),
    ),
    elevatedButtonTheme: ElevatedButtonThemeData(
      style: ElevatedButton.styleFrom(
        backgroundColor: AppColors.primaryPink,
        minimumSize: Size(double.infinity, 56),
      ),
    ),
  );
}
```

---

## 📐 EXAMPLE WIDGET CODE

### Custom Flow Selector (1-10 with emoji)
```dart
class FlowSelector extends StatefulWidget {
  @override
  _FlowSelectorState createState() => _FlowSelectorState();
}

class _FlowSelectorState extends State<FlowSelector> {
  int selectedFlow = 5;
  final flowEmojis = ['🟤', '🟤', '💧', '💧', '💧', '💧', '💧', '💧', '💧'];

  @override
  Widget build(BuildContext context) {
    return Column(
      children: [
        Text('YOUR FLOW', style: GoogleFonts.poppins(fontSize: 16, fontWeight: FontWeight.w600)),
        Row(
          mainAxisAlignment: MainAxisAlignment.spaceEvenly,
          children: List.generate(
            9,
            (index) => GestureDetector(
              onTap: () => setState(() => selectedFlow = index),
              child: Container(
                width: 40,
                height: 40,
                decoration: BoxDecoration(
                  color: selectedFlow == index ? Color(0xFFFFE5F0) : Colors.white,
                  border: selectedFlow == index ? Border.all(color: Color(0xFFE91E8C), width: 2) : null,
                  borderRadius: BorderRadius.circular(8),
                ),
                child: Center(
                  child: Text(flowEmojis[index], style: TextStyle(fontSize: 20)),
                ),
              ),
            ),
          ),
        ),
      ],
    );
  }
}
```

---

This design system is complete and ready to reference when building!
