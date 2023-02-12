This script allows you to program automatisms related to all available $\textcolor{orange}{Addons}$.
<br />It is possible to react to a $\textcolor{orange}{Twitch}$ message, or even when changing the $\textcolor{orange}{OBS\ Studio}$ scene, but I let you discover all this via the following blocks.

# Presentation

Here we will discuss the different possibilities and how to use a block.

## Header

The $\textcolor{orange}{Toggle\ Blocks}$ button shows and hides the blocks you can use by swiping in the current module.
<br />The drop-down list gives access to the different modules that you can via the following icons, create, import, and export.
<br />The gear allows you to rename or delete a module.

## ID / Title

The upper part of a block includes an icon, its title, as well as an arrow which opens a contextual menu providing access to various options.
<br />By hovering over the title, a tooltip appears indicating the identifier of the block (reusable in some blocks), as well as its section followed by its title.

<br />Here are the available options:
 - <u>Enable:</u> makes it possible to deactivate the block, if you don't want it to be operated by an $\textcolor{orange}{Addon}$ or another connected block (enabled by default),
 - <u>Test:</u> activates the block as well as all the active blocks connected to it (it will not have the variables coming from the blocks connected as input),
 - <u>Export:</u> allows you to export only this block and the blocks connected to it (available only on green blocks).

## Hidden elements

Some parts of the blocks are hidden so that the block is as small as possible.
Click on the eye to show or hide these settings again.

## Connections

The connections are made between the outputs and the inputs of the blocks and only in this direction.
Three types of blocks are available:
 - <u>Green:</u> They are activated for example by an $\textcolor{orange}{Addons}$ and often return information,
 - <u>Orange:</u> They are activated by the blocks connected to their input,
 - <u>Violet:</u> Same as orange blocks, but can return one more data.

# Blocks

## Functionnality
<a href="#audio-play"><img src="multi-actions/blocks/audio-play.png?raw=true" alt="Audio Play" title="Audio Play" /></a>
<a href="#audio-stop"><img src="multi-actions/blocks/audio-stop.png?raw=true" alt="Audio Stop" title="Audio Stop" /></a>
<a href="#cooldown"><img src="multi-actions/blocks/cooldown.png?raw=true" alt="Cooldown" title="Cooldown" /></a>
<a href="#http-request"><img src="multi-actions/blocks/http-request.png?raw=true" alt="HTTP Request" title="HTTP Request" /></a>
<a href="#socket-request"><img src="multi-actions/blocks/socket-request.png?raw=true" alt="Socket Request" title="Socket Request" /></a>
<a href="#websocket-request"><img src="multi-actions/blocks/websocket-request.png?raw=true" alt="WebSocket Request" title="WebSocket Request" /></a>
<a href="#kill-app"><img src="multi-actions/blocks/kill-app.png?raw=true" alt="Kill App" title="Kill App" /></a>
<a href="#launch-app"><img src="multi-actions/blocks/launch-app.png?raw=true" alt="Launch App" title="Launch App" /></a>
<a href="#notification"><img src="multi-actions/blocks/notification.png?raw=true" alt="Notification" title="Notification" /></a>
<a href="#open-url"><img src="multi-actions/blocks/open-url.png?raw=true" alt="Open URL" title="Open URL" /></a>
<a href="#scripts-manager-launch"><img src="multi-actions/blocks/launch.png?raw=true" alt="Scripts Manager Launch" title="Scripts Manager Launch" /></a>
<a href="#self-timer"><img src="multi-actions/blocks/self-timer.png?raw=true" alt="Self-Timer" title="Self-Timer" /></a>
<a href="#toggle-block"><img src="multi-actions/blocks/toggle-block.png?raw=true" alt="Toggle Block" title="Toggle Block" /></a>
<a href="#variable-condition"><img src="multi-actions/blocks/variable-condition.png?raw=true" alt="Variable Condition" title="Variable Condition" /></a>
<a href="#variable-increment"><img src="multi-actions/blocks/variable-increment.png?raw=true" alt="Variable Increment" title="Variable Increment" /></a>
<a href="#variable-setter"><img src="multi-actions/blocks/variable-setter.png?raw=true" alt="Variable Setter" title="Variable Setter" /></a>
<a href="#variable-remove"><img src="multi-actions/blocks/variable-remove.png?raw=true" alt="Variable Remove" title="Variable Remove" /></a>

### Audio Play

