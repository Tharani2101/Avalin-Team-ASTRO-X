# AVALIN - IMPLEMENTATION QUICK START GUIDE
## How to Build the App Step-by-Step

---

## 📋 SETUP (5 Minutes)

### Step 1: Initialize Flutter Project
```bash
flutter create avalinn
cd avalinn
```

### Step 2: Update pubspec.yaml
Copy-paste these dependencies:

```yaml
dependencies:
  flutter:
    sdk: flutter
  provider: ^6.0.0
  firebase_core: ^2.0.0
  firebase_auth: ^4.0.0
  cloud_firestore: ^4.0.0
  firebase_storage: ^11.0.0
  image_picker: ^1.0.0
  fl_chart: ^0.62.0
  table_calendar: ^3.0.0
  youtube_player_flutter: ^8.1.0
  google_fonts: ^4.0.0
  intl: ^0.18.0
  flutter_local_notifications: ^14.0.0
  shared_preferences: ^2.0.0
  http: ^1.1.0
  lottie: ^2.0.0

dev_dependencies:
  flutter_test:
    sdk: flutter
  flutter_lints: ^2.0.0
```

Then run:
```bash
flutter pub get
```

### Step 3: Create Folder Structure
```
lib/
├── config/
│   ├── colors.dart
│   ├── fonts.dart
│   └── routes.dart
├── models/
│   ├── user_model.dart
│   └── health_data_model.dart
├── services/
│   ├── auth_service.dart
│   ├── database_service.dart
│   └── ai_service.dart
├── providers/
│   ├── auth_provider.dart
│   └── user_provider.dart
├── screens/
│   ├── splash_screen.dart
│   ├── welcome_screen.dart
│   ├── mode_selection_screen.dart
│   ├── normal_dashboard.dart
│   ├── pcod_dashboard.dart
│   ├── today_checkin.dart
│   ├── pregnancy_plan.dart
│   ├── ai_analyzer.dart
│   └── doctor_consultation.dart
├── widgets/
│   ├── custom_bottom_nav.dart
│   ├── flow_selector.dart
│   ├── pain_selector.dart
│   └── cycle_graph.dart
└── main.dart
```

Create folders:
```bash
mkdir -p lib/config lib/models lib/services lib/providers lib/screens lib/widgets
```

---

## 🎨 STEP 1: CREATE COLOR CONFIG (colors.dart)

```dart
// lib/config/colors.dart

import 'package:flutter/material.dart';

class AppColors {
  // Primary
  static const Color primaryPink = Color(0xFFE91E8C);
  static const Color lightPink = Color(0xFFFFE5F0);
  static const Color darkPink = Color(0xFFC2187D);
  
  // Accents
  static const Color orange = Color(0xFFFF9500);
  static const Color purple = Color(0xFF9C27B0);
  static const Color purpleDark = Color(0xFF7B1FA2);
  
  // Neutrals
  static const Color white = Color(0xFFFFFFFF);
  static const Color darkText = Color(0xFF1A1A1A);
  static const Color mediumGray = Color(0xFF888888);
  static const Color lightGray = Color(0xFFFAFAFA);
  static const Color darkBg = Color(0xFF1A1A2E);
  
  // Status
  static const Color success = Color(0xFF4CAF50);
  static const Color warning = Color(0xFFFFC107);
  static const Color error = Color(0xFFF44336);
}
```

---

## 🔤 STEP 2: CREATE FONTS CONFIG (fonts.dart)

