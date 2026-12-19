# AntiGem Themes (Reusable Pack)

Standalone, drop-in collection of all **44 built-in themes** (**15 Light** + **29 Dark**) and **18 procedural Canvas illustrated wallpapers** (**7 Light** + **11 Dark**) extracted from [AntiGem](https://github.com/antigem/antigem) — ready to reuse across **Jetpack Compose**, **Web / CSS**, **Flutter**, or any other project.

## What's Inside

- `compose/src/main/java/com/sachinmandawi/themes/`
  - `ThemeCatalog.kt` — Complete `ThemeSpec` definitions for all 44 themes, WCAG contrast helpers (`contrast`, `pickOn`), `toPalette()`, and Material 3 `toColorScheme()`
  - `ThemeArt.kt` — All 18 code-drawn Canvas wallpapers using Frame-1 GPU `drawWithCache` + `Offscreen` `graphicsLayer` (`Modifier.themeCardWallpaper`, `Modifier.themeScreenWallpaper`)
  - `ThemeHost.kt` — `ThemeMode` (`SYSTEM`, `LIGHT`, `DARK`, `MATERIAL`), `ThemePreferences`, `AppThemePalette`, `AppThemeMeta`, and `AppThemeHost` (includes Android 12+ Material You dynamic color support)
  - `ThemeGallery.kt` — Ready-to-use `ThemesGalleryContent` 2-column live preview picker with mode cards
- `data/themes.json` — All 44 themes with exact hex tokens for cross-platform reuse (Flutter, React Native, Python, Electron, etc.)
- `data/themes.css` — All 44 themes exported as `[data-theme="..."]` CSS custom properties

## Quick Start (Jetpack Compose)

1. Copy the 4 Kotlin files from `compose/src/main/java/com/sachinmandawi/themes/` into your app module (and adjust the `package` line if desired).
2. Ensure your module has Jetpack Compose BOM (`2024.12.01+` / Compose UI `1.7+`), Material 3, and `material-icons-extended`.
3. Wrap your root UI in `AppThemeHost`:

```kotlin
val themePrefs = remember { ThemePreferences(context) }
val selection by themePrefs.selection.collectAsStateWithLifecycle()

AppThemeHost(
    themeMode = selection.mode,
    lightThemeId = selection.lightThemeId,
    darkThemeId = selection.darkThemeId
) {
    val c = AppThemePalette
    val meta = AppThemeMeta
    val wallpaperMod = if (meta.hasArt) {
        Modifier.themeScreenWallpaper(meta.themeId, c.bg)
    } else {
        Modifier
    }

    Box(Modifier.fillMaxSize().background(c.bg).then(wallpaperMod)) {
        // Use Color.Transparent on top bars / page roots and c.surface.copy(alpha = 0.88f) on cards
        // so illustrated wallpapers remain visible edge-to-edge.
    }
}
```

4. Drop in the gallery picker anywhere in Settings:

```kotlin
ThemesGalleryContent(
    themeMode = selection.mode,
    lightThemeId = selection.lightThemeId,
    darkThemeId = selection.darkThemeId,
    onSetThemeMode = themePrefs::setMode,
    onSelectTheme = themePrefs::selectTheme
)
```

## Included Themes (44)

### Light (15)
- **Plain (8)**: Porcelain *(default)*, Lavender, Sky, Sakura, Mint, Linen, Paper, Solarized Light
- **Illustrated Wallpapers (7)**: Mountain Mist, Sunny Sky, Green Meadow, Seaside, Desert Dawn, Lavender Fields, Autumn Leaves

### Dark (29)
- **Plain (18)**: Discord *(default)*, Obsidian, Midnight Aurora, Graphite, Midnight, High Contrast, Amber Night, Mocha, Neon City, Aurora, Nord, Dracula, Velvet, Deep Ocean, Ember, Forest, Sunset, Solarized Dark
- **Illustrated Wallpapers (11)**: Starry Night, Nebula, Moonlit Lake, Ocean Dusk, Firefly Forest, Dune Night, Neon Skyline, Deep Sea, Ember Peaks, Winter Night, Twilight Peaks

## Attribution & License

Derived from the theme system and procedural Canvas artwork of **[antigem/antigem](https://github.com/antigem/antigem)**.
Licensed under the **GNU General Public License v3.0 (GPL-3.0)** — see [LICENSE](LICENSE).