<table>
  <tr>
    <td width="200"><a href="multi-actions/previews/inputs-audio-play.png?raw=true"><img src="multi-actions/previews/inputs-audio-play.png?raw=true" alt="" /></a></td>
    <td>Play media files of your choice.
      <br /><br /><u>File:</u> by clicking on the ellipsis, a dialog box will open asking you for the audio file to play.
      <br /><u>Volume:</u> adjusts the volume of the sound in percentage.
      <br /><u>Device:</u> specifies the device on which the file must be read (leaving empty, it will be output on the default device).
    </td>
  </tr>
</table>

### Audio Stop

<table width="100%">
  <tr>
    <td width="200"><a href="multi-actions/previews/inputs-audio-stop.png?raw=true"><img src="multi-actions/previews/inputs-audio-stop.png?raw=true" alt="" /></a></td>
    <td>Stops playing all current sounds, played by the $\textcolor{orange}{Audio\ Play}$ block.
      &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
    </td>
  </tr>
</table>

### Cooldown

<table>
  <tr>
    <td width="200"><a href="multi-actions/previews/both-cooldown.png?raw=true"><img src="multi-actions/previews/both-cooldown.png?raw=true" alt="" /></a></td>
    <td>Uses the variable system to prevent the activation of the following blocks as long as the delay between two activations is not respected.
      <br /><br /><u>Variable name:</u> a variable name is automatically generated, but you can choose a more convenient name.code
      <br /><u>Time:</u> delai minimum avant de laisser passer l'action au bloc suivant. 
    </td>
  </tr>
</table>

### HTTP Request

<table>
  <tr>
    <td width="200"><a href="multi-actions/previews/both-http-request.png?raw=true"><img src="multi-actions/previews/both-http-request.png?raw=true" alt="" /></a></td>
    <td>Send a request (like a web browser) to the given address.
      <br /><br /><u>URL:</u> the internet address to which to make the request.
      <br /><u>Method:</u> the method can have several values such as GET, POST, PUT, DELETE, and many others.
      <br /><br />This block returns the following variables:
      <ul>
        <li><u>http-request:status:</u> the HTTP code returned by the targeted site (eg. 404).</li>
        <li><u>http-request:body:</u> the data returned by the site in question (often in HTML or JSON format).</li>
      </ul>
    </td>
  </tr>
</table>

### Socket Request

<table>
  <tr>
    <td width="200"><a href="multi-actions/previews/both-socket-request.png?raw=true"><img src="multi-actions/previews/both-socket-request.png?raw=true" alt="" /></a></td>
    <td>Sending data to a socket server.
      <br /><br /><u>IPv4:</u> IP address of the server receiving the request.
      <br /><u>Port:</u> the port is a number which also makes it possible to deduce where to send the request (depending on the server in question).
      <br /><u>Data:</u> written data is sent as is.
    </td>
  </tr>
</table>

### Websocket Request

<table>
  <tr>
    <td width="200"><a href="multi-actions/previews/both-websocket-request.png?raw=true"><img src="multi-actions/previews/both-websocket-request.png?raw=true" alt="" /></a></td>
    <td>Sending data to a websocket server.
      <br /><br /><u>URL:</u> address often including the communication port to the server.
      <br /><u>Data:</u> written data is sent as is.
    </td>
  </tr>
</table>

### Kill App

<table>
  <tr>
    <td width="200"><a href="multi-actions/previews/inputs-kill-app.png?raw=true"><img src="multi-actions/previews/inputs-kill-app.png?raw=true" alt="" /></a></td>
    <td>Closes the selected program (forced close).
      <br /><br /><u>Application:</u> by clicking on the ellipsis, a dialog box will open asking for the program to close.
    </td>
  </tr>
</table>

### Launch App

<table>
  <tr>
    <td width="200"><a href="multi-actions/previews/both-launch-app.png?raw=true"><img src="multi-actions/previews/both-launch-app.png?raw=true" alt="" /></a></td>
    <td>Launches the selected program.
      <br /><br /><u>Application:</u> by clicking on the ellipsis, a dialog box will open asking for the program to launch.
    </td>
  </tr>
</table>

### Notification

<table>
  <tr>
    <td width="200"><a href="multi-actions/previews/inputs-notification.png?raw=true"><img src="multi-actions/previews/inputs-notification.png?raw=true" alt="" /></a></td>
    <td>Opens a small notification box at the bottom right of the screen.
      <br /><br /><u>Title:</u> bold text noted above the message (leaving empty, it will be replaced by $\textcolor{orange}{Scripts\ Manager}$).
      <br /><u>Message:</u> it indicates the intention of the notification (eg. Launch of the current stream...).
      <br /><u>Icon:</u> by clicking on the ellipsis, a dialog box will open asking for the icon to be displayed to the left of the title and message (leaving empty, it will be replaced by the $\textcolor{orange}{Scripts\ Manager}$ icon).
    </td>
  </tr>