```dart
// lib/config/fonts.dart

import 'package:flutter/material.dart';
import 'package:google_fonts/google_fonts.dart';

class AppFonts {
  // Heading 1 - 24px SemiBold
  static TextStyle heading1(Color color) {
    return GoogleFonts.poppins(
      fontSize: 24,
      fontWeight: FontWeight.w600,
      color: color,
    );
  }

  // Heading 2 - 18px SemiBold
  static TextStyle heading2(Color color) {
    return GoogleFonts.poppins(
      fontSize: 18,
      fontWeight: FontWeight.w600,
      color: color,
    );
  }

  // Body Text - 16px Regular
  static TextStyle bodyText(Color color) {
    return GoogleFonts.poppins(
      fontSize: 16,
      fontWeight: FontWeight.w400,
      color: color,
    );
  }

  // Small Text - 14px Regular
  static TextStyle smallText(Color color) {
    return GoogleFonts.poppins(
      fontSize: 14,
      fontWeight: FontWeight.w400,
      color: color,
    );
  }

  // Button Text - 16px SemiBold
  static TextStyle buttonText() {
    return GoogleFonts.poppins(
      fontSize: 16,
      fontWeight: FontWeight.w600,
      color: Colors.white,
    );
  }
}
```

---

## 🏗️ STEP 3: CREATE MODELS

### User Model (user_model.dart)
```dart
// lib/models/user_model.dart

class User {
  final String id;
  final String email;
  final String name;
  final String userMode; // 'normal' or 'autistic'
  final int age;
  final double height; // cm
  final double weight; // kg
  final DateTime createdAt;

  User({
    required this.id,
    required this.email,
    required this.name,
    required this.userMode,
    required this.age,
    required this.height,
    required this.weight,
    required this.createdAt,
  });

  Map<String, dynamic> toFirestore() {
    return {
      'id': id,
      'email': email,
      'name': name,
      'userMode': userMode,
      'age': age,
      'height': height,
      'weight': weight,
      'createdAt': createdAt,
    };
  }

  factory User.fromFirestore(Map<String, dynamic> data) {
    return User(
      id: data['id'] ?? '',
      email: data['email'] ?? '',
      name: data['name'] ?? '',
      userMode: data['userMode'] ?? 'normal',
      age: data['age'] ?? 0,
      height: (data['height'] ?? 0).toDouble(),
      weight: (data['weight'] ?? 0).toDouble(),
      createdAt: data['createdAt']?.toDate() ?? DateTime.now(),
    );
  }
}
```

### Health Data Model (health_data_model.dart)
```dart
// lib/models/health_data_model.dart

class HealthData {
  final String id;
  final String userId;
  final DateTime lastPeriodDate;
  final int cycleLength; // days
  final int flowLevel; // 1-10
  final int crampLevel; // 1-10
  final double basalTemp; // Celsius
  final DateTime recordedDate;

  HealthData({
    required this.id,
    required this.userId,
    required this.lastPeriodDate,
    required this.cycleLength,
    required this.flowLevel,
    required this.crampLevel,
    required this.basalTemp,
    required this.recordedDate,
  });

  Map<String, dynamic> toFirestore() {
    return {
      'id': id,
      'userId': userId,
      'lastPeriodDate': lastPeriodDate,
      'cycleLength': cycleLength,
      'flowLevel': flowLevel,
      'crampLevel': crampLevel,
      'basalTemp': basalTemp,
      'recordedDate': recordedDate,
    };
  }

  factory HealthData.fromFirestore(Map<String, dynamic> data) {
    return HealthData(
      id: data['id'] ?? '',
      userId: data['userId'] ?? '',
      lastPeriodDate: data['lastPeriodDate']?.toDate() ?? DateTime.now(),
      cycleLength: data['cycleLength'] ?? 28,
      flowLevel: data['flowLevel'] ?? 5,
      crampLevel: data['crampLevel'] ?? 0,
      basalTemp: (data['basalTemp'] ?? 36.5).toDouble(),
      recordedDate: data['recordedDate']?.toDate() ?? DateTime.now(),
    );
  }
}
```

---

## 🔐 STEP 4: CREATE AUTH SERVICE

