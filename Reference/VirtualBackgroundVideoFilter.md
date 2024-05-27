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

- `options`: [`VirtualBackgroundVideoFilterOptions`](./VirtualBackgroundVideoFilterOptions) - Additional options
  utilized for configuring a video filter.

### Returns

- `N/A`

### Example

```java
URL url = new URL("https://images.unsplash.com/photo-1558882224-dda166733046");
Bitmap image = BitmapFactory.decodeStream(url.openConnection().getInputStream());
VirtualBackgroundVideoFilterOptions options = VirtualBackgroundVideoFilterOptions.builder()
        .mode(VideoFilterMode.VIRTUAL_BACKGROUND)
        .virtualBackground(image)
        .build();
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
VirtualBackgroundVideoFilterOptions options = VirtualBackgroundVideoFilterOptions.builder().build();
videoFilter.setOptions(options);
```