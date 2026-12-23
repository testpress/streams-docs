---
sidebar_position: 4
---

# Watermarks

`TPStreamsSDK` supports displaying one or more **text** and **image** watermarks over video playback in both **SwiftUI** (`TPStreamPlayerView`) and **UIKit** (`TPStreamPlayerViewController`).

Watermarks are configured via `TPStreamPlayerConfigurationBuilder.setWatermarks(_:)`, which accepts `[BaseWatermarkConfig]`. Both `TextWatermarkConfig` (aliased as `WatermarkConfig`) and `ImageWatermarkConfig` conform to `BaseWatermarkConfig`.

## Quick Start

### SwiftUI

```swift
import SwiftUI
import TPStreamsSDK

struct VideoPlayerScreen: View {
    private static let watermarks: [BaseWatermarkConfig] = [
        TextWatermarkConfig(
            text: "user@example.com",
            x: 50,
            y: 50,
            color: 0xFFFFFFFF,
            textSize: 14,
            opacity: 0.4,
            animation: WatermarkAnimation(type: .pingPong, duration: 10000)
        ),
        ImageWatermarkConfig(
            source: .asset("sample-watermark"),
            width: 50,
            height: 50,
            y: 80,
            opacity: 0.9,
            showWhenControlsVisible: true,
            cornerRadius: 8,
            animation: WatermarkAnimation(type: .pingPong)
        )
    ]

    var body: some View {
        let player = TPAVPlayer(assetID: "YOUR_ASSET_ID", accessToken: "YOUR_ACCESS_TOKEN")
        let config = TPStreamPlayerConfigurationBuilder()
            .setWatermarks(Self.watermarks)
            .build()

        TPStreamPlayerView(player: player, playerViewConfig: config)
            .frame(height: 240)
    }
}
```

:::tip
When using `.bytes(Data)` in SwiftUI, store the `ImageWatermarkConfig` (or `Data`) outside `body` (e.g., `static let` or `@State`) so SwiftUI updates can short-circuit `Data` equality checks without reallocating buffers.
:::

### UIKit

```swift
import UIKit
import TPStreamsSDK

class PlayerViewController: UIViewController {
    private var playerViewController: TPStreamPlayerViewController?

    override func viewDidLoad() {
        super.viewDidLoad()

        let player = TPAVPlayer(assetID: "YOUR_ASSET_ID", accessToken: "YOUR_ACCESS_TOKEN")
        let config = TPStreamPlayerConfigurationBuilder()
            .setWatermarks([
                TextWatermarkConfig(text: "user@example.com", x: 50, y: 50),
                ImageWatermarkConfig(source: .url("https://example.com/logo.png"))
            ])
            .build()

        let vc = TPStreamPlayerViewController()
        vc.player = player
        vc.config = config
        playerViewController = vc

        addChild(vc)
        view.addSubview(vc.view)
        vc.view.frame = view.bounds
        vc.didMove(toParent: self)

        player.play()
    }
}
```

You can also update watermarks at runtime on `TPStreamPlayerViewController` by reassigning `vc.config`—setting an empty array removes all watermarks.

---

## Text Watermark (`TextWatermarkConfig`)

`TextWatermarkConfig` (also available via the `WatermarkConfig` typealias) renders a text label over the video content area.

### Parameters

| Parameter | Type | Default | Description |
| :--- | :--- | :--- | :--- |
| `text` | `String` | *(required)* | Text to display. |
| `x` | `Int64` | `0` | Horizontal position percentage (`0...100`) of the available video width. Ignored when `animation` is `.pingPong` or `.random`. |
| `y` | `Int64` | `0` | Vertical position percentage (`0...100`) of the available video height. Ignored when `animation` is `.random`. |
| `color` | `Int64` | `0xFFFFFFFF` | Text color in `0xAARRGGBB` (ARGB) format. |
| `textSize` | `Double` | `14` | Font size in points. |
| `opacity` | `Double` | `0.3` | Opacity in `0.0...1.0` (clamped). |
| `animation` | `WatermarkAnimation?` | `nil` | Optional movement animation while video is playing (`nil` = static). |

### Examples

**Static text watermark:**

```swift
TextWatermarkConfig(
    text: "user@example.com",
    x: 50,
    y: 50,
    color: 0xFFFFFFFF,
    textSize: 14,
    opacity: 0.3
)
```

**Animated text watermark (ping-pong):**

