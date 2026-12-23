---
sidebar_position: 4
---

# Watermarks

`TPStreamsPlayerView` supports overlaying one or more **text** and **image** watermarks over the active video area (`exo_content_frame`).

## Quick Start

Use `setWatermarks()` on `TPStreamsPlayerView` to apply watermarks and `clearWatermarks()` to remove them:

```kotlin
playerView.setWatermarks(
    listOf(
        TextWatermarkConfig(
            text = "user@example.com",
            x = 10,
            y = 10,
            opacity = 0.4f
        ),
        ImageWatermarkConfig(
            imageUrl = "https://example.com/logo.png",
            width = 64,
            height = 32,
            x = 92,
            y = 88
        )
    )
)

// Remove all active watermarks
playerView.clearWatermarks()
```

:::note
Calling `setWatermarks(...)` replaces all currently displayed watermarks. Cached static bitmaps on `TPStreamsPlayerView` are automatically reused across calls when the image source and display size match.
:::

---

## Positioning & Layout

- Both `TextWatermarkConfig` and `ImageWatermarkConfig` implement `BaseWatermarkConfig`, which provides `x`, `y`, and `opacity`.
- Watermarks are placed inside `exo_content_frame` (`AspectRatioFrameLayout`), so coordinates are relative to the rendered video frame rather than the outer player container.
- `x` and `y` are percentages from `0` to `100` (`0, 0` is top-left, `50, 50` is centered, `100, 100` is bottom-right).
- Watermark views are non-clickable and non-focusable, so they do not intercept touch or D-pad events.

---

## Text Watermark (`TextWatermarkConfig`)

`WatermarkConfig` is retained as a `typealias` for `TextWatermarkConfig` for backward compatibility.

### Parameters

| Property | Type | Default | Constraints / Notes |
| :--- | :--- | :--- | :--- |
| `text` | `String` | *(required)* | Must not be blank. |
| `x` | `Int` | `0` | Horizontal position percentage (`0..100`). Ignored when `WatermarkAnimationType.RANDOM` is used. |
| `y` | `Int` | `0` | Vertical position percentage (`0..100`). Ignored when `WatermarkAnimationType.RANDOM` is used. |
| `color` | `Int` | `Color.WHITE` | Android color int (e.g., `Color.WHITE`, `0x80FFFFFF.toInt()`). |
| `textSize` | `Float` | `14f` | Font size in `sp`. |
| `opacity` | `Float` | `0.3f` | Alpha from `0.0f` (transparent) to `1.0f` (opaque). |
| `animation` | `WatermarkAnimation?` | `null` | Optional movement animation during playback. |

### Behavior

- **Visibility:** Always visible once attached, regardless of whether player controls are shown.
- **Animation state:** Movement runs while the video is playing and pauses when playback is paused, ended (`Player.STATE_ENDED`), or the view is detached.

### Example

```kotlin
val textWatermark = TextWatermarkConfig(
    text = "ID: 98421 • 192.168.1.1",
    x = 50,
    y = 90,
    color = Color.YELLOW,
    textSize = 12f,
    opacity = 0.35f,
    animation = WatermarkAnimation(
        type = WatermarkAnimationType.RANDOM,
        duration = 8_000L
    )
)

playerView.setWatermarks(listOf(textWatermark))
```

---

## Image Watermark (`ImageWatermarkConfig`)

Supports static images (PNG, JPEG, WebP, etc.) and animated GIFs from a remote URL, an app asset, or raw encoded bytes.

### Constructors

**Remote URL:**

```kotlin
ImageWatermarkConfig(
    imageUrl = "https://example.com/watermark.png",
    width = 48,
    height = 48,
    x = 92,
    y = 88,
    opacity = 1.0f,
    showWhenControlsVisible = false,
    cornerRadius = 0f,
    source = null,
    animation = null
)
```

**Local source:**

```kotlin
ImageWatermarkConfig(
    source = ImageWatermarkSource.Asset("watermark.png"),
    width = 48,
    height = 48,
    x = 92,
    y = 88,
    opacity = 1.0f,
    showWhenControlsVisible = false,
    cornerRadius = 0f,
    animation = null
)
```

