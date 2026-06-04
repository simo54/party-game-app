# Party game! (DEMO VIEW ONLY)

A production-ready, offline party challenge game inspired by Picolo. Built with Flutter + Riverpod.

![](./party-game.gif)

## 📱 App Flow

```
HomeScreen (pick category)
    ↓
PlayerSetupScreen (add 2+ players)
    ↓
PenaltyConfigScreen (standard or custom levels)
    ↓
GameScreen (tap to advance cards)
    ↓
GameOverOverlay (reshuffle or back to home)
```

## 📦 Dependencies

| Package               | Purpose                          |
| --------------------- | -------------------------------- |
| `flutter_riverpod`    | State management                 |
| `riverpod_annotation` | Code gen annotations             |
| `uuid`                | Unique IDs for players/rules     |
| `google_fonts`        | Bebas Neue + Space Grotesk       |
| `flutter_animate`     | Entrance & transition animations |
| `collection`          | firstOrNull on lists             |

---

## 🔮 Extending the App

- **Persistence**: Swap the in-memory `GameState` with a `SharedPreferences` or `Hive` adapter to resume games.
- **Sound effects**: Add `audioplayers` and trigger on card reveal / rule creation.
- **Themes**: Add a light mode variant in `app_theme.dart`.
- **More categories**: Follow the pattern above — zero code changes to core logic.
- **Localisation**: Wrap card texts in an `AppLocalizations` layer.
