# `extends` [`RTCVideoFilter`](https://github.com/infobip/infobip-rtc-android/wiki/RTCVideoFilter)

- [`VirtualBackgroundVideoFilter(VirtualBackgroundVideoFilterOptions options)`](#virtual-background-video-filter)
- [`setOptions(VirtualBackgroundVideoFilterOptions options)`](#set-options)

\
\
<a name="virtual-background-video-filter"></a>

## `VirtualBackgroundVideoFilter(options)`

### Description

Creates a new instance of the `VirtualBackgroundVideoFilter`.

### Arguments

- `options`: [`VirtualBackgroundVideoFilterOptions`](./VirtualBackgroundVideoFilterOptions) - Additional optional
  configuration used for setting up the video filter. If not provided, a new instance with default settings will be
  used.

### Returns

- [`VirtualBackgroundVideoFilter`](./VirtualBackgroundVideoFilter) - The created instance of
  `VirtualBackgroundVideoFilter`.

### Example

```java
// Retrieve an image from a URL and decode it into a Bitmap
URL url = new URL("https://images.unsplash.com/photo-1558882224-dda166733046");
Bitmap image = BitmapFactory.decodeStream(url.openConnection().getInputStream());

// Create a VirtualBackgroundVideoFilterOptions object and set the virtual background image
VirtualBackgroundVideoFilterOptions options = VirtualBackgroundVideoFilterOptions.builder()
        .mode(VideoFilterMode.VIRTUAL_BACKGROUND)
        .virtualBackground(image)
        .build();

// Create the VirtualBackgroundVideoFilter object with created options
VirtualBackgroundVideoFilter videoFilter = new VirtualBackgroundVideoFilter(options);
```

\
\
<a name="set-options"></a>

## `setOptions(options)`

### Description

This method allows you to configure the video filter by specifying additional options.

### Arguments

- `options`: [`VirtualBackgroundVideoFilterOptions`](./VirtualBackgroundVideoFilterOptions) - An object containing the
  options used to customize the behavior of the video filter. These options can include settings such as background
  image selection, blur intensity, or any other parameters relevant to the video filter's functionality.

### Returns

- `N/A`

### Example

```java
// Create a VirtualBackgroundVideoFilterOptions object with default values
VirtualBackgroundVideoFilterOptions options = VirtualBackgroundVideoFilterOptions.builder().build();

// Set created options on existing video filter object
videoFilter.setOptions(options);
```