```swift
TextWatermarkConfig(
    text: "user@example.com",
    y: 80,
    color: 0xFFFF0000,
    textSize: 18,
    opacity: 0.5,
    animation: WatermarkAnimation(type: .pingPong, duration: 10000)
)
```

**Randomly jumping text watermark:**

```swift
TextWatermarkConfig(
    text: "random-id",
    color: 0xFF00FF00,
    textSize: 14,
    opacity: 0.6,
    animation: WatermarkAnimation(type: .random, duration: 4000)
)
```

:::note
Text watermarks automatically respect the bottom subtitle band when captions are enabled and a subtitle track is active.
:::

---

## Image Watermark (`ImageWatermarkConfig`)

`ImageWatermarkConfig` displays a static image or animated GIF over the video content area.

### Image Sources (`ImageWatermarkSource`)

| Case | Description |
| :--- | :--- |
| `.url(String)` | Remote image URL fetched via `URLSession` and cached in memory (`NSCache`). |
| `.asset(String, bundle: Bundle = .main)` | Asset catalog image name or file path relative to the bundle's resources (supports animated GIF files in bundle resources). |
| `.bytes(Data)` | Raw encoded image bytes (PNG, JPEG, GIF, etc.), decoded off the main thread and cached by SHA-256 key. |

### Parameters

| Parameter | Type | Default | Description |
| :--- | :--- | :--- | :--- |
| `source` | `ImageWatermarkSource` | *(required)* | Image source (`.url`, `.asset`, or `.bytes`). Convenience `init(imageUrl:...)` is also available and maps to `.url(imageUrl)`. |
| `width` | `Double` | `48` | Display width in points (clamped to `>= 0`). |
| `height` | `Double` | `48` | Display height in points (clamped to `>= 0`). |
| `x` | `Int64` | `92` | Horizontal position percentage (`0...100`, clamped). Ignored when `animation` is `.pingPong` or `.random`. |
| `y` | `Int64` | `88` | Vertical position percentage (`0...100`, clamped). Ignored when `animation` is `.random`. |
| `opacity` | `Double` | `1.0` | Opacity in `0.0...1.0` (clamped). |
| `showWhenControlsVisible` | `Bool` | `false` | When `false`, fades out while player controls are visible. Set to `true` to keep it visible. |
| `cornerRadius` | `Double` | `0` | Corner radius in points applied to the displayed image rect (clamped to half the shorter displayed side; negative/non-finite values are treated as `0`). |
| `animation` | `WatermarkAnimation?` | `nil` | Optional movement animation while video is playing (`nil` = static). |

### Examples

**From a remote URL:**

```swift
ImageWatermarkConfig(
    imageUrl: "https://example.com/logo.png",
    width: 48,
    height: 48,
    x: 92,
    y: 88,
    opacity: 0.9
)
```

**From an Asset Catalog or Bundle resource (e.g., PNG or animated GIF):**

```swift
ImageWatermarkConfig(
    source: .asset("sample-watermark"),
    width: 50,
    height: 50,
    y: 80,
    opacity: 0.9,
    showWhenControlsVisible: true,
    cornerRadius: 8,
    animation: WatermarkAnimation(type: .pingPong)
)
```

**From raw `Data` bytes:**

```swift
ImageWatermarkConfig(
    source: .bytes(imageData),
    width: 64,
    height: 64,
    x: 10,
    y: 10,
    opacity: 0.8,
    cornerRadius: 12
)
```

---

## Animations (`WatermarkAnimation`)

Both text and image watermarks share `WatermarkAnimation`:

```swift
WatermarkAnimation(type: WatermarkAnimationType, duration: Int64 = 10000)
```

- **`.pingPong`**: Moves horizontally from the left edge to the right edge and back continuously.
  - `duration`: One-way sweep duration in milliseconds (minimum `100` ms; default `10000` ms).
  - `x` is ignored; `y` controls vertical placement.
- **`.random`**: Periodically moves to a random position inside the video area.
  - `duration`: Dwell interval in milliseconds between moves (minimum `100` ms; default `10000` ms).
  - Both `x` and `y` are ignored.

### Playback Sync & Layering

- **Play/Pause Sync:** Watermark movement animations pause automatically when video playback pauses and resume from the same phase when playback resumes.
- **Z-Order:** When multiple watermarks overlap, **earlier entries in the `setWatermarks([...])` array render on top** of later entries.
- **Error Logging:** Invalid image URLs, failed network requests, non-2xx HTTP responses, and undecodable image payloads are logged to the console with the `[ImageWatermark]` prefix.