```dart
// lib/services/auth_service.dart

import 'package:firebase_auth/firebase_auth.dart';

class AuthService {
  final FirebaseAuth _auth = FirebaseAuth.instance;

  // Sign Up
  Future<UserCredential?> signUp(String email, String password) async {
    try {
      return await _auth.createUserWithEmailAndPassword(
        email: email,
        password: password,
      );
    } on FirebaseAuthException catch (e) {
      print('Sign up error: ${e.message}');
      return null;
    }
  }

  // Sign In
  Future<UserCredential?> signIn(String email, String password) async {
    try {
      return await _auth.signInWithEmailAndPassword(
        email: email,
        password: password,
      );
    } on FirebaseAuthException catch (e) {
      print('Sign in error: ${e.message}');
      return null;
    }
  }

  // Sign Out
  Future<void> signOut() async {
    await _auth.signOut();
  }

  // Get Current User
  User? getCurrentUser() {
    return _auth.currentUser;
  }

  // Check if user is logged in
  bool isUserLoggedIn() {
    return _auth.currentUser != null;
  }
}
```

---

## 👤 STEP 5: CREATE AUTH PROVIDER

```dart
// lib/providers/auth_provider.dart

import 'package:flutter/material.dart';
import 'package:firebase_auth/firebase_auth.dart';
import '../services/auth_service.dart';

class AuthProvider extends ChangeNotifier {
  final AuthService _authService = AuthService();
  
  User? _currentUser;
  bool _isLoading = false;
  String? _errorMessage;

  User? get currentUser => _currentUser;
  bool get isLoading => _isLoading;
  String? get errorMessage => _errorMessage;
  bool get isAuthenticated => _currentUser != null;

  AuthProvider() {
    _initializeUser();
  }

  void _initializeUser() {
    _currentUser = _authService.getCurrentUser();
    notifyListeners();
  }

  Future<bool> signUp(String email, String password, String name) async {
    _isLoading = true;
    _errorMessage = null;
    notifyListeners();

    try {
      final result = await _authService.signUp(email, password);
      if (result != null) {
        _currentUser = result.user;
        _isLoading = false;
        notifyListeners();
        return true;
      }
    } catch (e) {
      _errorMessage = e.toString();
      _isLoading = false;
      notifyListeners();
    }
    return false;
  }

  Future<bool> signIn(String email, String password) async {
    _isLoading = true;
    _errorMessage = null;
    notifyListeners();

    try {
      final result = await _authService.signIn(email, password);
      if (result != null) {
        _currentUser = result.user;
        _isLoading = false;
        notifyListeners();
        return true;
      }
    } catch (e) {
      _errorMessage = e.toString();
      _isLoading = false;
      notifyListeners();
    }
    return false;
  }

  Future<void> signOut() async {
    await _authService.signOut();
    _currentUser = null;
    notifyListeners();
  }
}
```

---

## 📱 STEP 6: CREATE SPLASH SCREEN

```dart
// lib/screens/splash_screen.dart

import 'package:flutter/material.dart';
import '../config/colors.dart';
import '../config/fonts.dart';

class SplashScreen extends StatefulWidget {
  @override
  _SplashScreenState createState() => _SplashScreenState();
}

class _SplashScreenState extends State<SplashScreen>
    with SingleTickerProviderStateMixin {
  late AnimationController _animationController;

  @override
  void initState() {
    super.initState();
    _animationController = AnimationController(
      duration: Duration(seconds: 2),
      vsync: this,
    );
    _animationController.forward();
    _navigateAfterDelay();
  }

  void _navigateAfterDelay() {
    Future.delayed(Duration(seconds: 3), () {
      Navigator.pushReplacementNamed(context, '/welcome');
    });
  }

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      backgroundColor: AppColors.white,
      body: Center(
        child: FadeTransition(
          opacity: _animationController,
          child: Column(
            mainAxisAlignment: MainAxisAlignment.center,
            children: [
              // Logo
              Container(
                width: 120,
                height: 120,
                decoration: BoxDecoration(
                  shape: BoxShape.circle,
                  color: AppColors.lightPink,
                ),
                child: Icon(
                  Icons.favorite,
                  size: 80,
                  color: AppColors.primaryPink,
                ),
              ),
              SizedBox(height: 20),
              // App Name
              Text(
                'AVALIN',
                style: AppFonts.heading1(AppColors.primaryPink),
              ),
              SizedBox(height: 8),
              Text(
                'Your AI-Driven Health Predictor',
                style: AppFonts.bodyText(AppColors.mediumGray),
              ),
            ],
          ),
        ),
      ),
    );
  }

  @override
  void dispose() {
    _animationController.dispose();
    super.dispose();
  }
}
```

