# Camera View

Puts up to four Home Assistant cameras into one live picture for a TV.

1. In **Configuration**, enter the TV's address, then save.
2. Start the app, and turn on **Start on boot** and **Watchdog**.

The video comes through Home Assistant, so no camera passwords are needed here. It has no sound.
Nothing runs until the TV opens the picture, and it stops about 40 seconds after the TV closes it. Nothing is recorded.
A camera that stops working shows as offline after a short pause; open the picture again to retry it.
Only the TV's address can open it. If the TV is refused, the **Log** tab shows the address that was refused.
