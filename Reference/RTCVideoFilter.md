# `implements` [`VideoFilter`](https://github.com/infobip/infobip-rtc-android/wiki/VideoFilter)

- [`RTCVideoFilter(RTCVideoFilterOptions options)`](#rtc-video-filter)
- [`setOptions(RTCVideoFilterOptions options)`](#set-options)

\
\
<a name="rtc-video-filter"></a>

## `RTCVideoFilter(options)`

### Description

Creates a new instance of the `RTCVideoFilter`.

### Arguments

- `options`: [`RTCVideoFilterOptions`](./RTCVideoFilterOptions) - Additional optional
  configuration used for setting up the video filter. If not provided, a new instance with default settings will be
  used.

### Returns

- [`RTCVideoFilter`](./RTCVideoFilter) - The created instance of
  `RTCVideoFilter`.

### Example

```java
// Retrieve an image from a URL and decode it into a Bitmap
URL url = new URL("https://images.unsplash.com/photo-1558882224-dda166733046");
Bitmap image = BitmapFactory.decodeStream(url.openConnection().getInputStream());

// Create a RTCVideoFilterOptions object and set the virtual background image
RTCVideoFilterOptions options = RTCVideoFilterOptions.builder()
        .mode(RTCVideoFilterMode.VIRTUAL_BACKGROUND)
        .virtualBackground(image)
        .build();

// Create the RTCVideoFilter object with created options
RTCVideoFilter videoFilter = new RTCVideoFilter(options);
```

\
\
<a name="set-options"></a>

## `setOptions(options)`

### Description

This method allows you to configure the video filter by specifying additional options.

### Arguments

- `options`: [`RTCVideoFilterOptions`](./RTCVideoFilterOptions) - An object containing the
  options used to customize the behavior of the video filter. These options can include settings such as background
  image selection, blur intensity, or any other parameters relevant to the video filter's functionality.

### Returns

- `N/A`

### Example

```java
// Create a RTCVideoFilterOptions object with default values
RTCVideoFilterOptions options = RTCVideoFilterOptions.builder().build();

// Set created options on existing video filter object
videoFilter.setOptions(options);
```
