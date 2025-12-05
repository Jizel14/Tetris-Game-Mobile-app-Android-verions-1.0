# 🎮 Tetris Android Game

A beautiful, kid-friendly Tetris game built with Flutter for Android. Features stunning animations, multiple themes, adventure mode with 20 levels, and intuitive gesture-based controls.

![Flutter](https://img.shields.io/badge/Flutter-3.0+-02569B?logo=flutter)
![Dart](https://img.shields.io/badge/Dart-3.0+-0175C2?logo=dart)
![License](https://img.shields.io/badge/License-MIT-green)

## ✨ Features

### 🎯 Game Modes
- **Adventure Mode**: Play through 20 exciting levels with unique challenges
- **Classic Mode**: Endless gameplay with progressive difficulty

### 🎨 Themes
Choose from 5 beautiful themes:
- 🚀 **Space** - Dark blue space theme
- 🌊 **Ocean** - Beautiful ocean blues
- 🌲 **Forest** - Green nature theme
- 💜 **Neon** - Vibrant purple neon
- 🌈 **Rainbow** - Colorful rainbow theme

### 🎮 Controls
Simple, intuitive gesture-based controls:
- **Swipe Left/Right**: Move pieces horizontally
- **Tap**: Rotate piece 90° clockwise
- **Swipe Down**: Soft drop (faster fall)
- **Long Swipe Down**: Hard drop (instant drop)

### 🎊 Animations & Effects
- Explosive particle effects on line clears
- Smooth level transitions
- Block placement feedback
- Motivational messages
- Celebration effects

### 🏆 Game Features
- Progressive difficulty system
- Power-up system (slow motion, clear line, ghost preview, bomb, freeze)
- High score tracking
- Level progression system
- Auto-save progress

## 📸 Screenshots

*Screenshots coming soon*

## 🚀 Getting Started

### Prerequisites

- Flutter SDK (3.0.0 or higher)
- Android Studio / VS Code with Flutter extensions
- Android device or emulator (API 21+)

### Installation

1. **Clone the repository**
   ```bash
   git clone https://github.com/Jizel14/Tetris-Game-Mobile-app-Android-verions-1.0.git
   cd Tetris-Android-Game
   ```

2. **Install dependencies**
   ```bash
   flutter pub get
   ```

3. **Run the app**
   ```bash
   flutter run
   ```

### Building for Release

```bash
flutter build apk --release
```

For app bundle:
```bash
flutter build appbundle --release
```

## 📁 Project Structure

```
lib/
├── animations/          # Animation components
│   ├── block_placement_effect.dart
│   ├── level_transition.dart
│   └── line_clear_animation.dart
├── core/               # Core game logic
│   ├── game_board.dart
│   ├── game_engine.dart
│   ├── power_up_system.dart
│   └── tetromino.dart
├── features/           # Additional features
│   ├── avatars.dart
│   ├── celebration_effects.dart
│   ├── motivational_messages.dart
│   └── music_manager.dart
├── modes/              # Game modes
│   ├── adventure_mode.dart
│   └── classic_mode.dart
├── providers/          # State management (Riverpod)
│   ├── avatar_provider.dart
│   ├── game_provider.dart
│   └── theme_provider.dart
├── screens/            # UI screens
│   ├── adventure_mode_screen.dart
│   ├── avatar_selection_screen.dart
│   ├── classic_mode_screen.dart
│   ├── game_over_screen.dart
│   ├── game_screen.dart
│   ├── mode_selection_screen.dart
│   ├── splash_screen.dart
│   └── theme_selection_screen.dart
├── themes/             # Theme system
│   ├── theme_data.dart
│   └── theme_manager.dart
└── main.dart           # App entry point
```

## 🎮 How to Play

### Basic Rules
1. Move and rotate falling pieces (Tetrominoes) to create complete horizontal lines
2. When a line is complete, it disappears and you earn points
3. Clear as many lines as possible before blocks reach the top!

### Scoring
- **Single Line**: 100 points × current level
- **Double Lines**: 300 points × current level
- **Triple Lines**: 500 points × current level
- **Tetris (4 lines)**: 800 points × current level 🎉
- **Hard Drop Bonus**: 5 points per block dropped

### Leveling Up
- Every 10 lines cleared = Level Up! ⬆️
- Higher levels = faster falling speed
- Higher levels = more points per line cleared

## 🛠️ Technologies Used

- **Flutter** - Cross-platform UI framework
- **Dart** - Programming language
- **Riverpod** - State management
- **SharedPreferences** - Local storage
- **Flutter Animate** - Animation library
- **Audioplayers** - Sound effects

## 📚 Documentation

- [User Guide](USER_GUIDE.md) - Complete user guide with tips and strategies
- [Code Documentation](CODE_DOCUMENTATION.md) - Technical documentation for developers

## 🎯 Roadmap

- [ ] Sound effects and background music
- [ ] More themes and customization options
- [ ] Achievement system
- [ ] Leaderboards
- [ ] Multiplayer mode
- [ ] iOS support
- [ ] Tutorial mode
- [ ] Statistics tracking

## 🤝 Contributing

Contributions are welcome! Please feel free to submit a Pull Request.

1. Fork the repository
2. Create your feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

## 📝 License

This project is licensed under the MIT License - see the LICENSE file for details.

## 👤 Author

**Jizel Ziadi**
- GitHub: [@Jizel14](https://github.com/Jizel14)
- Email: jizel.ziadi@esprit.tn

## 🙏 Acknowledgments

- Inspired by the classic Tetris game
- Built with Flutter and love ❤️

## 📞 Support

If you have any questions or issues, please open an issue on GitHub or contact me at jizel.ziadi@esprit.tn

---

Made with ❤️ using Flutter
