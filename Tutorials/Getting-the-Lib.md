Obtaining the Infobip RTC Extensions library is straightforward via Gradle dependency, conveniently accessible from the
Maven Central repository. Simply integrate the following snippet into your `build.gradle` file:

```groovy
dependencies {
    implementation('com.infobip:infobip-rtc-extensions:+@aar') {
        transitive = true
    }
}
```

> **IMPORTANT NOTE**: Given the potential for diverse extensions within this library, we strongly recommend enabling
> [resource shrinking](https://developer.android.com/build/shrink-code#shrink-resources) within your application. This
> ensures optimal app size management.