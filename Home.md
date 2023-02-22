$\textcolor{orange}{Scripts\ Manager}$ is a tool for streamers, developers, but also anyone who wants to automate actions on their computer.

## Addons

Currently there are several $\textcolor{orange}{Addons}$ integrated into the software which give access in particular to $\textcolor{orange}{OBS\ Studio}$, $\textcolor{orange}{Spotify}$, and $\textcolor{orange}{Twitch}$.
<br />These can be used via scripts of your design or the $\textcolor{orange}{Multi\ Actions}$.

### Notifications

Makes the display of notifications available by the various existing scripts.
<br />It is possible to use them from the $\textcolor{orange}{Notification}$ block of the $\textcolor{orange}{Multi\ Actions}$ script.

<img src="notifications.png?raw=true" alt="" />

It is possible to adjust the opacity, the size, the rounding of the corners, as well as the position of the notifications.

### OBS Studio

<img src="obs-studio.png?raw=true" alt="" />

The address is always the same unless you have a dual-pc setup.
<br />The password is to be recovered in $\textcolor{orange}{OBS\ Studio}$, follow these few steps:
 - Click on `Tools` located in the toolbar of $\textcolor{orange}{OBS\ Studio}$ (bar at the top of the application),
 - Click on `obs-websocket Settings`, to open the settings,
 - Check `Enable WebSocket server` if it is not already done, without forgetting to click on `Apply`,
 - Click on `Show Connect Info` then on `Copy`, at the level of the password,
 - Enter the password in the field provided for this purpose on $\textcolor{orange}{Scripts\ Manager}$.

### Spotify

Contrôlez $\textcolor{orange}{Spotify}$ depuis le script $\textcolor{orange}{Multi\ Actions}$ via une commande $\textcolor{orange}{Twitch}$ ou autre.

<img src="spotify.png?raw=true" alt="" />

#### Connexion limité

You just have to click on `Generate` to give access to your account and generate the tokens.
<br />This method is very limited unless you send me your email address, so I can add it to the $\textcolor{orange}{Spotify}$ developer app.

#### Connexion étendue

You have to create yourself a developer application $\textcolor{orange}{Spotify}$, without forgetting to enter your own email address to remove the limitations.
<br />This application gives you the `Client ID` as well as the `Client Secret` to be able to generate the associated tokens.

### Twitch

Unlock all features on the $\textcolor{orange}{Multi\ Actions}$ script as well as the $\textcolor{orange}{Stream\ Flash}$ script.

<img src="twitch.png?raw=true" alt="" />

Just click on `Generate` to give access to your account.
<br />Sending messages, announcements and the like will be on your behalf.

## Scripts

### Multi Actions

This script contains a large number of automation possibilities separated into modules as you see fit.

<img src="multi-actions.png?raw=true" alt="" />

By clicking on `Toggle Blocks` you will have access to all the script blocks that you can use by dragging them into the module.
<br />The script being very complex, a page is dedicated to it by clicking here: [Multi Actions](./Multi-Actions).

### Stream Flash

Flash your screen when a message is sent in $\textcolor{orange}{Twitch}$ chat.

<img src="stream-flash.png?raw=true" alt="" />

The first line informs of the number of flashes occurred for the different types of user.

`Screen to flash` leaves the choice of the screen on which to display the flash (often the one where $\textcolor{orange}{OBS\ Studio}$ is displayed).
<br />The `Reset statistics` button resets the counters of the first line to zero.

Some settings:
 - `Opacity` so as not to obscure the information displayed on the screen too much.
 - `Duration` is the time the flash takes to appear and disappear.
 - `Delay` ignores messages during this time after a flash has occurred.
 - `Pause` pauses the $\textcolor{orange}{Stream\ Flash}$ system for the chosen duration (accessible from the $\textcolor{orange}{Scripts\ Manager}$ icon on the systray).

`Respond to join` activates the flash when a user arrives on the stream (without speaking).
<br />`Respond to command` activates the flash when a command is sent on the $\textcolor{orange}{Twitch}$ chat.

### Stream Widgets

Displays web pages on one of your screens.
<br />Can be used to display its alerts, its $\textcolor{orange}{Twitch}$ chat, or other over a game (does not work on screens where a game is set to exclusive fullscreen).

<img src="stream-widgets.png?raw=true" alt="" />

`Screen for widgets` leaves the choice of the screen on which to display the web pages (often the main screen).

`Anchor` allows to choose the base anchor of the page for the following values.
<br />`X`, `Y`, `Width`, `Height` can be done directly from the $\textcolor{orange}{Scripts\ Manager}$ icon in the systray (with the `Edit Mode` option).
<br />To exit edit mode, just press the `Escape` button on the keyboard.

Indicate a name in the `Name` field then the address of the page to display in the `URL` field then click on `Create`.
Once displayed, moving and resizing is done from the `Edit Mode` option mentioned previously.