---

## 👋 STEP 7: CREATE WELCOME SCREEN

```dart
// lib/screens/welcome_screen.dart

import 'package:flutter/material.dart';
import '../config/colors.dart';
import '../config/fonts.dart';

class WelcomeScreen extends StatelessWidget {
  @override
  Widget build(BuildContext context) {
    return Scaffold(
      backgroundColor: AppColors.white,
      body: SafeArea(
        child: Padding(
          padding: EdgeInsets.all(24),
          child: Column(
            mainAxisAlignment: MainAxisAlignment.spaceBetween,
            children: [
              SizedBox(height: 40),
              // Heart Icon
              Container(
                width: 100,
                height: 100,
                decoration: BoxDecoration(
                  shape: BoxShape.circle,
                  color: AppColors.lightPink,
                ),
                child: Icon(
                  Icons.favorite,
                  size: 70,
                  color: AppColors.primaryPink,
                ),
              ),
              SizedBox(height: 30),
              // Text Content
              Column(
                children: [
                  Text(
                    'Welcome to Avalin',
                    style: AppFonts.heading1(AppColors.darkText),
                    textAlign: TextAlign.center,
                  ),
                  SizedBox(height: 12),
                  Text(
                    'Your personal AI-driven health predictor and guide',
                    style: AppFonts.bodyText(AppColors.mediumGray),
                    textAlign: TextAlign.center,
                  ),
                ],
              ),
              // Buttons
              Column(
                children: [
                  // Sign In Button
                  SizedBox(
                    width: double.infinity,
                    height: 56,
                    child: ElevatedButton(
                      onPressed: () =>
                          Navigator.pushNamed(context, '/signin'),
                      style: ElevatedButton.styleFrom(
                        backgroundColor: AppColors.primaryPink,
                        shape: RoundedRectangleBorder(
                          borderRadius: BorderRadius.circular(12),
                        ),
                      ),
                      child: Text(
                        'Sign In',
                        style: AppFonts.buttonText(),
                      ),
                    ),
                  ),
                  SizedBox(height: 16),
                  // Create Account Link
                  TextButton(
                    onPressed: () =>
                        Navigator.pushNamed(context, '/signup'),
                    child: Text(
                      'Create New Account',
                      style: AppFonts.bodyText(AppColors.darkText),
                    ),
                  ),
                  SizedBox(height: 24),
                  // T&C
                  Text(
                    'By continuing, you agree to Avalin\'s\nTerms of Service and Privacy Policy',
                    style: AppFonts.smallText(AppColors.mediumGray),
                    textAlign: TextAlign.center,
                  ),
                ],
              ),
            ],
          ),
        ),
      ),
    );
  }
}
```

---

## 🎯 STEP 8: CREATE MODE SELECTION SCREEN

