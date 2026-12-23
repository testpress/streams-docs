---
sidebar_position: 4
---

# Watermarks

`tpstreams_player_sdk` supports overlaying one or more **text** and **image** watermarks on the video player using `TPStreamsPlayerController.setWatermarks(...)`.

Each item in the list (`BaseWatermarkConfig`) creates an independent watermark overlay. Calling `setWatermarks(...)` replaces any previously configured watermarks.

```dart
await _controller.setWatermarks([
  TextWatermarkConfig(
    text: 'user@example.com',
    x: 10,
    y: 20,
    opacity: 0.5,
  ),
  ImageWatermarkConfig.asset(
    'assets/sample-watermark.png',
    width: 50,
    height: 50,
    y: 80,
    opacity: 0.9,
    showWhenControlsVisible: true,
    cornerRadius: 8,
    animation: WatermarkAnimation(
      type: WatermarkAnimationType.random,
      duration: 4000,
    ),
  ),
]);
```

To remove all watermarks and release their resources:

```dart
await _controller.clearWatermarks();
// Equivalent to: await _controller.setWatermarks([]);
```

---

## Text Watermark (`TextWatermarkConfig`)

`TextWatermarkConfig` displays a text overlay over the active video area. `WatermarkConfig` is retained as a `typedef` alias for `TextWatermarkConfig`.

### Constructor

```dart
TextWatermarkConfig({
  required String text,
  int x = 0,
  int y = 0,
  int color = 0xFFFFFFFF,
  double textSize = 14.0,
  double opacity = 0.3,
  WatermarkAnimation? animation,
})
```

### Parameters

| Parameter | Type | Default | Description |
| :--- | :--- | :--- | :--- |
| `text` | `String` | *(required)* | Text string to render. |
| `x` | `int` | `0` | Horizontal position percentage (`0`–`100`) within the active video area. Ignored when `animation` uses `pingPong` or `random`. |
| `y` | `int` | `0` | Vertical position percentage (`0`–`100`) within the active video area. Ignored when `animation` uses `random`. |
| `color` | `int` | `0xFFFFFFFF` | Text color as a 32-bit ARGB integer (e.g., `0xFFFF0000` for opaque red). |
| `textSize` | `double` | `14.0` | Font size in SP (Android) / points (iOS). |
| `opacity` | `double` | `0.3` | Opacity from `0.0` (transparent) to `1.0` (fully opaque). |
| `animation` | `WatermarkAnimation?` | `null` | Optional playback-aware movement configuration. |

### Examples

**Static text watermark:**

```dart
TextWatermarkConfig(
  text: 'student@example.com',
  x: 10,
  y: 90,
  color: 0xFFFFFFFF,
  textSize: 14.0,
  opacity: 0.4,
)
```

**Animated text watermark:**

```dart
TextWatermarkConfig(
  text: '© TPStreams',
  y: 50,
  opacity: 0.9,
  animation: WatermarkAnimation(
    type: WatermarkAnimationType.pingPong,
    duration: 10000,
  ),
)
```

---

## Image Watermark (`ImageWatermarkConfig`)

`ImageWatermarkConfig` displays an image overlay (PNG, JPEG, or GIF) over the active video area.

- **Animated GIFs:** Play automatically on Android 9+ (API 28+) and iOS. Older Android versions display a static frame.
- **Caching:** Decoded images are cached per player view across `setWatermarks(...)` calls when the source and display size match.
- **Offline playback:** Use `ImageWatermarkConfig.asset(...)` or `ImageWatermarkConfig.bytes(...)` so the watermark does not depend on network availability. When using `.bytes(...)`, downscale large images beforehand since the full byte payload is sent across the platform channel on each `setWatermarks(...)` call.
- **Corner radius:** Keeps the image aspect-fit (`FIT_CENTER` / `scaleAspectFit`) and clamps `cornerRadius` to half of the displayed image's shorter side.

### Constructors

**1. Remote URL (`ImageWatermarkConfig`)**

```dart
ImageWatermarkConfig({
  required String imageUrl,
  int width = 48,
  int height = 48,
  int x = 92,
  int y = 88,
  double opacity = 1.0,
  bool showWhenControlsVisible = false,
  double cornerRadius = 0.0,
  WatermarkAnimation? animation,
})
```

```dart
ImageWatermarkConfig(
  imageUrl: 'https://example.com/logo.png',
  width: 50,
  height: 50,
  x: 92,
  y: 88,
  opacity: 0.9,
  showWhenControlsVisible: true,
  cornerRadius: 8.0,
)
```

**2. Bundled Flutter Asset (`ImageWatermarkConfig.asset`)**

Declare the asset in your app's `pubspec.yaml`:

```yaml
flutter:
  assets:
    - assets/sample-watermark.png
```

