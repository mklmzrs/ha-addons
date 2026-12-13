# House Panel

Guest controls for the house, shown full screen on a Kindle.

1. In **Configuration**, enter the Kindle's address and an owner code of 4 to 8 digits, then save.
2. Start the app, and turn on **Start on boot** and **Watchdog**.

| Mode | What happens |
|---|---|
| pretend | Made-up devices |
| view_only | Shows the real house; buttons do nothing |
| live | Buttons control the house |

Only the Kindle's address can open the panel. The owner code closes the full-screen view.

**Videos** lists the buttons on the Videos tab: a title and a YouTube link or video ID, up to 20; the list scrolls. Leave it empty to use the built-in
list; adding any video replaces that list. Restart the app after changing them. They are
played by `script.house_play_video` in Home Assistant, which gets the ID as `video`.

The **CCTV** button on that tab runs `script.house_show_cameras`. Turn off
**CCTV button** to hide it; the change takes effect when the app restarts.