```dart
// lib/screens/mode_selection_screen.dart

import 'package:flutter/material.dart';
import 'package:shared_preferences/shared_preferences.dart';
import '../config/colors.dart';
import '../config/fonts.dart';

class ModeSelectionScreen extends StatefulWidget {
  @override
  _ModeSelectionScreenState createState() => _ModeSelectionScreenState();
}

class _ModeSelectionScreenState extends State<ModeSelectionScreen> {
  String selectedMode = '';

  void _selectMode(String mode) async {
    SharedPreferences prefs = await SharedPreferences.getInstance();
    await prefs.setString('userMode', mode);
    
    setState(() => selectedMode = mode);
    
    Future.delayed(Duration(milliseconds: 300), () {
      Navigator.pushReplacementNamed(context, '/dashboard');
    });
  }

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      backgroundColor: AppColors.white,
      body: SafeArea(
        child: Padding(
          padding: EdgeInsets.all(20),
          child: Column(
            mainAxisAlignment: MainAxisAlignment.spaceBetween,
            children: [
              SizedBox(height: 20),
              Text(
                'How Would You Like\nto Experience Avalin?',
                style: AppFonts.heading1(AppColors.darkText),
                textAlign: TextAlign.center,
              ),
              Column(
                children: [
                  // Autistic User Card
                  GestureDetector(
                    onTap: () => _selectMode('autistic'),
                    child: Container(
                      padding: EdgeInsets.all(20),
                      decoration: BoxDecoration(
                        color: selectedMode == 'autistic'
                            ? AppColors.lightPink
                            : AppColors.white,
                        border: Border.all(
                          color: AppColors.lightGray,
                          width: 2,
                        ),
                        borderRadius: BorderRadius.circular(16),
                      ),
                      child: Column(
                        children: [
                          Icon(Icons.psychology,
                              size: 50, color: AppColors.purple),
                          SizedBox(height: 12),
                          Text(
                            'Autistic User',
                            style: AppFonts.heading2(AppColors.darkText),
                          ),
                          SizedBox(height: 8),
                          Text(
                            'Visual Guidance\nLarge Text & Icons\nEasy Instructions',
                            style: AppFonts.smallText(AppColors.mediumGray),
                            textAlign: TextAlign.center,
                          ),
                        ],
                      ),
                    ),
                  ),
                  SizedBox(height: 16),
                  // Normal User Card
                  GestureDetector(
                    onTap: () => _selectMode('normal'),
                    child: Container(
                      padding: EdgeInsets.all(20),
                      decoration: BoxDecoration(
                        color: selectedMode == 'normal'
                            ? AppColors.lightPink
                            : AppColors.white,
                        border: Border.all(
                          color: AppColors.lightGray,
                          width: 2,
                        ),
                        borderRadius: BorderRadius.circular(16),
                      ),
                      child: Column(
                        children: [
                          Icon(Icons.person,
                              size: 50, color: AppColors.primaryPink),
                          SizedBox(height: 12),
                          Text(
                            'Normal User',
                            style: AppFonts.heading2(AppColors.darkText),
                          ),
                          SizedBox(height: 8),
                          Text(
                            'Full Features\nAdvanced Analytics\nPersonalized Insights',
                            style: AppFonts.smallText(AppColors.mediumGray),
                            textAlign: TextAlign.center,
                          ),
                        ],
                      ),
                    ),
                  ),
                ],
              ),
              SizedBox(height: 20),
            ],
          ),
        ),
      ),
    );
  }
}
```

---

## 🏠 STEP 9: CREATE MAIN DASHBOARD