</table>

### Open URL

<table>
  <tr>
    <td width="200"><a href="multi-actions/previews/inputs-open-url.png?raw=true"><img src="multi-actions/previews/inputs-open-url.png?raw=true" alt="" /></a></td>
    <td>Opens the requested web address directly in the default browser.
      <br /><br /><u>Address:</u> address of the web page to open in the browser.
    </td>
  </tr>
</table>

### Scripts Manager Launch

<table>
  <tr>
    <td width="200"><a href="multi-actions/previews/outputs-launch.png?raw=true"><img src="multi-actions/previews/outputs-launch.png?raw=true" alt="" /></a></td>
    <td>Activated only when launching $\textcolor{orange}{Scripts\ Manager}$.
      <br />It can be used for example to launch an infinite loop (if the program is already launched, use the $\textcolor{orange}{Test}$ option to launch the action once).
    </td>
  </tr>
</table>

### Self-Timer

<table>
  <tr>
    <td width="200"><a href="multi-actions/previews/both-self-timer.png?raw=true"><img src="multi-actions/previews/both-self-timer.png?raw=true" alt="" /></a></td>
    <td>Ideal for waiting before doing an action.
      <br />Often used in parallel with another action (eg. displaying a $\textcolor{orange}{Twitch}$ source and in parallel waiting 5 seconds then hiding the source)
    </td>
  </tr>
</table>

### Toggle Block

<table>
  <tr>
    <td width="200">
      <a href="multi-actions/previews/outputs-toggle-block.png?raw=true"><img src="multi-actions/previews/outputs-toggle-block.png?raw=true" alt="" /></a>
      <br /><a href="multi-actions/previews/inputs-toggle-block.png?raw=true"><img src="multi-actions/previews/inputs-toggle-block.png?raw=true" alt="" /></a>
    </td>
    <td>Reacts like or depending on the $\textcolor{orange}{Enable}$ option.
      <br /><br /><u>Block ID:</u> the identifier of the block which is going to be or to activate/deactivate (it can be found by hovering over the title of the blocks).
      <br /><u>State:</u> chooses the state of the targeted block ($\textcolor{orange}{Toggle}$ inverts the action state, while $\textcolor{orange}{Both}$ reacts to both states).
    </td>
  </tr>
</table>

### Variable Condition

<table>
  <tr>
    <td width="200"><a href="multi-actions/previews/both-variable-condition.png?raw=true"><img src="multi-actions/previews/both-variable-condition.png?raw=true" alt="" /></a></td>
    <td>Prevents going to the next action if the configured terms are not respected (take the variable of the first scope that is available: $\textcolor{orange}{Next}$, then $\textcolor{orange}{Local}$, and finally $\textcolor{orange}{Global}$).
      <br /><br /><u>Value 1:</u> like all block strings (except $\textcolor{orange}{Variable\ name}$), you can use variables (eg. <code>${twitch:user:display}</code> for the variable <code>twitch:user:display</code>, the characters before and after are important).
      <br /><u>Condition:</u> the condition depends on the type of variable, by choosing $\textcolor{orange}{Equal}$, $\textcolor{orange}{Value 1}$ must be identical to $\textcolor{orange}{Value 2}$ to activate the following connected blocks.
      <br /><u>Value 2:</u> will be compared to $\textcolor{orange}{Value 1}$ depending on the $\textcolor{orange}{Condition}$ you choose (also accepts variables like $\textcolor{orange}{Value 1}$).
      <br /><u>Variable type:</u>
      <ul>
        <li><u>String:</u> is just a text.</li>
        <li><u>Number:</u> only accepts a number.</li>
        <li><u>Boolean:</u> is like a switch (on or off represented by true and false respectively).</li>
      </ul>
    </td>
  </tr>
</table>

### Variable Increment

