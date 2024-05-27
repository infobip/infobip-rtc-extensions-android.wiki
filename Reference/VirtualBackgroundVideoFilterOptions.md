- [`static VirtualBackgroundVideoFilterOptions.Builder builder()`](#builder)
- [`VideoFilterMode getMode()`](#get-mode)
- [`int getFps()`](#get-fps)
- [`Bitmap getVirtualBackground()`](#get-virtual-background)
- [`float getBlurRadius`](#get-blur-radius)
- [`static class Builder`](#builder-class)

\
\
<a name="builder"></a>

## `builder()`

### Description

This method creates a builder instance used to construct a new instance of `VirtualBackgroundVideoFilterOptions`.

### Arguments

- `none`

### Returns

- [`VirtualBackgroundVideoFilterOptions.Builder`](./VirtualBackgroundVideoFilterOptions#builder-class) - An instance of
  the builder.

### Example

```java
// Create a builder instance for VirtualBackgroundVideoFilterOptions
VirtualBackgroundVideoFilterOptions.Builder virtualBackgroundVideoFilterOptionsBuilder = VirtualBackgroundVideoFilterOptions.builder();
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

- [`VideoFilterMode`](./VideoFilterMode) - The value of the `mode` field, which represents the current type of video
  filtering being applied.

### Example

```java
// Create a VirtualBackgroundVideoFilterOptions object with the mode set to VIRTUAL_BACKGROUND
VirtualBackgroundVideoFilterOptions virtualBackgroundVideoFilterOptions = VirtualBackgroundVideoFilterOptions.builder()
        .mode(VideoFilterMode.VIRTUAL_BACKGROUND)
        .build();

// Retrieve the mode
VideoFilterMode mode = virtualBackgroundVideoFilterOptions.getMode();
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
// Create a VirtualBackgroundVideoFilterOptions object with the desired FPS set to 30
VirtualBackgroundVideoFilterOptions virtualBackgroundVideoFilterOptions = VirtualBackgroundVideoFilterOptions.builder()
        .fps(30)
        .build();

// Retrieve the FPS
int fps = virtualBackgroundVideoFilterOptions.getFps();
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
  to [`VIRTUAL_BACKGROUND`](./VideoFilterMode#virtual-background).

### Example

```java
// Retrieve an image from a URL and decode it into a Bitmap
URL url = new URL("https://images.unsplash.com/photo-1558882224-dda166733046");
Bitmap image = BitmapFactory.decodeStream(url.openConnection().getInputStream());

// Create a VirtualBackgroundVideoFilterOptions object with the virtual background image set
VirtualBackgroundVideoFilterOptions virtualBackgroundVideoFilterOptions = VirtualBackgroundVideoFilterOptions.builder()
        .mode(VideoFilterMode.VIRTUAL_BACKGROUND) // Note: Mode needs to be set to VIRTUAL_BACKGROUND
        .virtualBackground(image)
        .build();

// Retrieve the virtual background image
Bitmap virtualBackground = virtualBackgroundVideoFilterOptions.getVirtualBackground();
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
  to [`BACKGROUND_BLUR`](./VideoFilterMode#background-blur).

### Example

```java
// Create a VirtualBackgroundVideoFilterOptions object with the desired blur radius set to 50.5
VirtualBackgroundVideoFilterOptions virtualBackgroundVideoFilterOptions = VirtualBackgroundVideoFilterOptions.builder()
        .mode(VideoFilterMode.BACKGROUND_BLUR) // Note: Mode needs to be set to BACKGROUND_BLUR
        .blurRadius(50.5)
        .build();

// Retrieve the blur radius
float blurRadius = virtualBackgroundVideoFilterOptions.getBlurRadius();
```

\
\
<a name="builder-class"></a>

## `Builder`

- [`Builder mode(VideoFilterMode mode)`](#builder-mode)
- [`Builder fps(int fps)`](#builder-fps)
- [`Builder virtualBackground(Bitmap virtualBackground)`](#builder-virtual-background)
- [`Builder blurRadius(float blurRadius)`](#builder-blur-radius)
- [`VirtualBackgroundVideoFilterOptions build()`](#builder-build)

------------------------------------------------------------------------------------------------------------------------

\
\
<a name="builder-mode"></a>

## `mode(mode)`

### Description

Setter for the `mode` field.

### Arguments

- `mode`: [`VideoFilterMode`](./VideoFilterMode) - An enum value representing the desired mode to be used for video
  filtering. The default value is [`VideoFilterMode.NONE`](./VideoFilterMode#none).

### Returns

- [`VirtualBackgroundVideoFilterOptions.Builder`](./VirtualBackgroundVideoFilterOptions#builder-class) - An instance of
  the builder.

### Example

```java
// Create a VirtualBackgroundVideoFilterOptions.Builder object and set the mode to BACKGROUND_BLUR
VirtualBackgroundVideoFilterOptions.Builder virtualBackgroundVideoFilterOptionsBuilder = VirtualBackgroundVideoFilterOptions.builder().mode(VideoFilterMode.BACKGROUND_BLUR);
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

- [`VirtualBackgroundVideoFilterOptions.Builder`](./VirtualBackgroundVideoFilterOptions#builder-class) - An instance of
  the builder.

### Example

```java
// Create a VirtualBackgroundVideoFilterOptions.Builder object and set the frame rate to 30 FPS
VirtualBackgroundVideoFilterOptions.Builder virtualBackgroundVideoFilterOptionsBuilder = VirtualBackgroundVideoFilterOptions.builder().fps(30);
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
  set to [`VIRTUAL_BACKGROUND`](./VideoFilterMode#virtual-background). The default value is `null` which will render
  black image as the background when this mode is selected.

### Returns

- [`VirtualBackgroundVideoFilterOptions.Builder`](./VirtualBackgroundVideoFilterOptions#builder-class) - An instance of
  the builder.

### Example

```java
// Retrieve an image from a URL and decode it into a Bitmap
URL url = new URL("https://images.unsplash.com/photo-1558882224-dda166733046");
Bitmap image = BitmapFactory.decodeStream(url.openConnection().getInputStream());

// Create a VirtualBackgroundVideoFilterOptions.Builder object and set the virtual background image
VirtualBackgroundVideoFilterOptions.Builder virtualBackgroundVideoFilterOptionsBuilder = VirtualBackgroundVideoFilterOptions.builder()
        .mode(VideoFilterMode.VIRTUAL_BACKGROUND) // Note: Mode needs to be set to VIRTUAL_BACKGROUND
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
  to [`BACKGROUND_BLUR`](./VideoFilterMode#background-blur). The default value is `30.0`.

### Returns

- [`VirtualBackgroundVideoFilterOptions.Builder`](./VirtualBackgroundVideoFilterOptions#builder-class) - An instance of
  the builder.

### Example

```java
// Create a VirtualBackgroundVideoFilterOptions.Builder object and set the blur radius
VirtualBackgroundVideoFilterOptions.Builder virtualBackgroundVideoFilterOptionsBuilder = VirtualBackgroundVideoFilterOptions.builder()
        .mode(VideoFilterMode.BACKGROUND_BLUR) // Note: Mode needs to be set to BACKGROUND_BLUR
        .blurRadius(50.5);
```

\
\
<a name="builder-build"></a>

## `build()`

### Description

Creates a new instance of the `VirtualBackgroundVideoFilterOptions`.

### Arguments

- `none`

### Returns

- [`VirtualBackgroundVideoFilterOptions`](./VirtualBackgroundVideoFilterOptions) - An instance of
  the `VirtualBackgroundVideoFilterOptions`.

### Example

```java
// Create a VirtualBackgroundVideoFilterOptions.Builder object
VirtualBackgroundVideoFilterOptions.Builder virtualBackgroundVideoFilterOptionsBuilder = VirtualBackgroundVideoFilterOptions.builder();

// Build the VirtualBackgroundVideoFilterOptions object with default values
VirtualBackgroundVideoFilterOptions virtualBackgroundVideoFilterOptions = virtualBackgroundVideoFilterOptionsBuilder.build();
```