```dart
// lib/screens/normal_dashboard.dart

import 'package:flutter/material.dart';
import '../config/colors.dart';
import '../config/fonts.dart';
import '../widgets/custom_bottom_nav.dart';

class NormalDashboard extends StatefulWidget {
  @override
  _NormalDashboardState createState() => _NormalDashboardState();
}

class _NormalDashboardState extends State<NormalDashboard> {
  int _selectedIndex = 0;

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      backgroundColor: AppColors.lightGray,
      appBar: AppBar(
        backgroundColor: AppColors.white,
        elevation: 0,
        leading: IconButton(
          icon: Icon(Icons.arrow_back, color: AppColors.darkText),
          onPressed: () => Navigator.pop(context),
        ),
        title: Text(
          'Normal Care',
          style: AppFonts.heading2(AppColors.darkText),
        ),
        actions: [
          IconButton(
            icon: Icon(Icons.menu, color: AppColors.darkText),
            onPressed: () {},
          ),
        ],
      ),
      body: SingleChildScrollView(
        child: Padding(
          padding: EdgeInsets.all(16),
          child: Column(
            crossAxisAlignment: CrossAxisAlignment.start,
            children: [
              // Cycle Trend Section
              Container(
                padding: EdgeInsets.all(16),
                decoration: BoxDecoration(
                  color: AppColors.white,
                  borderRadius: BorderRadius.circular(16),
                  boxShadow: [
                    BoxShadow(color: Colors.black.withOpacity(0.05), blurRadius: 10),
                  ],
                ),
                child: Column(
                  crossAxisAlignment: CrossAxisAlignment.start,
                  children: [
                    Row(
                      mainAxisAlignment: MainAxisAlignment.spaceBetween,
                      children: [
                        Text(
                          'Cycle Trend',
                          style: AppFonts.heading2(AppColors.darkText),
                        ),
                        Text(
                          'Next: Feb 14',
                          style: AppFonts.smallText(AppColors.primaryPink),
                        ),
                      ],
                    ),
                    SizedBox(height: 16),
                    // Placeholder for cycle graph
                    Container(
                      height: 150,
                      decoration: BoxDecoration(
                        color: AppColors.lightPink,
                        borderRadius: BorderRadius.circular(12),
                      ),
                      child: Center(
                        child: Text('📈 Cycle Graph',
                            style: AppFonts.bodyText(AppColors.mediumGray)),
                      ),
                    ),
                  ],
                ),
              ),
              SizedBox(height: 16),
              // Cramps & Flow
              Row(
                children: [
                  Expanded(
                    child: Container(
                      padding: EdgeInsets.all(16),
                      decoration: BoxDecoration(
                        color: AppColors.white,
                        borderRadius: BorderRadius.circular(16),
                        boxShadow: [
                          BoxShadow(color: Colors.black.withOpacity(0.05), blurRadius: 10),
                        ],
                      ),
                      child: Column(
                        children: [
                          Icon(Icons.flash_on, color: AppColors.orange, size: 32),
                          SizedBox(height: 8),
                          Text('Cramps',
                              style: AppFonts.smallText(AppColors.darkText)),
                          Text('4/10',
                              style: AppFonts.heading2(AppColors.primaryPink)),
                        ],
                      ),
                    ),
                  ),
                  SizedBox(width: 16),
                  Expanded(
                    child: Container(
                      padding: EdgeInsets.all(16),
                      decoration: BoxDecoration(
                        color: AppColors.white,
                        borderRadius: BorderRadius.circular(16),
                        boxShadow: [
                          BoxShadow(color: Colors.black.withOpacity(0.05), blurRadius: 10),
                        ],
                      ),
                      child: Column(
                        children: [
                          Icon(Icons.opacity, color: Colors.blue, size: 32),
                          SizedBox(height: 8),
                          Text('Flow',
                              style: AppFonts.smallText(AppColors.darkText)),
                          Text('Medium',
                              style: AppFonts.heading2(AppColors.primaryPink)),
                        ],
                      ),
                    ),
                  ),
                ],
              ),
              SizedBox(height: 16),
              // Height & Weight
              Row(
                children: [
                  Expanded(
                    child: Container(
                      padding: EdgeInsets.all(16),
                      decoration: BoxDecoration(
                        color: AppColors.white,
                        borderRadius: BorderRadius.circular(16),
                      ),
                      child: Column(
                        children: [
                          Text('Height',
                              style: AppFonts.smallText(AppColors.mediumGray)),
                          SizedBox(height: 8),
                          Text('165 cm',
                              style: AppFonts.heading2(AppColors.darkText)),
                        ],
                      ),
                    ),
                  ),
                  SizedBox(width: 16),
                  Expanded(
                    child: Container(
                      padding: EdgeInsets.all(16),
                      decoration: BoxDecoration(
                        color: AppColors.white,
                        borderRadius: BorderRadius.circular(16),
                      ),
                      child: Column(
                        children: [
                          Text('Weight',
                              style: AppFonts.smallText(AppColors.mediumGray)),
                          SizedBox(height: 8),
                          Text('58 kg',
                              style: AppFonts.heading2(AppColors.darkText)),
                        ],
                      ),
                    ),
                  ),
                ],
              ),
            ],
          ),
        ),
      ),
      bottomNavigationBar: CustomBottomNav(
        selectedIndex: _selectedIndex,
        onTap: (index) => setState(() => _selectedIndex = index),
      ),
    );
  }
}
```