<table>
  <tr>
    <td width="200"><a href="multi-actions/previews/both-variable-increment.png?raw=true"><img src="multi-actions/previews/both-variable-increment.png?raw=true" alt="" /></a></td>
    <td>Adds or removes the chosen number to the variable (consider the variable at 0 if it is not defined).
      <br />Can be used to count for example the number of $\textcolor{orange}{Twtich}$ messages received.
      <br /><br /><u>Variable name:</u> a variable name is automatically generated, but you can choose a more convenient name.code
      <br /><u>Increment:</u> nombre à ajouter ou soustraire à la variable.
      <br /><u>Scope:</u>
      <ul>
        <li><u>Global:</u> will make the variable available for all $\textcolor{orange}{Multi\ Actions}$.</li>
        <li><u>Local:</u> will only be accessible for the module where the block is located.</li>
        <li><u>Next:</u> will give the variable to the blocks connected at the output of this block.</li>
      </ul>
    </td>
  </tr>
</table>

### Variable Setter

<table>
  <tr>
    <td width="200"><a href="multi-actions/previews/both-variable-setter.png?raw=true"><img src="multi-actions/previews/both-variable-setter.png?raw=true" alt="" /></a></td>
    <td>Gives the value given to a variable by specifying its scope.
      <br /><br /><u>Variable name:</u> a variable name is automatically generated, but you can choose a more convenient name.code
      <br /><u>Value:</u> like all block strings (except $\textcolor{orange}{Variable\ name}$), you can use variables (eg. <code>${twitch:user:display}</code> for the variable <code>twitch:user:display</code>, the characters before and after are important).
      <br /><u>Variable type:</u>
      <ul>
        <li><u>String:</u> is just a text.</li>
        <li><u>Number:</u> only accepts a number.</li>
        <li><u>Boolean:</u> is like a switch (on or off represented by true and false respectively).</li>
      </ul>
      <u>Scope:</u>
      <ul>
        <li><u>Global:</u> will make the variable available for all $\textcolor{orange}{Multi\ Actions}$.</li>
        <li><u>Local:</u> will only be accessible for the module where the block is located.</li>
        <li><u>Next:</u> will give the variable to the blocks connected at the output of this block.</li>
      </ul>
    </td>
  </tr>
</table>

### Variable Remove

<table>
  <tr>
    <td width="200"><a href="multi-actions/previews/both-variable-remove.png?raw=true"><img src="multi-actions/previews/both-variable-remove.png?raw=true" alt="" /></a></td>
    <td>Deletes a variable in the chosen scope.
      <br /><br /><u>Variable name:</u> a variable name is automatically generated, but you can choose a more convenient name.code
      <br /><u>Scope:</u>
      <ul>
        <li><u>Global:</u> will make the variable available for all $\textcolor{orange}{Multi\ Actions}$.</li>
        <li><u>Local:</u> will only be accessible for the module where the block is located.</li>
        <li><u>Next:</u> will give the variable to the blocks connected at the output of this block.</li>
      </ul>
    </td>
  </tr>
</table>

## Discord
<a href="#webhook"><img src="multi-actions/blocks/discord-webhook.png?raw=true" alt="Webhook" title="Discord - Webhook" /></a>

### Webhook

<table>
  <tr>
    <td width="300"><a href="multi-actions/previews/inputs-discord-webhook.png?raw=true"><img src="multi-actions/previews/inputs-discord-webhook.png?raw=true" alt="" /></a></td>
    <td>The webhook allows you to send a block message in a $\textcolor{orange}{Discord}$ channel.
      <br />You must first go to the settings of the channel in question in $\textcolor{orange}{Integrations}$ > $\textcolor{orange}{Create\ a\ Webhooks}$.
      <br />All you have to do is $\textcolor{orange}{Copy\ the\ webhook\ URL}$ of the bot you just created, and enter it in the appropriate field of the block.
      <br /><br /><u>Title:</u> Published title.
      <br /><u>URL:</u> Click redirect address.
      <br /><u>Thumbnail:</u> Small image in the upper right corner.
      <br /><u>Big Image:</u> Large image placed below the block information.
      <br /><u>Webhook:</u> URL retrieved from $\textcolor{orange}{Discord}$ room settings.
      <br /><u>Message:</u> placed above the block (can contain $\textcolor{orange}{@everyone}$ if needed).
      <br /><u>Inline 1:</u> title and text of the first column of information.
      <br /><u>Inline 2:</u> title and text of the second column of information.
    </td>
  </tr>
</table>

