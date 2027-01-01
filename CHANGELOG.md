## OnyxUI 1.7.4

**New**
- Camera pill (Interface): music, timers, calls, casting and recordings sit around the camera instead of in the status bar chip. It also shows the flashlight, sound mode, Do not disturb, charging, low battery, earbuds, downloads, and Claude and ChatGPT while they work. Tap it for a card with buttons, hold it to open the app, and open a full player from the music card. You choose what it shows. A notification leaves the panel only while the pill offers all its buttons. Off until you switch it on.
- Unlock wave (Interface): a short wave bends the screen after unlocking. Off until you switch it on.
- Quick panel motion (Interface): buttons, sliders and the player follow your finger with a light bounce. Off until you switch it on.
- Pure black dark mode (Interface): black instead of dark grey in Settings, the quick panel, some notifications and system windows. Off until you switch it on.
- Panic PIN (Extra settings): a second PIN that erases the whole phone from the lock screen. Off until you set it up, with a rehearsal that erases nothing. It does not erase an eSIM, the cloud or backups on a computer.

**Changed**
- Battery information (About phone) is now the one battery page: original and real capacity, health, charge cycles, live current with its power in watts, and the Battery report. The row Battery in OnyxUI settings opens it and replaces the rows Battery and Battery report.
- OnyxUI's texts inside Samsung's pages, such as Battery information, the Battery report, Allowed networks, Dual Messenger and the power menu, follow the phone's language.
- Backup and restore moved from Extra settings to the main OnyxUI settings page.
- Face down for Do not disturb now says what it does: your Do not disturb settings decide what still gets through.

**Fixed**
- A factory reset now also erases the phone when OrangeFox or TWRP is installed. Before, it only opened the recovery and all files stayed.
- Restoring OnyxUI settings applies them at once. You are asked to restart only when something needs it, and it is named.
- Notifications with an app's own layout are blurred like the others and stay readable.
- The power menu says so when the recovery does not start, instead of doing nothing.

**Removed**
- The event recorder and its Event records page. The Battery report keeps its records.
- The link to Screen resolution under Display and sound. Samsung's own page in Display works as before.

**Tried on a phone with 1.7.3:** the start, Face down, the sound mode message, Power off lock, backup and restore, and Battery information.

**Not tried on a phone yet:** everything listed above. The camera pill, the unlock wave and the quick panel motion were only built and checked on a computer; if one of them fails, it switches itself off. The factory reset fix and the Panic PIN come from reading the code of Android and of the recovery; no phone has been erased with them. Do not rely on either before you have tried it, and try it only with a full backup on a computer.
