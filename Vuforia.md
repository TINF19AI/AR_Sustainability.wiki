# Vuforia

This project uses the Vuforia library for AR functionality.

## Image vs. Plane Tracker

Depth API: As of May 2022, approximately 82% of active devices support the Depth
API. (Source: [ARCore supported devices](https://developers.google.com/ar/devices#google_play_devices))

Depth API is required for plane tracking. To support as many devices as
possible, the coffee cups are placed in the real world using an image tracker.
This means that this application can only be used when an image tracker can be
placed (e.g. on a table).

In the future, when Depth API is widely supported, the image tracker can be
replaced with a plane tracker.
