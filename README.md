# VideoCast receiver

The Cast receiver page for [VideoCast](https://github.com/nikolaym01/video-cast-from-mac), a macOS app that
casts files and screens to a Chromecast. It's Google's Cast Application Framework (CAF) playing into a `<video>`
of its own, so nothing of Google's player is drawn, with:

- a faster start (plays once about 2 s are buffered),
- its own screens: home, loading (a dimmed frame from where the film starts), a timeline for pause, seeking and
  fast-forward (hold ‖ on the TV's remote) with the intro and chapters marked, a quiet buffering spinner, a
  one-line error;
- prompts the TV's remote answers with ▶ (Skip intro, Next episode); without a prompt, ▶ during an episode first
  offers the next one and a second press takes it; and a few seconds replayed after a long pause;
- diagnostics sent back to VideoCast on `urn:x-cast:com.videocast` (position, dropped frames, buffering
  time, player events, what the device can play), and an on-screen debug log VideoCast can switch on.

VideoCast loads media with the standard Cast LOAD/SEEK messages, so it falls back to Google's Default Media
Receiver when this one isn't available.

Served by GitHub Pages; register its URL as a Custom Receiver in the
[Google Cast SDK Developer Console](https://cast.google.com/publish) to get an application ID.

License: MIT.