## OBS Studio
<a href="#connection"><img src="multi-actions/blocks/obs-studio-connection.png?raw=true" alt="Connection" title="OBS Studio - Connection" /></a>
<a href="#exit"><img src="multi-actions/blocks/obs-studio-exit.png?raw=true" alt="Exit" title="OBS Studio - Exit" /></a>
<a href="#recording"><img src="multi-actions/blocks/obs-studio-recording.png?raw=true" alt="Recording" title="OBS Studio - Recording" /></a>
<a href="#replay"><img src="multi-actions/blocks/obs-studio-replay.png?raw=true" alt="Replay" title="OBS Studio - Replay" /></a>
<a href="#save-replay"><img src="multi-actions/blocks/obs-studio-save-replay.png?raw=true" alt="Save Replay" title="OBS Studio - Save Replay" /></a>
<a href="#set-text"><img src="multi-actions/blocks/obs-studio-set-text.png?raw=true" alt="Set Text" title="OBS Studio - Set Text" /></a>
<a href="#streaming"><img src="multi-actions/blocks/obs-studio-streaming.png?raw=true" alt="Streaming" title="OBS Studio - Streaming" /></a>
<a href="#switch-scene"><img src="multi-actions/blocks/obs-studio-switch-scene.png?raw=true" alt="Switch Scene" title="OBS Studio - Switch Scene" /></a>
<a href="#source-selected"><img src="multi-actions/blocks/obs-studio-source-selected.png?raw=true" alt="Source Selected" title="OBS Studio - Source Selected" /></a>
<a href="#lock-source"><img src="multi-actions/blocks/obs-studio-lock-source.png?raw=true" alt="Lock Source" title="OBS Studio - Lock Source" /></a>
<a href="#toggle-source"><img src="multi-actions/blocks/obs-studio-toggle-source.png?raw=true" alt="Toggle Source" title="OBS Studio - Toggle Source" /></a>
<a href="#toggle-filter"><img src="multi-actions/blocks/obs-studio-toggle-filter.png?raw=true" alt="Toggle Filter" title="OBS Studio - Toggle Filter" /></a>
<a href="#virtualcam"><img src="multi-actions/blocks/obs-studio-virtualcam.png?raw=true" alt="Virtual Camera" title="OBS Studio - Virtual Camera" /></a>

## Spotify
<a href="#play-pause"><img src="multi-actions/blocks/spotify-play-pause.png?raw=true" alt="Play/Pause " title="Spotify - Play/Pause " /></a>
<a href="#prev-next"><img src="multi-actions/blocks/spotify-prev-next.png?raw=true" alt="Prev/Next" title="Spotify - Prev/Next" /></a>
<a href="#repeat"><img src="multi-actions/blocks/spotify-repeat.png?raw=true" alt="Repeat" title="Spotify - Repeat" /></a>
<a href="#shuffle"><img src="multi-actions/blocks/spotify-shuffle.png?raw=true" alt="Shuffle" title="Spotify - Shuffle" /></a>
<a href="#volume"><img src="multi-actions/blocks/spotify-volume.png?raw=true" alt="Volume" title="Spotify - Volume" /></a>