---

## 🧭 STEP 10: CREATE BOTTOM NAVIGATION WIDGET

```dart
// lib/widgets/custom_bottom_nav.dart

import 'package:flutter/material.dart';
import '../config/colors.dart';

class CustomBottomNav extends StatelessWidget {
  final int selectedIndex;
  final Function(int) onTap;

  const CustomBottomNav({
    required this.selectedIndex,
    required this.onTap,
  });

  @override
  Widget build(BuildContext context) {
    return BottomNavigationBar(
      currentIndex: selectedIndex,
      onTap: onTap,
      selectedItemColor: AppColors.primaryPink,
      unselectedItemColor: AppColors.mediumGray,
      backgroundColor: AppColors.white,
      type: BottomNavigationBarType.fixed,
      items: [
        BottomNavigationBarItem(
          icon: Icon(Icons.favorite_border),
          activeIcon: Icon(Icons.favorite),
          label: 'Favorites',
        ),
        BottomNavigationBarItem(
          icon: Icon(Icons.calendar_month),
          label: 'Calendar',
        ),
        BottomNavigationBarItem(
          icon: Icon(Icons.electric_bolt),
          label: 'Features',
        ),
        BottomNavigationBarItem(
          icon: Icon(Icons.notifications_outlined),
          activeIcon: Icon(Icons.notifications),
          label: 'Alerts',
        ),
        BottomNavigationBarItem(
          icon: Icon(Icons.person_outline),
          activeIcon: Icon(Icons.person),
          label: 'Profile',
        ),
      ],
    );
  }
}
```

---

## 🚀 STEP 11: UPDATE MAIN.DART

```dart
// lib/main.dart

import 'package:flutter/material.dart';
import 'package:provider/provider.dart';
import 'package:shared_preferences/shared_preferences.dart';
import 'config/colors.dart';
import 'providers/auth_provider.dart';
import 'screens/splash_screen.dart';
import 'screens/welcome_screen.dart';
import 'screens/mode_selection_screen.dart';
import 'screens/normal_dashboard.dart';

void main() async {
  WidgetsFlutterBinding.ensureInitialized();
  runApp(MyApp());
}

class MyApp extends StatelessWidget {
  @override
  Widget build(BuildContext context) {
    return MultiProvider(
      providers: [
        ChangeNotifierProvider(create: (_) => AuthProvider()),
      ],
      child: MaterialApp(
        title: 'Avalin',
        theme: ThemeData(
          primaryColor: AppColors.primaryPink,
          scaffoldBackgroundColor: AppColors.white,
          fontFamily: 'Poppins',
        ),
        initialRoute: '/',
        routes: {
          '/': (context) => SplashScreen(),
          '/welcome': (context) => WelcomeScreen(),
          '/mode': (context) => ModeSelectionScreen(),
          '/dashboard': (context) => NormalDashboard(),
        },
      ),
    );
  }
}
```

---

## ✅ QUICK CHECKLIST

- [ ] Flutter project initialized
- [ ] Dependencies installed (`flutter pub get`)
- [ ] Folder structure created
- [ ] colors.dart created
- [ ] fonts.dart created
- [ ] User & HealthData models created
- [ ] AuthService created
- [ ] AuthProvider created
- [ ] SplashScreen created
- [ ] WelcomeScreen created
- [ ] ModeSelectionScreen created
- [ ] NormalDashboard created
- [ ] CustomBottomNav widget created
- [ ] main.dart updated with routes
- [ ] Test: `flutter run`

---

## 🎯 NEXT STEPS

1. **Firebase Setup:** Create Firebase project & connect
2. **More Screens:** Add PCOD, Pregnancy, AI Analyzer screens
3. **Charts:** Integrate fl_chart for graphs
4. **Database:** Connect Firestore for real data
5. **Auth:** Complete Sign In/Sign Up screens

---

This gives you a solid foundation! Run `flutter run` after completing these steps.