:::caution
Supply **either** a non-blank `imageUrl` (with `source = null`) **or** a `source` (with `imageUrl = ""`). Passing both or neither throws an `IllegalArgumentException`.
:::

### Parameters

| Property | Type | Default | Constraints / Notes |
| :--- | :--- | :--- | :--- |
| `imageUrl` | `String` | *(required in URL constructor)* | Image URL (PNG recommended for transparency). Must be empty when `source` is provided. Downloads are capped at **10 MiB** with 5s connect/read timeouts. |
| `source` | `ImageWatermarkSource?` | `null` | Local image source (`Asset` or `Bytes`). |
| `width` | `Int` | `48` | Container width in `dp`. Must be `> 0`. |
| `height` | `Int` | `48` | Container height in `dp`. Must be `> 0`. |
| `x` | `Int` | `92` | Horizontal position percentage (`0..100`). Ignored for `RANDOM` animation. |
| `y` | `Int` | `88` | Vertical position percentage (`0..100`). Ignored for `RANDOM` animation. |
| `opacity` | `Float` | `1.0f` | Alpha from `0.0f` to `1.0f`. |
| `showWhenControlsVisible` | `Boolean` | `false` | When `false`, fades out (`150ms`) while player controls are visible. |
| `cornerRadius` | `Float` | `0f` | Corner radius in `dp`, applied to the displayed image bounds and clamped to half of the shorter displayed side. Negative or non-finite values are treated as `0`. |
| `animation` | `WatermarkAnimation?` | `null` | Optional movement animation during playback. |

### Local Sources (`ImageWatermarkSource`)

- **`ImageWatermarkSource.Asset(path: String)`** — Loads an image relative to the app's `assets/` directory (`path` must not be blank).
  ```kotlin
  ImageWatermarkConfig(
      source = ImageWatermarkSource.Asset("watermarks/brand.png"),
      width = 80,
      height = 32
  )
  ```
- **`ImageWatermarkSource.Bytes(bytes: ByteArray)`** — Uses encoded image bytes in memory (must not be empty). Copies the byte array defensively and compares instances by byte content.
  ```kotlin
  ImageWatermarkConfig(
      source = ImageWatermarkSource.Bytes(pngByteArray),
      width = 48,
      height = 48,
      cornerRadius = 8f
  )
  ```

### Behavior & Caching

- **Scaling:** Images use `ImageView.ScaleType.FIT_CENTER` inside the `width` × `height` `dp` box and are downsampled when decoding large images.
- **GIF support:** Animated GIFs (`GIF87a` / `GIF89a`) animate on **Android 9 (API 28) and later**, and display as a static frame on older versions. GIF animation pauses when hidden by controls or when the view is detached.
- **Controls visibility:** By default (`showWhenControlsVisible = false`), image watermarks fade out when player controls appear and fade back in when controls hide. Set `showWhenControlsVisible = true` to keep the watermark visible over controls.
- **Caching:** Decoded static bitmaps are cached in an `LruCache` on `TPStreamsPlayerView` keyed by source and target pixel dimensions. Animated GIFs bypass the bitmap cache.

---

## Animations (`WatermarkAnimation`)

Both text and image watermarks support movement during playback via `WatermarkAnimation`:

```kotlin
data class WatermarkAnimation(
    val type: WatermarkAnimationType,
    val duration: Long = 10_000L // Minimum effective duration: 100ms
)
```

| Type | Behavior |
| :--- | :--- |
| `WatermarkAnimationType.PING_PONG` | Moves horizontally back and forth across the video width at the configured `y` position. `duration` is the one-way sweep time. |
| `WatermarkAnimationType.RANDOM` | Jumps to a new random `(x, y)` position within the active video area every `duration` ms. Configured `x` and `y` are ignored. |

---

## Java Usage

All config constructors use `@JvmOverloads`, so optional trailing parameters can be omitted in Java:

```java
playerView.setWatermarks(Arrays.asList(
    new TextWatermarkConfig("user-123", 10, 10),
    new ImageWatermarkConfig(
        new ImageWatermarkSource.Asset("logo.png"),
        48,
        48
    )
));
```
