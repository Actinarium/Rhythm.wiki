> **In a nutshell:**
>
> [Rhythm][rhythm] is a library for rendering overlay drawables. It’s free and **very flexible**, but requires quite a bit of coding to integrate.
>
> [Material Cue][mcue] is a standalone app that draws a system-wide overlay over all other apps. It is **super easy** to use and more flexible than similar apps. It is based on Rhythm and uses the same syntax for declaring custom overlays.

| | Rhythm | Material Cue |
| --- | --- | --- |
| Summary | A library for Android that renders design overlay drawables | A standalone app that displays a system-wide design overlay over all other apps
Perfect for | <ul><li>Developers of UI component libraries to highlight their devotion to metrics (like I did [here](https://github.com/Actinarium/Aligned#aligned--))</li><li>App developers who want to verify their app design but need more flexibility than Material Cue offers</li></ul> | <ul><li>Developers, designers and testers willing to follow Material Design guidelines</li><li>Users who want to inspect other apps for conformance with Material Design metrics</li></ul>
Works | Only in Android apps (Java or Kotlin) where you setup the library | Over ANY apps, including mobile websites and web apps, Unity games, apps and games built with other engines or NDK
License & pricing | Open source ([Apache License 2.0][license]), free for any use | Proprietary, freemium (as of 0.9 — «Early support» with no paid features yet, offering a perpetual unlock for any pay-what-you-want option).<br />Based on Rhythm, so technically open core.
Setup overview | Add as dependency to your project and use in your code as described [here][rhythm-setup] | Just install from [Google Play][mcue] — no code changes required.
Using to verify design | <ul><li>Add as dependency</li><li>Declare overlays</li><li>Inflate into drawables</li><li>Write the code to attach those to the views you want to inspect</li><li>Don’t forget to revert the code before publishing your app</li></ul> | Just install the app and select desired overlay.<br />Material Cue comes with a few predefined common overlays, but you can create custom overlays using Rhythm syntax.
Using to render images | Yes — just call [`RhythmOverlay.draw(Canvas, Rect)`](http://actinarium.github.io/Rhythm/javadoc/rhythm/com/actinarium/rhythm/AbstractSpecLayerGroup.html#draw-android.graphics.Canvas-android.graphics.Rect-) with Bitmap’s canvas and bounds | No — you can only take screenshots.
Overlays fit and scroll with content | Yes — if set as background/foreground to views in question | No — the overlay is static and covers all screen.<br />It is planned to look into this though.
Multi-window support | Yes — overlays fit to decorated views in your app | No — overlays always span the whole screen even in multi-window mode.<br />It is planned to look into this though.
Overlays for multiple elements | Yes — but requires writing code | No — there's a single static overlay over all screen
Extending possibilities | Broad — with custom layers, extending existing classes, or writing own logic from scratch | Limited — you can create custom overlays, but only with layers and parameters Rhythm provides out-of-the-box.
Editing overlays | Requires rebuilding your app: Instant Run doesn’t incrementally update raw files.<br />Basic error reporting: throws exception on first error | <ul><li>Clone and edit existing and custom overlays right on your device</li><li>Requires switching to Material Cue and back, but no rebuild</li><li>Overlay editor with preview, rich validation, and basic autocomplete</li><li>Also looking into the possibility of editing overlays remotely from Android Studio (after 1.x)</li></ul>
Selecting overlays on the go | Yes — controlling overlays for groups of views via a notification with Rhythm Control library (although also requires more coding for integration) | Yes — cycling through a list of selected overlays from the notification.


[rhythm]: https://github.com/Actinarium/Rhythm
[rhythm-setup]: https://github.com/Actinarium/Rhythm/#quick-setup
[mcue]: https://play.google.com/store/apps/details?id=com.actinarium.materialcue&referrer=utm_source%3Dgh-rhythm%26utm_medium%3Dreferral%26utm_term%3Drhythm-vs-mcue
[license]: https://raw.githubusercontent.com/Actinarium/Rhythm/master/LICENSE