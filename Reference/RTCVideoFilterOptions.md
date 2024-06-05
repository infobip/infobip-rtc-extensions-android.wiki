- [`static RTCVideoFilterOptions.Builder builder()`](#builder)
- [`RTCVideoFilterMode getMode()`](#get-mode)
- [`int getFps()`](#get-fps)
- [`Bitmap getVirtualBackground()`](#get-virtual-background)
- [`float getBlurRadius`](#get-blur-radius)
- [`static class Builder`](#builder-class)

\
\
<a name="builder"></a>

## `builder()`

### Description

This method creates a builder instance used to construct a new instance of `RTCVideoFilterOptions`.

### Arguments

- `none`

### Returns

- [`RTCVideoFilterOptions.Builder`](./RTCVideoFilterOptions#builder-class) - An instance of
  the builder.

### Example

```java
// Create a builder instance for RTCVideoFilterOptions
RTCVideoFilterOptions.Builder rtcVideoFilterOptionsBuilder = RTCVideoFilterOptions.builder();
```

\
\
<a name="get-mode"></a>

## `getMode()`

### Description

Getter for the `mode` field.

### Arguments

- `none`

### Returns

- [`RTCVideoFilterMode`](./RTCVideoFilterMode) - The value of the `mode` field, which represents the current type of video
  filtering being applied.

### Example

```java
// Create a RTCVideoFilterOptions object with the mode set to VIRTUAL_BACKGROUND
RTCVideoFilterOptions rtcVideoFilterOptions = RTCVideoFilterOptions.builder()
        .mode(RTCVideoFilterMode.VIRTUAL_BACKGROUND)
        .build();

// Retrieve the mode
RTCVideoFilterMode mode = rtcVideoFilterOptions.getMode();
```

\
\
<a name="get-fps"></a>

## `getFps()`

### Description

Getter for the `fps` field.

### Arguments

- `none`

### Returns

- [`int`](https://developer.android.com/reference/java/lang/Integer) - The value of the `fps` field, which represents
  the current frame rate of the filtered video stream.

### Example

```java
// Create a RTCVideoFilterOptions object with the desired FPS set to 30
RTCVideoFilterOptions rtcVideoFilterOptions = RTCVideoFilterOptions.builder()
        .fps(30)
        .build();

// Retrieve the FPS
int fps = rtcVideoFilterOptions.getFps();
```

\
\
<a name="get-virtual-background"></a>

## `getVirtualBackground()`

### Description

Getter for the `virtualBackground` field.

### Arguments

- `none`

### Returns

- [`Bitmap`](https://developer.android.com/reference/android/graphics/Bitmap) - The value of the `virtualBackground`
  field, which represents the current image that is being drawn as the background if the filter mode is set
  to [`VIRTUAL_BACKGROUND`](./RTCVideoFilterMode#virtual-background).

### Example

```java
// Retrieve an image from a URL and decode it into a Bitmap
URL url = new URL("https://images.unsplash.com/photo-1558882224-dda166733046");
Bitmap image = BitmapFactory.decodeStream(url.openConnection().getInputStream());

// Create a RTCVideoFilterOptions object with the virtual background image set
RTCVideoFilterOptions rtcVideoFilterOptions = RTCVideoFilterOptions.builder()
        .mode(RTCVideoFilterMode.VIRTUAL_BACKGROUND) // Note: Mode needs to be set to VIRTUAL_BACKGROUND
        .virtualBackground(image)
        .build();

// Retrieve the virtual background image
Bitmap virtualBackground = rtcVideoFilterOptions.getVirtualBackground();
```

\
\
<a name="get-blur-radius"></a>

## `getBlurRadius()`

### Description

Getter for the `blurRadius` field.

### Arguments

- `none`

### Returns

- [`float`](https://developer.android.com/reference/java/lang/Float) - The value of the `blurRadius` field, which
  represents the current blur radius used for blurring the background if the filter mode is set
  to [`BACKGROUND_BLUR`](./RTCVideoFilterMode#background-blur).

### Example

```java
// Create a RTCVideoFilterOptions object with the desired blur radius set to 50.5
RTCVideoFilterOptions rtcVideoFilterOptions = RTCVideoFilterOptions.builder()
        .mode(RTCVideoFilterMode.BACKGROUND_BLUR) // Note: Mode needs to be set to BACKGROUND_BLUR
        .blurRadius(50.5)
        .build();

// Retrieve the blur radius
float blurRadius = rtcVideoFilterOptions.getBlurRadius();
```

\
\
<a name="builder-class"></a>

## `Builder`

- [`Builder mode(RTCVideoFilterMode mode)`](#builder-mode)
- [`Builder fps(int fps)`](#builder-fps)
- [`Builder virtualBackground(Bitmap virtualBackground)`](#builder-virtual-background)
- [`Builder blurRadius(float blurRadius)`](#builder-blur-radius)
- [`RTCVideoFilterOptions build()`](#builder-build)

------------------------------------------------------------------------------------------------------------------------

\
\
<a name="builder-mode"></a>

## `mode(mode)`

### Description

Setter for the `mode` field.

### Arguments

- `mode`: [`RTCVideoFilterMode`](./RTCVideoFilterMode) - An enum value representing the desired mode to be used for video
  filtering. The default value is [`RTCVideoFilterMode.NONE`](./RTCVideoFilterMode#none).

### Returns

- [`RTCVideoFilterOptions.Builder`](./RTCVideoFilterOptions#builder-class) - An instance of
  the builder.

### Example

```java
// Create a RTCVideoFilterOptions.Builder object and set the mode to BACKGROUND_BLUR
RTCVideoFilterOptions.Builder rtcVideoFilterOptionsBuilder = RTCVideoFilterOptions.builder().mode(RTCVideoFilterMode.BACKGROUND_BLUR);
```

\
\
<a name="builder-fps"></a>

## `fps(fps)`

### Description

Setter for the `fps` field.

### Arguments

- `fps`: [`int`](https://developer.android.com/reference/java/lang/Integer) - The value that represents the desired
  frame rate for the filtered video stream. The default value is `20` frames per second (FPS).

### Returns

- [`RTCVideoFilterOptions.Builder`](./RTCVideoFilterOptions#builder-class) - An instance of
  the builder.

### Example

```java
// Create a RTCVideoFilterOptions.Builder object and set the frame rate to 30 FPS
RTCVideoFilterOptions.Builder rtcVideoFilterOptionsBuilder = RTCVideoFilterOptions.builder().fps(30);
```

\
\
<a name="builder-virtual-background"></a>

## `virtualBackground(virtualBackground)`

### Description

Setter for the `virtualBackground` field.

### Arguments

- `virtualBackground`: [`Bitmap`](https://developer.android.com/reference/android/graphics/Bitmap) - The value that
  represents the desired image to be drawn as the background. This image will be applied only when the filter mode is
  set to [`VIRTUAL_BACKGROUND`](./RTCVideoFilterMode#virtual-background). The default value is `null` which will render
  black image as the background when this mode is selected.

### Returns

- [`RTCVideoFilterOptions.Builder`](./RTCVideoFilterOptions#builder-class) - An instance of
  the builder.

### Example

```java
// Retrieve an image from a URL and decode it into a Bitmap
URL url = new URL("https://images.unsplash.com/photo-1558882224-dda166733046");
Bitmap image = BitmapFactory.decodeStream(url.openConnection().getInputStream());

// Create a RTCVideoFilterOptions.Builder object and set the virtual background image
RTCVideoFilterOptions.Builder rtcVideoFilterOptionsBuilder = RTCVideoFilterOptions.builder()
        .mode(RTCVideoFilterMode.VIRTUAL_BACKGROUND) // Note: Mode needs to be set to VIRTUAL_BACKGROUND
        .virtualBackground(image);
```

\
\
<a name="builder-blur-radius"></a>

## `blurRadius(blurRadius)`

### Description

Setter for the `blurRadius` field.

### Arguments

- `blurRadius`: [`float`](https://developer.android.com/reference/java/lang/Float) - The value that represents the
  desired blur radius used for blurring the background. This parameter will be applied only when the filter mode is set
  to [`BACKGROUND_BLUR`](./RTCVideoFilterMode#background-blur). The default value is `30.0`.

### Returns

- [`RTCVideoFilterOptions.Builder`](./RTCVideoFilterOptions#builder-class) - An instance of
  the builder.

### Example

```java
// Create a RTCVideoFilterOptions.Builder object and set the blur radius
RTCVideoFilterOptions.Builder rtcVideoFilterOptionsBuilder = RTCVideoFilterOptions.builder()
        .mode(RTCVideoFilterMode.BACKGROUND_BLUR) // Note: Mode needs to be set to BACKGROUND_BLUR
        .blurRadius(50.5);
```

\
\
<a name="builder-build"></a>

## `build()`

### Description

Creates a new instance of the `RTCVideoFilterOptions`.

### Arguments

- `none`

### Returns

- [`RTCVideoFilterOptions`](./RTCVideoFilterOptions) - An instance of
  the `RTCVideoFilterOptions`.

### Example

```java
// Create a RTCVideoFilterOptions.Builder object
RTCVideoFilterOptions.Builder rtcVideoFilterOptionsBuilder = RTCVideoFilterOptions.builder();

// Build the RTCVideoFilterOptions object with default values
RTCVideoFilterOptions rtcVideoFilterOptions = RTCVideoFilterOptions.build();
```
