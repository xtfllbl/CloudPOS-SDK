# Presentation Demo

### Demo

[K1 presentation demo](https://github.com/SmartPOSSamples/K1PresentationDisplayDemo)

[Media playback should use the Android API, consistent with all our other models](https://developer.android.com/reference/android/media/MediaPlayer)

[Q2Pro presentation demo](https://github.com/SmartPOSSamples/SecondaryDisplayDemo.git)

### Secondary Display Compatibility

The previous firmware on the Q2Pro and Q1K supports the CloudPOS SDK. Future firmware and other terminals with a secondary display will all support the Android API (`DisplayManager`).

If you are developing on the Q2Pro or Q1K and need to maintain compatibility with older firmware, first check whether the native secondary-display API is available. If it is, use it directly; otherwise, fall back to the CloudPOS SDK:

{% code overflow="wrap" %}
```java
DisplayManager displayManager = (DisplayManager) getSystemService(DISPLAY_SERVICE);
        Display[] displays = displayManager.getDisplays(DisplayManager.DISPLAY_CATEGORY_PRESENTATION);
int size = Arrays.asList(displays).size();
if(size>0) // use the Android API
else // use CloudPOS SDK
```
{% endcode %}

For other terminals, no check is needed—just use the Android API directly.
