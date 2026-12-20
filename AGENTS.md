# Match Results Tracker Sample App

Smart wearable (HarmonyOS watch) ArkUI showcase built as a match results app with local sample data for football, basketball and volleyball. A splash screen with animated text leads to a home page (favorite team input, readiness ring, `ArcButton` "Discover"), an `ArcList` sport picker, and a results page with a team filter, card/list toggle, a slider for how many results to show, a progress ring and sport-themed colors. Part of the [Explore-In-HMOS sample catalog](https://github.com/Explore-In-HMOS/hmos-index).

## Project

| | |
|---|---|
| Platform | Smart wearable (HarmonyOS watch), `deviceTypes: ["wearable"]` |
| Language | ArkTS with ArkUI, Stage model; one `Navigation` in `pages/Index.ets` with a `navDestination` builder, `NavPathStack` shared through `@Provide('pageStack')` |
| SDK | HarmonyOS 6.0.0(20) compatible (`build-profile.json5`, no target set) |
| Bundle | `com.hmosdemos.wearable.match_results_tracker` |
| Kits | ArkUI (`ArcList`, `ArcListItem`, `ArcButton`, `Swiper`, `Slider`, `Toggle`, `Progress`, `TextInput`), Ability Kit, Performance Analysis Kit |
| Permissions | None |
| Tested on | Huawei Watch 5 |

## Layout

| Path | Role |
|---|---|
| `entry/src/main/ets/pages/Index.ets` | `Navigation` root; pushes `SplashPage` on first appear; routes `SplashPage`, `HomePage`, `SportsPage`, `MatchesPage` |
| `entry/src/main/ets/pages/splash/SplashPage.ets` | Animated title, then home |
| `entry/src/main/ets/pages/home/HomePage.ets` | Favorite team input, readiness `Progress`, `ArcButton` to `SportsPage` |
| `entry/src/main/ets/pages/sports/SportsPage.ets` | `ArcList` of sports; pushes `MatchesPage` with the `SportType` |
| `entry/src/main/ets/pages/matches/MatchesPage.ets` | Filter, card/list `Toggle`, result count `Slider`, `Progress` ring, `Swiper`, empty states, sport theming |
| `entry/src/main/ets/viewmodels/MatchesViewModel.ets` | Hard-coded `footballMatchesData`, `basketballMatchesData`, `volleyballMatchesData`; colors per sport |
| `entry/src/main/ets/viewmodels/SportsViewModel.ets` | Sport list for the picker |
| `entry/src/main/ets/models/`, `common/` | `Match`, `Sport`, `SportType` enum, sport colors |
| `entry/src/main/ets/views/index/AnimatedText.ets` | Splash text animation |
| `entry/src/main/resources/base/element/`, `dark/element/` | Strings and a light/dark color set (about 120 colors) |

## Build and run

1. Open the repository root in DevEco Studio 6.0 or later; the first sync runs `ohpm install`.
2. Signing: `signingConfigs` in `build-profile.json5` is empty on purpose. Use automatic signing or a manual profile with the watch UDID.
3. Build: `hvigorw assembleHap --mode module -p product=default`.
4. Run on a watch or the emulator: [Run on a Smart Wearable](https://github.com/Explore-In-HMOS/hmos-index/blob/main/docs/GETTING_STARTED.md#5-run-on-a-smart-wearable).

## Conventions

- Write "HarmonyOS", never "HarmonyOS NEXT" or "Harmony OS", in code, strings and docs.
- The first line of `README.md` is the catalog index note; keep it first.
- User-facing text and colors live in `resources/base/element` and `resources/dark/element`; add both light and dark colors.
- Keep layouts round-screen friendly (arc components, no rectangular outer cards).
- Never commit signing material (`*.p12`, `*.cer`, `*.p7b`).
- License: MIT, `Copyright (c) <year> Explore-In-HMOS`.