```dart
ImageWatermarkConfig.asset(
  String assetPath, {
  int width = 48,
  int height = 48,
  int x = 92,
  int y = 88,
  double opacity = 1.0,
  bool showWhenControlsVisible = false,
  double cornerRadius = 0.0,
  WatermarkAnimation? animation,
})
```

```dart
ImageWatermarkConfig.asset(
  'assets/sample-watermark.png',
  width: 50,
  height: 50,
  y: 80,
  opacity: 0.9,
  showWhenControlsVisible: true,
  cornerRadius: 8.0,
  animation: WatermarkAnimation(
    type: WatermarkAnimationType.random,
    duration: 4000,
  ),
)
```

**3. Encoded Image Bytes (`ImageWatermarkConfig.bytes`)**

Useful when loading image data from disk, encrypted storage, or in-memory generation:

```dart
ImageWatermarkConfig.bytes(
  Uint8List bytes, {
  int width = 48,
  int height = 48,
  int x = 92,
  int y = 88,
  double opacity = 1.0,
  bool showWhenControlsVisible = false,
  double cornerRadius = 0.0,
  WatermarkAnimation? animation,
})
```

```dart
import 'dart:typed_data';

final Uint8List imageBytes = await loadWatermarkBytes();

ImageWatermarkConfig.bytes(
  imageBytes,
  width: 50,
  height: 50,
  x: 92,
  y: 88,
  opacity: 0.9,
  showWhenControlsVisible: true,
  cornerRadius: 8.0,
  animation: WatermarkAnimation(
    type: WatermarkAnimationType.pingPong,
    duration: 8000,
  ),
)
```

### Parameters & Validation

| Parameter | Type | Default | Constraints / Notes |
| :--- | :--- | :--- | :--- |
| `imageUrl` | `String` | *(required in default ctor)* | HTTPS URL of the image. Must not be blank. |
| `assetPath` | `String` | *(required in `.asset` ctor)* | Flutter asset path from `pubspec.yaml`. Must not be blank. |
| `bytes` | `Uint8List` | *(required in `.bytes` ctor)* | Encoded image bytes (PNG, JPEG, GIF). Must not be empty. A defensive copy is stored. |
| `width` | `int` | `48` | Width in logical pixels / dp. Must be `> 0`. |
| `height` | `int` | `48` | Height in logical pixels / dp. Must be `> 0`. |
| `x` | `int` | `92` | Horizontal position percentage (`0`–`100`). |
| `y` | `int` | `88` | Vertical position percentage (`0`–`100`). |
| `opacity` | `double` | `1.0` | Opacity from `0.0` (transparent) to `1.0` (opaque). |
| `showWhenControlsVisible` | `bool` | `false` | When `false`, hides while player controls are visible. When `true`, stays visible. |
| `cornerRadius` | `double` | `0.0` | Corner radius in logical pixels / dp. Negative/non-finite values are treated as `0`; clamped to half the shorter displayed side. |
| `animation` | `WatermarkAnimation?` | `null` | Optional playback-aware movement configuration. |

---

## Watermark Animation (`WatermarkAnimation`)

`WatermarkAnimation` drives playback-aware movement for both `TextWatermarkConfig` and `ImageWatermarkConfig`. Movement pauses when video playback pauses and resumes when playback resumes.

### Constructor

```dart
WatermarkAnimation({
  required WatermarkAnimationType type,
  int duration = 10000,
})
```

### Parameters

| Parameter | Type | Default | Description |
| :--- | :--- | :--- | :--- |
| `type` | `WatermarkAnimationType` | *(required)* | Movement pattern (`pingPong` or `random`). |
| `duration` | `int` | `10000` | Cycle duration in milliseconds (minimum `100`ms). |

### `WatermarkAnimationType`

| Value | Behavior | Position Behavior |
| :--- | :--- | :--- |
| `WatermarkAnimationType.pingPong` | Moves horizontally back and forth across the active video area. | Uses configured `y`; `x` is ignored. |
| `WatermarkAnimationType.random` | Periodically relocates the watermark to random `(x, y)` coordinates within the active video area. | Both `x` and `y` are ignored. |

---

## Complete Example

```dart
TPStreamsPlayer(
  assetId: 'your_asset_id',
  accessToken: 'your_access_token',
  onPlayerCreated: (controller) {
    controller.setWatermarks([
      TextWatermarkConfig(
        text: '© Testpress',
        y: 50,
        opacity: 0.9,
        animation: WatermarkAnimation(
          type: WatermarkAnimationType.pingPong,
          duration: 10000,
        ),
      ),
      ImageWatermarkConfig.asset(
        'assets/sample-watermark.png',
        width: 50,
        height: 50,
        y: 80,
        opacity: 0.9,
        showWhenControlsVisible: true,
        cornerRadius: 8,
        animation: WatermarkAnimation(
          type: WatermarkAnimationType.random,
          duration: 4000,
        ),
      ),
    ]);
  },
)
```