## Twitch
<a href="#action"><img src="multi-actions/blocks/twitch-action.png?raw=true" alt="Action" title="Twitch - Action" /></a>
<a href="#announce"><img src="multi-actions/blocks/twitch-announce.png?raw=true" alt="Announce" title="Twitch - Announce" /></a>
<a href="#first-message"><img src="multi-actions/blocks/twitch-first-message.png?raw=true" alt="First Message" title="Twitch - First Message" /></a>
<a href="#ban"><img src="multi-actions/blocks/twitch-ban.png?raw=true" alt="Ban" title="Twitch - Ban" /></a>
<a href="#chat-clear"><img src="multi-actions/blocks/twitch-chat-clear.png?raw=true" alt="Chat Clear" title="Twitch - Chat Clear" /></a>
<a href="#command"><img src="multi-actions/blocks/twitch-command.png?raw=true" alt="Command" title="Twitch - Command" /></a>
<a href="#community-pay-forward"><img src="multi-actions/blocks/twitch-community-pay-forward.png?raw=true" alt="Community Pay Forward" title="Twitch - Community Pay Forward" /></a>
<a href="#community-sub"><img src="multi-actions/blocks/twitch-community-sub.png?raw=true" alt="Community Sub" title="Twitch - Community Sub" /></a>
<a href="#emote-only"><img src="multi-actions/blocks/twitch-emote-only.png?raw=true" alt="Emote Only" title="Twitch - Emote Only" /></a>
<a href="#followers-only"><img src="multi-actions/blocks/twitch-followers-only.png?raw=true" alt="Followers Only" title="Twitch - Followers Only" /></a>
<a href="#gift-paid-upgrade"><img src="multi-actions/blocks/twitch-gift-paid-upgrade.png?raw=true" alt="Gift Paid Upgrade" title="Twitch - Gift Paid Upgrade" /></a>
<a href="#host"><img src="multi-actions/blocks/twitch-host.png?raw=true" alt="Host" title="Twitch - Host" /></a>
<a href="#hosted"><img src="multi-actions/blocks/twitch-hosted.png?raw=true" alt="Hosted" title="Twitch - Hosted" /></a>
<a href="#info"><img src="multi-actions/blocks/twitch-info.png?raw=true" alt="Info" title="Twitch - Info" /></a>
<a href="#message"><img src="multi-actions/blocks/twitch-message.png?raw=true" alt="Message" title="Twitch - Message" /></a>
<a href="#message-delay"><img src="multi-actions/blocks/twitch-message-delay.png?raw=true" alt="Message Delay" title="Twitch - Message Delay" /></a>
<a href="#message-remove"><img src="multi-actions/blocks/twitch-message-remove.png?raw=true" alt="Message Remove" title="Twitch - Message Remove" /></a>
<a href="#delete-message"><img src="multi-actions/blocks/twitch-delete-message.png?raw=true" alt="Delete Message" title="Twitch - Delete Message" /></a>
<a href="#prime-community-gift"><img src="multi-actions/blocks/twitch-prime-community-gift.png?raw=true" alt="Prime Community Gift" title="Twitch - Prime Community Gift" /></a>
<a href="#prime-paid-upgrade"><img src="multi-actions/blocks/twitch-prime-paid-upgrade.png?raw=true" alt="Prime Paid Upgrade" title="Twitch - Prime Paid Upgrade" /></a>
<a href="#raid"><img src="multi-actions/blocks/twitch-raid.png?raw=true" alt="Raid" title="Twitch - Raid" /></a>
<a href="#raid-cancel"><img src="multi-actions/blocks/twitch-raid-cancel.png?raw=true" alt="Raid Cancel" title="Twitch - Raid Cancel" /></a>
<a href="#redemption"><img src="multi-actions/blocks/twitch-redemption.png?raw=true" alt="Redemption" title="Twitch - Redemption" /></a>
<a href="#reward-gift"><img src="multi-actions/blocks/twitch-reward-gift.png?raw=true" alt="Reward Gift" title="Twitch - Reward Gift" /></a>
<a href="#ritual"><img src="multi-actions/blocks/twitch-ritual.png?raw=true" alt="Ritual" title="Twitch - Ritual" /></a>
<a href="#slow"><img src="multi-actions/blocks/twitch-slow.png?raw=true" alt="Slow Mode" title="Twitch - Slow Mode" /></a>
<a href="#standard-pay-forward"><img src="multi-actions/blocks/twitch-standard-pay-forward.png?raw=true" alt="Standard Pay Forward" title="Twitch - Standard Pay Forward" /></a>
<a href="#sub"><img src="multi-actions/blocks/twitch-sub.png?raw=true" alt="Subscribe" title="Twitch - Subscribe" /></a>
<a href="#resub"><img src="multi-actions/blocks/twitch-resub.png?raw=true" alt="Subscribe Again" title="Twitch - Subscribe Again" /></a>
<a href="#sub-extend"><img src="multi-actions/blocks/twitch-sub-extend.png?raw=true" alt="Subscribe Extend" title="Twitch - Subscribe Extend" /></a>
<a href="#sub-gift"><img src="multi-actions/blocks/twitch-sub-gift.png?raw=true" alt="Subscribe Gift" title="Twitch - Subscribe Gift" /></a>
<a href="#subs-only"><img src="multi-actions/blocks/twitch-subs-only.png?raw=true" alt="Subscribers Only" title="Twitch - Subscribers Only" /></a>
<a href="#timeout"><img src="multi-actions/blocks/twitch-timeout.png?raw=true" alt="Timeout" title="Twitch - Timeout" /></a>
<a href="#unhost"><img src="multi-actions/blocks/twitch-unhost.png?raw=true" alt="Unhost" title="Twitch - Unhost" /></a>
<a href="#unique-message"><img src="multi-actions/blocks/twitch-unique-message.png?raw=true" alt="Unique Message" title="Twitch - Unique Message" /></a>
<a href="#whisper"><img src="multi-actions/blocks/twitch-whisper.png?raw=true" alt="Whisper" title="Twitch - Whisper" /></a>
