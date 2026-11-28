# Windows Mobile Home

**English** | [Русский](README_RU.md)

An independent project dedicated to preserving the history of mobile interfaces: visual design, home screen organization, widgets and animations from launchers of different eras. We recreate these interfaces as functional Android home screens so they can still be used on modern devices.

The project does not emulate Windows Mobile or run old Windows CE applications. These are new implementations inspired by Windows Mobile Today, Sony Ericsson Xperia X1/X2, Samsung Omnia II TouchWiz, and SPB Mobile Shell / Shell 3D.

**Current development version: 0.4.17.** [Downloads and releases](https://github.com/poul8699/WindowsMobileHome/releases) · [Report an issue](https://github.com/poul8699/WindowsMobileHome/issues)

## Downloads

| Application | Version | Release |
| --- | --- | --- |
| Windows Mobile Home | 0.4.17 | [APK and SHA-256](https://github.com/poul8699/WindowsMobileHome/releases/tag/v0.4.17) |
| Windows Media Player Mobile | 0.2.2 | [APK and SHA-256](https://github.com/poul8699/WindowsMobileHome/releases/tag/wmp-v0.2.2) |

Windows Media Player Mobile is a separate application within the project. The launcher interacts with it through music widgets; third-party players are supported through Android MediaSession, subject to available permissions. Installing the player is optional for using the home screen.

Both releases are prereleases. APKs are supplied by the project author; publication does not establish compatibility with every Android device.

## Gallery

The gallery contains 38 images of interfaces and assets. Source-based reconstructions, browser test captures and historical thumbnails are identified separately; they are not substitutes for Android device screenshots.

### Windows Mobile

Eight classic themes. Reconstructions based on the 0.4.17 source, using the original graphics and colors.

<img src="gallery/wm-green.jpg" width="180" alt="Green"> | <img src="gallery/wm-turquoise.jpg" width="180" alt="Turquoise"> | <img src="gallery/wm-red.jpg" width="180" alt="Red"> | <img src="gallery/wm-blue.jpg" width="180" alt="Blue">
:---: | :---: | :---: | :---:
Green | Turquoise | Red | Blue

<img src="gallery/wm-gray.jpg" width="180" alt="Gray / black"> | <img src="gallery/wm-blue-classic.jpg" width="180" alt="Blue Classic"> | <img src="gallery/wm-blue-light.jpg" width="180" alt="Blue Light"> | <img src="gallery/wm-white.jpg" width="180" alt="White Classic">
:---: | :---: | :---: | :---:
Gray / black | Blue Classic | Blue Light | White Classic

### Samsung Home / TouchWiz 2.0

Source-based reconstructions of the three home screens, wallpaper options and Omnia II menu.

<img src="gallery/samsung-home-green.jpg" width="180" alt="Home · Green Smoke"> | <img src="gallery/samsung-calendar.jpg" width="180" alt="Calendar and notifications"> | <img src="gallery/samsung-music.jpg" width="180" alt="Clock and music"> | <img src="gallery/samsung-home-lake.jpg" width="180" alt="Home · Lake">
:---: | :---: | :---: | :---:
Home · Green Smoke | Calendar and notifications | Clock and music | Home · Lake

<img src="gallery/samsung-home-sunset.jpg" width="180" alt="Home · Sunset"> | <img src="gallery/samsung-home-coast.jpg" width="180" alt="Home · Coast"> | <img src="gallery/samsung-menu.jpg" width="180" alt="Main menu">
:---: | :---: | :---:
Home · Sunset | Home · Coast | Main menu

### Xperia X2

Bundled panel thumbnails; some show earlier designs.

<img src="gallery/tilewave.jpg" width="180" alt="TileWave"> | <img src="gallery/today.jpg" width="180" alt="Windows Mobile Today"> | <img src="gallery/city.jpg" width="180" alt="Pixel City"> | <img src="gallery/night.jpg" width="180" alt="Pixel City legacy">
:---: | :---: | :---: | :---:
TileWave | Windows Mobile Today | Pixel City | Pixel City legacy

<img src="gallery/growing.jpg" width="180" alt="Growing Panel"> | <img src="gallery/slideview.jpg" width="180" alt="SlideView">
:---: | :---:
Growing Panel | SlideView

### SPB Shell 3D

Captures from the SPB browser test mode with demo data.

<img src="gallery/spb-color-home.jpg" width="180" alt="Color Glass"> | <img src="gallery/spb-black-home.jpg" width="180" alt="Black Glossy"> | <img src="gallery/spb-blue-home.jpg" width="180" alt="Blue"> | <img src="gallery/spb-steel-home.jpg" width="180" alt="Steel">
:---: | :---: | :---: | :---:
Color Glass | Black Glossy | Blue | Steel

<img src="gallery/spb-professional-home.jpg" width="180" alt="Professional"> | <img src="gallery/spb-natural-home.jpg" width="180" alt="Natural"> | <img src="gallery/spb-black-classic.jpg" width="180" alt="Black"> | <img src="gallery/spb-carousel.jpg" width="180" alt="3D carousel">
:---: | :---: | :---: | :---:
Professional | Natural | Black | 3D carousel

<img src="gallery/spb-weather.jpg" width="180" alt="Weather"> | <img src="gallery/spb-people.jpg" width="180" alt="Contacts"> | <img src="gallery/spb-clock.jpg" width="180" alt="Clock"> | <img src="gallery/spb-programs.jpg" width="180" alt="Programs">
:---: | :---: | :---: | :---:
Weather | Contacts | Clock | Programs

### Xperia X1 and Pixel City

Original theme graphics, not screenshots.

<img src="gallery/x1-sony1.jpg" width="180" alt="Sony Ericsson 1"> | <img src="gallery/x1-sony2.jpg" width="180" alt="Sony Ericsson 2"> | <img src="gallery/x1-today.jpg" width="180" alt="Microsoft Today"> | <img src="gallery/pixel-day.jpg" width="180" alt="Pixel City · Day">
:---: | :---: | :---: | :---:
Sony Ericsson 1 | Sony Ericsson 2 | Microsoft Today | Pixel City · Day

<img src="gallery/pixel-night.jpg" width="180" alt="Pixel City · Night">
:---:
Pixel City · Night


## Themes and supported interfaces (12)

Available themes:

- Five classic color schemes: green, turquoise, red, blue and gray/black.
- Windows Mobile Blue — Classic, Blue — Light and White — Classic.
- Sony Ericsson Xperia X1 (2008) and Xperia X2 (2009), with their own panels.
- Samsung TouchWiz 2.0 — Omnia II I8000 (2009): home screens, Widget Manager, Main menu, lock screen and 3D Media Gate.
- SPB Shell 3D 0.10 as a standalone theme, an X2 panel or an alternative home screen for other themes.

## Xperia X1 and X2

X-Panels recreates the idea of switching between independent interfaces rather than simply changing the wallpaper.

- X1: Microsoft Today, Sony Ericsson 1/2, 3D Fish, Media Xperience, XPERIA Media Player, Google and two custom panels.
- X2: TileWave, YouTube, Telegram, Growing Panel, Pixel City, Windows Mobile Today, Google, Pixel City (legacy), SlideView and SPB Shell 3D.
- Panel Manager, scheduled panel switching, weather city selection, and day/night lighting settings for Pixel City.
- SlideView: call history, messages, calendar, media and panels; assign apps to the relevant sections.

## Samsung Home / TouchWiz 2.0

A separate home screen inspired by the Samsung Omnia II: three swipeable desktops, clocks, calendar, notifications, music widget, shortcut bar and Widget Manager. Traditional graphic elements, the application menu style and wallpaper options are retained. 3D Media Gate is implemented as a six-sided cube for media and applications.

## TileWave — a three-dimensional interface

Tiles with animated geometry and configurable internal lighting.

- Split bottom area: four independent blocks instead of one large RSS tile.
- Smooth pulsing and changing relief; adjustable height, thickness variation and overall thickness from 100% to 400%.
- Background pulse speed from 10% to 100%; relief variation and pulsing are disabled in the calculator.
- Continuous glow and a bright inner core within the colored layer, with separate color, saturation, brightness, contrast and thickness controls.
- Sparks and waves triggered by touch, charging, notifications and periodic events; independently configurable and optional effects.
- Stable row occlusion order, zoom animations and interfaces that fade in from darkness.

## SPB Shell 3D

Home screens with a three-dimensional carousel, widgets and gestures.

- Horizontal carousel rotation, vertical tilt limited to ±45°, and two-finger rotation around the third axis.
- Select a desktop with smooth alignment, zoom and transition to the live interface.
- Color Glass — saturated, colorful glossy panels; Black Glossy — dark glossy styling.
- Add, rename, rearrange and remove panels, use folders and widgets; icon scale from 70% to 135%.
- Clocks, weather, photos, contacts, applications, globe and music widget.
- Shared icon packs with the main launcher, avoiding duplicate storage of 3,332 images.

## Personalization and profiles

Customization covers the layout and geometry of the interface as well as color.

- Top or bottom shortcut bar, configurable row count, icon scale and custom shortcuts.
- Seven bundled icon packs: Magnum Dark, Cyclop 3G, Sony Ericsson, Vista, XP, Retribution and Icon Pac 2; support for discoverable external packs.
- Custom wallpapers, Android system wallpapers, additional layers, PNG frames, Start flag, panel color and opacity, highlights and glow.
- Theme FX — decorative frame elements and actions; separate appearance settings.
- Profiles: save, duplicate, restore, import and export `.wmprofile.zip` files.
- Automatic, portrait and landscape orientation; separate geometry settings.

## Multimedia and everyday use

Android applications remain accessible through the familiar retro interface.

- Start menu, application list, settings, search, shortcuts and games section.
- Analog and digital clocks, music widget, four photos, shortcut bar and YouTube video widget.
- Control the project's Windows Media Player and third-party players via Android MediaSession; notification access may be required.
- Music controls without necessarily opening the player window; support depends on the available media session and playback state.
- Import game shortcuts from a selected Nova Launcher backup; this does not install the games themselves.

## Implementation

- **Windows Mobile Today and Xperia:** a custom Android implementation in Java. Historical screen layouts and appearance are recreated using graphical assets; shortcuts, calendar and system actions are adapted to Android.
- **Samsung Home:** desktops and menus are implemented in the main Android interface. 3D Media Gate uses separate six-face geometry, quaternion rotation and perspective projection (`OmniaCube3D`).
- **SPB:** our SPB 0.10 web implementation (HTML/CSS/JavaScript) is integrated through a local WebView (`SpbDesktop`). `SpbBridge` connects it to Android, while `SpbNativeRing` draws the carousel on a hardware-accelerated Canvas using cached textures and perspective matrices. The original SPB binary is not being executed on Android.
- **Shared assets:** seven icon packs are stored once and used by both the main launcher and SPB. Appearance settings and profiles are kept separate from assets.
- **System integration:** the app registers as an Android HOME application. Music player integration uses media sessions and the project's WMP communication mechanism. Available features depend on permissions and Android version.

## Performance

Rendering and effects settings include:

- Cached tile fronts, combined side layers, lightweight glow and simplified geometry.
- Configurable idle frame rate of 15–30 FPS, economical TileWave motion mode and the option to disable expensive effects.
- Cached SPB carousel textures, hardware rendering and suspension of the main launcher's background rendering while SPB is active.
- Actual FPS and heat depend on the device; version 0.4.17 has not yet been confirmed by device testing.

## Installation and building

The build manifest specifies Android 6.0 (API 23) as the minimum version and target SDK 32. Compatibility of individual features depends on the system version.

Ready-to-install APKs are available from [GitHub Releases](https://github.com/poul8699/WindowsMobileHome/releases). These are prerelease builds.

1. Download the APK for the desired application from Releases.
2. Allow installation from the selected Android source if prompted.
3. Install the APK and choose Windows Mobile Home as your home application.
4. To update, install the APK over the previous version with the same signing certificate, without uninstalling the app.

Local development uses the Windows builder `BUILD_APK.cmd`, JDK 17+ and the Android SDK. Application source code and signing keys are not included in the documentation package.

## Development status

Version 0.4.17 includes a smooth transition out of the SPB carousel, a vertical tilt limit and improved Color Glass styling. Android device testing is still needed.

This is an unofficial project unaffiliated with Microsoft, Sony Ericsson, Samsung or SPB. Names identify historical interfaces. Third-party materials belong to their respective rights holders; distribution terms for resources and source code require separate review.
