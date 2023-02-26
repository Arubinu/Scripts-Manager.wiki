This script allows you to program automatisms related to all available $\textcolor{orange}{Addons}$.
<br />It is possible to react to a $\textcolor{orange}{Twitch}$ message, or even when changing the $\textcolor{orange}{OBS\ Studio}$ scene, but I let you discover all this via the following blocks.

# Presentation

Here we will discuss the different possibilities and how to use a block.

<u>Some details:</u>
 - A right click on a block displays a cross to delete this block.
 - A double right click on a block creates a perfect copy.
 - It is possible to move blocks, but to move several at the same time you must first select them by holding down the `Shift` key.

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
 - <u>Export:</u> allows you to export only this block and the blocks connected to it (available only on green blocks),
 - <u>Delete all:</u> removes the block and all blocks connected to it.

## Hidden elements

Some parts of the blocks are hidden so that the block is as small as possible.
Click on the eye to show or hide these settings again.

## Connections

The connections are made between the outputs and the inputs of the blocks and only in this direction.
Three types of blocks are available:
 - <u>Green:</u> They are activated for example by an $\textcolor{orange}{Addons}$ and often return information,
 - <u>Orange:</u> They are activated by the blocks connected to their input,
 - <u>Violet:</u> Same as orange blocks, but can return one more data.

<u>Some details:</u>
 - A right click on a connection displays a cross to delete this connection.

## Variables

Blocks have many of their own variables that you can use in many ways.
<br />But the following variables are available for all blocks:
 - <u>date $\textit{\textcolor{lime}{(type:\ String)}}$:</u> complete date including all information such as time zone,
 - <u>date:locale $\textit{\textcolor{lime}{(type:\ String)}}$:</u> day, month, and year presented in local format (as is usually written for you),
 - <u>date:year $\textit{\textcolor{lime}{(type:\ Number)}}$:</u> current year,
 - <u>date:month $\textit{\textcolor{lime}{(type:\ Number)}}$:</u> current month,
 - <u>date:day $\textit{\textcolor{lime}{(type:\ Number)}}$:</u> current day,
 - <u>date:utc:year $\textit{\textcolor{lime}{(type:\ Number)}}$:</u> year in UTC format (without your time zone),
 - <u>date:utc:month $\textit{\textcolor{lime}{(type:\ Number)}}$:</u> month in UTC format (without your time zone),
 - <u>date:utc:day $\textit{\textcolor{lime}{(type:\ Number)}}$:</u> day in UTC format (without your time zone),
 - <u>time $\textit{\textcolor{lime}{(type:\ Number)}}$:</u> a number representing the time elapsed since January 1, 1970 (expressed in seconds),
 - <u>time:timezone:offset $\textit{\textcolor{lime}{(type:\ Number)}}$:</u> time offset from UTC (expressed in minutes),
 - <u>time:locale $\textit{\textcolor{lime}{(type:\ String)}}$:</u> hours, minutes, and seconds presented in local format (as is usually written for you),
 - <u>time:hours $\textit{\textcolor{lime}{(type:\ Number)}}$:</u> current hours,
 - <u>time:minutes $\textit{\textcolor{lime}{(type:\ Number)}}$:</u> current minutes,
 - <u>time:seconds $\textit{\textcolor{lime}{(type:\ Number)}}$:</u> current seconds,
 - <u>time:utc:hours $\textit{\textcolor{lime}{(type:\ Number)}}$:</u> hours in UTC format (without your time zone),
 - <u>time:utc:minutes $\textit{\textcolor{lime}{(type:\ Number)}}$:</u> minutes in UTC format (without your time zone, normally the same as yours),
 - <u>time:utc:seconds $\textit{\textcolor{lime}{(type:\ Number)}}$:</u> seconds in UTC format (without your time zone, normally the same as yours),
 - <u>block:previous:id $\textit{\textcolor{lime}{(type:\ Number)}}$:</u> the identifier of the block which led to the one where you are using the variable (also available when hovering over the title with the mouse),
 - <u>block:previous:type $\textit{\textcolor{lime}{(type:\ String)}}$:</u> the name of the section corresponding to the previous block (eg. $\textcolor{orange}{Spotify}$), so this will for example be the block that led to the $\textcolor{orange}{Variable\ Condition}$ block if this is the one you are using,
 - <u>block:previous:name $\textit{\textcolor{lime}{(type:\ String)}}$:</u> the name of the previous block,
 - <u>block:previous:title $\textit{\textcolor{lime}{(type:\ String)}}$:</u> the title of the previous block (often consisting of the whole `type` and `name` of the block),
 - <u>block:previous:input:exists $\textit{\textcolor{lime}{(type:\ Boolean)}}$:</u> if the previous block has inputs,
 - <u>block:previous:output:exists $\textit{\textcolor{lime}{(type:\ Boolean)}}$:</u> if the previous block has outputs (which should always be the case where you will use the variable),
 - <u>block:previous:input:connections $\textit{\textcolor{lime}{(type:\ Number)}}$:</u> the number of blocks connected to the input of the previous block,
 - <u>block:previous:output:connections $\textit{\textcolor{lime}{(type:\ Number)}}$:</u> the number of blocks connected to the output of the previous block.

$\textcolor{lightblue}{*}$: This star symbolizes that the input box supports variables (eg. `${twitch:user:display}` for the variable `twitch:user:display`, the characters before and after are important).

# Blocks

## Functionnality
<a href="#app-status"><img src="multi-actions/blocks/app-status.png?raw=true" alt="App Status" title="App Status" /></a>
<a href="#audio-play"><img src="multi-actions/blocks/audio-play.png?raw=true" alt="Audio Play" title="Audio Play" /></a>
<a href="#audio-stop"><img src="multi-actions/blocks/audio-stop.png?raw=true" alt="Audio Stop" title="Audio Stop" /></a>
<a href="#cooldown"><img src="multi-actions/blocks/cooldown.png?raw=true" alt="Cooldown" title="Cooldown" /></a>
<a href="#http-request"><img src="multi-actions/blocks/http-request.png?raw=true" alt="HTTP Request" title="HTTP Request" /></a>
<a href="#kill-app"><img src="multi-actions/blocks/kill-app.png?raw=true" alt="Kill App" title="Kill App" /></a>
<a href="#launch-app"><img src="multi-actions/blocks/launch-app.png?raw=true" alt="Launch App" title="Launch App" /></a>
<a href="#notification"><img src="multi-actions/blocks/notification.png?raw=true" alt="Notification" title="Notification" /></a>
<a href="#open-url"><img src="multi-actions/blocks/open-url.png?raw=true" alt="Open URL" title="Open URL" /></a>
<a href="#scripts-manager-launch"><img src="multi-actions/blocks/launch.png?raw=true" alt="Scripts Manager Launch" title="Scripts Manager Launch" /></a>
<a href="#self-timer"><img src="multi-actions/blocks/self-timer.png?raw=true" alt="Self-Timer" title="Self-Timer" /></a>
<a href="#socket-request"><img src="multi-actions/blocks/socket-request.png?raw=true" alt="Socket Request" title="Socket Request" /></a>
<a href="#toggle-block"><img src="multi-actions/blocks/toggle-block.png?raw=true" alt="Toggle Block" title="Toggle Block" /></a>
<a href="#usb-detection"><img src="multi-actions/blocks/usb-detection.png?raw=true" alt="USB Detection" title="USB Detection" /></a>
<a href="#variable-condition"><img src="multi-actions/blocks/variable-condition.png?raw=true" alt="Variable Condition" title="Variable Condition" /></a>
<a href="#variable-increment"><img src="multi-actions/blocks/variable-increment.png?raw=true" alt="Variable Increment" title="Variable Increment" /></a>
<a href="#variable-remove"><img src="multi-actions/blocks/variable-remove.png?raw=true" alt="Variable Remove" title="Variable Remove" /></a>
<a href="#variable-setter"><img src="multi-actions/blocks/variable-setter.png?raw=true" alt="Variable Setter" title="Variable Setter" /></a>
<a href="#websocket-request"><img src="multi-actions/blocks/websocket-request.png?raw=true" alt="WebSocket Request" title="WebSocket Request" /></a>

### App Status

<table>
  <tr>
    <td width="200"><a href="multi-actions/visuals/outputs-app-status.png?raw=true"><img src="multi-actions/visuals/outputs-app-status.png?raw=true" alt="" /></a></td>
    <td>Checks every 5 seconds if an application has started or stopped.
      <br /><br /><u>Application:</u> by clicking on the ellipsis, a dialog box will open asking for the targeted program.
      <br /><u>State:</u>
      <ul>
        <li><u>Launch:</u> when the application is launched.</li>
        <li><u>Closing:</u> when the application has stopped.</li>
      </ul>
      <br /><img src="multi-actions/output.png?raw=true" width="12" alt="" /> This block returns the following variables:
      <ul>
        <li><u>app-status:id $\textit{\textcolor{lime}{(scope:\ Next,\ type:\ Number)}}$:</u> identifier of the detected process.</li>
        <li><u>app-status:name $\textit{\textcolor{lime}{(scope:\ Next,\ type:\ String)}}$:</u> name of the detected process (without the program extension).</li>
        <li><u>app-status:path $\textit{\textcolor{lime}{(scope:\ Next,\ type:\ String)}}$:</u> application file path.</li>
        <li><u>app-status:lanched $\textit{\textcolor{lime}{(scope:\ Next,\ type:\ Boolean)}}$:</u> whether the application has just started or stopped.</li>
      </ul>
    </td>
  </tr>
</table>

### Audio Play

<table>
  <tr>
    <td width="200"><a href="multi-actions/visuals/inputs-audio-play.png?raw=true"><img src="multi-actions/visuals/inputs-audio-play.png?raw=true" alt="" /></a></td>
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
    <td width="200"><a href="multi-actions/visuals/inputs-audio-stop.png?raw=true"><img src="multi-actions/visuals/inputs-audio-stop.png?raw=true" alt="" /></a></td>
    <td>Stops playing all current sounds, played by the $\textcolor{orange}{Audio\ Play}$ block.</td>
  </tr>
</table>

### Cooldown

<table>
  <tr>
    <td width="200"><a href="multi-actions/visuals/both-cooldown.png?raw=true"><img src="multi-actions/visuals/both-cooldown.png?raw=true" alt="" /></a></td>
    <td>Uses the variable system to prevent the activation of the following blocks as long as the delay between two activations is not respected.
      <br /><br /><u>Variable name:</u> a variable name is automatically generated, but you can choose a more convenient name.
      <br /><u>Time:</u> minimum delay before letting the action pass to the next block. 
    </td>
  </tr>
</table>

### HTTP Request

<table>
  <tr>
    <td width="200"><a href="multi-actions/visuals/both-http-request.png?raw=true"><img src="multi-actions/visuals/both-http-request.png?raw=true" alt="" /></a></td>
    <td>Send a request (like a web browser) to the given address.
      <br /><br /><u>URL $\textcolor{lightblue}{*}$:</u> the internet address to which to make the request.
      <br /><u>Method:</u> the method can have several values such as GET, POST, PUT, DELETE, and many others.
      <br /><br /><img src="multi-actions/output.png?raw=true" width="12" alt="" /> This block returns the following variables:
      <ul>
        <li><u>http-request:status $\textit{\textcolor{lime}{(scope:\ Next,\ type:\ Number)}}$:</u> the HTTP code returned by the targeted site (eg. 404).</li>
        <li><u>http-request:body $\textit{\textcolor{lime}{(scope:\ Next,\ type:\ String)}}$:</u> the data returned by the site in question (often in HTML or JSON format).</li>
      </ul>
    </td>
  </tr>
</table>

### Kill App

<table>
  <tr>
    <td width="200"><a href="multi-actions/visuals/inputs-kill-app.png?raw=true"><img src="multi-actions/visuals/inputs-kill-app.png?raw=true" alt="" /></a></td>
    <td>Closes the selected program (forced close).
      <br /><br /><u>Application:</u> by clicking on the ellipsis, a dialog box will open asking for the program to close.
    </td>
  </tr>
</table>

### Launch App

<table>
  <tr>
    <td width="200"><a href="multi-actions/visuals/both-launch-app.png?raw=true"><img src="multi-actions/visuals/both-launch-app.png?raw=true" alt="" /></a></td>
    <td>Launches the selected program.
      <br /><br /><u>Application:</u> by clicking on the ellipsis, a dialog box will open asking for the program to launch.
    </td>
  </tr>
</table>

### Notification

<table>
  <tr>
    <td width="200"><a href="multi-actions/visuals/inputs-notification.png?raw=true"><img src="multi-actions/visuals/inputs-notification.png?raw=true" alt="" /></a></td>
    <td>Opens a small notification box at the bottom right of the screen.
      <br /><br /><u>Title $\textcolor{lightblue}{*}$:</u> bold text noted above the message (leaving empty, it will be replaced by $\textcolor{orange}{Scripts\ Manager}$).
      <br /><u>Message $\textcolor{lightblue}{*}$:</u> it indicates the intention of the notification (eg. Launch of the current stream...).
      <br /><u>Icon:</u> by clicking on the ellipsis, a dialog box will open asking for the icon to be displayed to the left of the title and message (leaving empty, it will be replaced by the $\textcolor{orange}{Scripts\ Manager}$ icon).
      <br /><br /><img src="multi-actions/input.png?raw=true" width="12" alt="" /> This block receives the following variables:
      <ul>
        <li><u>notification:icon $\textit{\textcolor{lime}{(scope:\ Next,\ type:\ String)}}$:</u> replaces notification icon if not set.</li>
      </ul>
    </td>
  </tr>
</table>

### Open URL

<table>
  <tr>
    <td width="200"><a href="multi-actions/visuals/inputs-open-url.png?raw=true"><img src="multi-actions/visuals/inputs-open-url.png?raw=true" alt="" /></a></td>
    <td>Opens the requested web address directly in the default browser.
      <br /><br /><u>Address $\textcolor{lightblue}{*}$:</u> address of the web page to open in the browser.
    </td>
  </tr>
</table>

### Scripts Manager Launch

<table>
  <tr>
    <td width="200"><a href="multi-actions/visuals/outputs-launch.png?raw=true"><img src="multi-actions/visuals/outputs-launch.png?raw=true" alt="" /></a></td>
    <td>Activated only when launching $\textcolor{orange}{Scripts\ Manager}$.
      <br />It can be used for example to launch an infinite loop (if the program is already launched, use the $\textcolor{orange}{Test}$ option to launch the action once).
    </td>
  </tr>
</table>

### Self-Timer

<table>
  <tr>
    <td width="200"><a href="multi-actions/visuals/both-self-timer.png?raw=true"><img src="multi-actions/visuals/both-self-timer.png?raw=true" alt="" /></a></td>
    <td>Ideal for waiting before doing an action.
      <br />Often used in parallel with another action (eg. displaying a $\textcolor{orange}{Twitch}$ source and in parallel waiting 5 seconds then hiding the source)
    </td>
  </tr>
</table>

### Socket Request

<table>
  <tr>
    <td width="200"><a href="multi-actions/visuals/both-socket-request.png?raw=true"><img src="multi-actions/visuals/both-socket-request.png?raw=true" alt="" /></a></td>
    <td>Sending data to a socket server.
      <br /><br /><u>IPv4 $\textcolor{lightblue}{*}$:</u> IP address of the server receiving the request.
      <br /><u>Port:</u> the port is a number which also makes it possible to deduce where to send the request (depending on the server in question).
      <br /><u>Data $\textcolor{lightblue}{*}$:</u> written data is sent as is.
    </td>
  </tr>
</table>

### Toggle Block

<table>
  <tr>
    <td width="200">
      <a href="multi-actions/visuals/outputs-toggle-block.png?raw=true"><img src="multi-actions/visuals/outputs-toggle-block.png?raw=true" alt="" /></a>
      <br /><a href="multi-actions/visuals/inputs-toggle-block.png?raw=true"><img src="multi-actions/visuals/inputs-toggle-block.png?raw=true" alt="" /></a>
    </td>
    <td>Reacts like or depending on the $\textcolor{orange}{Enable}$ option.
      <br /><br /><u>Block ID:</u> the identifier of the block which is going to be or to activate/deactivate (it can be found by hovering over the title of the blocks).
      <br /><u>State:</u>
      <ul>
        <li><u>On:</u> reacts when activated for green block or active for orange block.</li>
        <li><u>Both:</u> reacts as much to activation as to deactivation.</li>
        <li><u>Toggle:</u> if the state is $\textcolor{orange}{On}$, it will change to $\textcolor{orange}{Off}$, and vice versa.</li>
        <li><u>Off:</u> reacts when deactivated for green block or deactivated for orange block.</li>
      </ul>
    </td>
  </tr>
</table>

### USB Detection

<table>
  <tr>
    <td width="200"><a href="multi-actions/visuals/outputs-usb-detection.png?raw=true"><img src="multi-actions/visuals/outputs-usb-detection.png?raw=true" alt="" /></a></td>
    <td>Detects the connection as well as the disconnection of a USB peripheral.
      <br /><br /><u>Device:</u> peripheral name to wait for (if left blank, will wait for all peripheral).
      <br /><u>State:</u>
      <ul>
        <li><u>Connection:</u> when connecting a peripheral.</li>
        <li><u>Disconnection:</u> when disconnecting a peripheral.</li>
      </ul>
      <br /><img src="multi-actions/output.png?raw=true" width="12" alt="" /> This block returns the following variables:
      <ul>
        <li><u>usb-detection:name $\textit{\textcolor{lime}{(scope:\ Next,\ type:\ String)}}$:</u> peripheral name given by the manufacturer.</li>
        <li><u>usb-detection:manufacturer $\textit{\textcolor{lime}{(scope:\ Next,\ type:\ String)}}$:</u> name of the manufacturer of this peripheral.</li>
        <li><u>usb-detection:serial $\textit{\textcolor{lime}{(scope:\ Next,\ type:\ String)}}$:</u> serial number, if there is one.</li>
        <li><u>usb-detection:connected $\textit{\textcolor{lime}{(scope:\ Next,\ type:\ Boolean)}}$:</u> whether the device is connected or disconnected.</li>
      </ul>
    </td>
  </tr>
</table>

### Variable Condition

<table>
  <tr>
    <td width="200"><a href="multi-actions/visuals/both-variable-condition.png?raw=true"><img src="multi-actions/visuals/both-variable-condition.png?raw=true" alt="" /></a></td>
    <td>Prevents going to the next action if the configured terms are not respected (take the variable of the first scope that is available: $\textcolor{orange}{Next}$, then $\textcolor{orange}{Local}$, and finally $\textcolor{orange}{Global}$).
      <br /><br /><u>Value 1 $\textcolor{lightblue}{*}$:</u> the input value to compare.
      <br /><u>Condition:</u> the condition depends on the type of variable, by choosing $\textcolor{orange}{Equal}$, $\textcolor{orange}{Value\ 1}$ must be identical to $\textcolor{orange}{Value\ 2}$ to activate the following connected blocks.
      <br /><u>Value 2 $\textcolor{lightblue}{*}$:</u> will be compared to $\textcolor{orange}{Value\ 1}$ depending on the $\textcolor{orange}{Condition}$ you choose.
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
    <td width="200"><a href="multi-actions/visuals/both-variable-increment.png?raw=true"><img src="multi-actions/visuals/both-variable-increment.png?raw=true" alt="" /></a></td>
    <td>Adds or removes the chosen number to the variable (consider the variable at 0 if it is not defined).
      <br />Can be used to count for example the number of $\textcolor{orange}{Twtich}$ messages received.
      <br /><br /><u>Variable name:</u> name of the numeric variable that will be incremented or decremented.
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

### Variable Remove

<table>
  <tr>
    <td width="200"><a href="multi-actions/visuals/both-variable-remove.png?raw=true"><img src="multi-actions/visuals/both-variable-remove.png?raw=true" alt="" /></a></td>
    <td>Deletes a variable in the chosen scope.
      <br /><br /><u>Variable name:</u> name of the variable that will be deleted.
      <br /><u>Scope:</u>
      <ul>
        <li><u>Global:</u> will make the variable available for all $\textcolor{orange}{Multi\ Actions}$.</li>
        <li><u>Local:</u> will only be accessible for the module where the block is located.</li>
        <li><u>Next:</u> will give the variable to the blocks connected at the output of this block.</li>
      </ul>
    </td>
  </tr>
</table>

### Variable Replace

<table>
  <tr>
    <td width="200"><a href="multi-actions/visuals/both-variable-replace.png?raw=true"><img src="multi-actions/visuals/both-variable-replace.png?raw=true" alt="" /></a></td>
    <td>Replaces a term contained one or more times in the given value.
      <br /><br /><u>Variable name:</u> name of the variable that will receive the modification.
      <br /><u>Value $\textcolor{lightblue}{*}$:</u> the input value in which to search.
      <br /><u>Search $\textcolor{lightblue}{*}$:</u> the search term in $\textcolor{orange}{Value}$ which will be replaced.
      <br /><u>Replace $\textcolor{lightblue}{*}$:</u> term by which $\textcolor{orange}{Search}$ will be replaced.
      <br /><u>Replace all:</u> replaces all terms found (if unchecked, only replaces the first one found).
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
    <td width="200"><a href="multi-actions/visuals/both-variable-setter.png?raw=true"><img src="multi-actions/visuals/both-variable-setter.png?raw=true" alt="" /></a></td>
    <td>Gives the value given to a variable by specifying its scope.
      <br /><br /><u>Variable name:</u> name of the variable that will receive the value.
      <br /><u>Value $\textcolor{lightblue}{*}$:</u> the input value that will be stored in the variable.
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

### Websocket Request

<table>
  <tr>
    <td width="200"><a href="multi-actions/visuals/both-websocket-request.png?raw=true"><img src="multi-actions/visuals/both-websocket-request.png?raw=true" alt="" /></a></td>
    <td>Sending data to a websocket server.
      <br /><br /><u>URL $\textcolor{lightblue}{*}$:</u> address often including the communication port to the server.
      <br /><u>Data $\textcolor{lightblue}{*}$:</u> written data is sent as is.
    </td>
  </tr>
</table>

## Discord
<a href="#webhook---embed"><img src="multi-actions/blocks/discord-webhook-embed.png?raw=true" alt="Webhook Embed" title="Discord - Webhook Embed" /></a>
<a href="#webhook---message"><img src="multi-actions/blocks/discord-webhook-message.png?raw=true" alt="Webhook Message" title="Discord - Webhook Message" /></a>

### Discord - Webhook Embed

<table>
  <tr>
    <td width="300"><a href="multi-actions/visuals/inputs-discord-webhook-embed.png?raw=true"><img src="multi-actions/visuals/inputs-discord-webhook-embed.png?raw=true" alt="" /></a></td>
    <td>Allows you to send a block message in a $\textcolor{orange}{Discord}$ channel.
      <br />You must first go to the settings of the channel in question in $\textcolor{orange}{Integrations}$ > $\textcolor{orange}{Create\ a\ Webhooks}$.
      <br />All you have to do is $\textcolor{orange}{Copy\ the\ webhook\ URL}$ of the bot you just created, and enter it in the appropriate field of the block.
      <br /><br /><u>Title $\textcolor{lightblue}{*}$:</u> published title.
      <br /><u>URL $\textcolor{lightblue}{*}$:</u> click redirect address.
      <br /><u>Thumbnail:</u> small image in the upper right corner.
      <br /><u>Big Image:</u> large image placed below the block information.
      <br /><u>Webhook:</u> URL retrieved from $\textcolor{orange}{Discord}$ room settings.
      <br /><u>Message $\textcolor{lightblue}{*}$:</u> placed above the block (can contain $\textcolor{orange}{@everyone}$ if needed).
      <br /><u>Inline 1 $\textcolor{lightblue}{*}$:</u> title and text of the first column of information.
      <br /><u>Inline 2 $\textcolor{lightblue}{*}$:</u> title and text of the second column of information.
      <br /><br /><img src="multi-actions/input.png?raw=true" width="12" alt="" /> This block receives the following variables:
      <ul>
        <li><u>discord:thumbnail $\textit{\textcolor{lime}{(scope:\ Next,\ type:\ String)}}$:</u> replace message thumbnail if not set.</li>
        <li><u>discord:big-image $\textit{\textcolor{lime}{(scope:\ Next,\ type:\ String)}}$:</u> replaces the large message image if not set.</li>
      </ul>
    </td>
  </tr>
</table>

### Discord - Webhook Message

<table>
  <tr>
    <td width="300"><a href="multi-actions/visuals/inputs-discord-webhook-message.png?raw=true"><img src="multi-actions/visuals/inputs-discord-webhook-message.png?raw=true" alt="" /></a></td>
    <td>Allows you to send a message in a $\textcolor{orange}{Discord}$ channel.
      <br />You must first go to the settings of the channel in question in $\textcolor{orange}{Integrations}$ > $\textcolor{orange}{Create\ a\ Webhooks}$.
      <br />All you have to do is $\textcolor{orange}{Copy\ the\ webhook\ URL}$ of the bot you just created, and enter it in the appropriate field of the block.
      <br /><br /><u>Webhook:</u> URL retrieved from $\textcolor{orange}{Discord}$ room settings.
      <br /><u>Message $\textcolor{lightblue}{*}$:</u> message published on the webhook channel (can contain $\textcolor{orange}{@everyone}$ if needed).
    </td>
  </tr>
</table>

## OBS Studio
<a href="#obs-studio---connection"><img src="multi-actions/blocks/obs-studio-connection.png?raw=true" alt="Connection" title="OBS Studio - Connection" /></a>
<a href="#obs-studio---exit"><img src="multi-actions/blocks/obs-studio-exit.png?raw=true" alt="Exit" title="OBS Studio - Exit" /></a>
<a href="#obs-studio---recording"><img src="multi-actions/blocks/obs-studio-recording.png?raw=true" alt="Recording" title="OBS Studio - Recording" /></a>
<a href="#obs-studio---replay"><img src="multi-actions/blocks/obs-studio-replay.png?raw=true" alt="Replay" title="OBS Studio - Replay" /></a>
<a href="#obs-studio---save-replay"><img src="multi-actions/blocks/obs-studio-save-replay.png?raw=true" alt="Save Replay" title="OBS Studio - Save Replay" /></a>
<a href="#obs-studio---set-text"><img src="multi-actions/blocks/obs-studio-set-text.png?raw=true" alt="Set Text" title="OBS Studio - Set Text" /></a>
<a href="#obs-studio---streaming"><img src="multi-actions/blocks/obs-studio-streaming.png?raw=true" alt="Streaming" title="OBS Studio - Streaming" /></a>
<a href="#obs-studio---switch-scene"><img src="multi-actions/blocks/obs-studio-switch-scene.png?raw=true" alt="Switch Scene" title="OBS Studio - Switch Scene" /></a>
<a href="#obs-studio---source-selected"><img src="multi-actions/blocks/obs-studio-source-selected.png?raw=true" alt="Source Selected" title="OBS Studio - Source Selected" /></a>
<a href="#obs-studio---lock-source"><img src="multi-actions/blocks/obs-studio-lock-source.png?raw=true" alt="Lock Source" title="OBS Studio - Lock Source" /></a>
<a href="#obs-studio---toggle-source"><img src="multi-actions/blocks/obs-studio-toggle-source.png?raw=true" alt="Toggle Source" title="OBS Studio - Toggle Source" /></a>
<a href="#obs-studio---toggle-filter"><img src="multi-actions/blocks/obs-studio-toggle-filter.png?raw=true" alt="Toggle Filter" title="OBS Studio - Toggle Filter" /></a>
<a href="#obs-studio---virtual-camera"><img src="multi-actions/blocks/obs-studio-virtualcam.png?raw=true" alt="Virtual Camera" title="OBS Studio - Virtual Camera" /></a>

### OBS Studio - Connection

<table>
  <tr>
    <td width="200"><a href="multi-actions/visuals/outputs-obs-studio-connection.png?raw=true"><img src="multi-actions/visuals/outputs-obs-studio-connection.png?raw=true" alt="" /></a></td>
    <td>When attempting to connect or disconnect from $\textcolor{orange}{OBS\ Studio}$.
      <br /><br /><u>State:</u>
      <ul>
        <li><u>Opened:</u> when connecting to the websocket.</li>
        <li><u>Closed:</u> when disconnecting the websocket.</li>
      </ul>
      <br /><img src="multi-actions/output.png?raw=true" width="12" alt="" /> This block returns the following variables:
      <ul>
        <li><u>obs-studio:connection $\textit{\textcolor{lime}{(scope:\ Global,\ type:\ Boolean)}}$:</u> allows to know if $\textcolor{orange}{OBS\ Studio}$ is connected to $\textcolor{orange}{Scripts\ Manager}$.</li>
      </ul>
    </td>
  </tr>
</table>

### OBS Studio - Exit

<table>
  <tr>
    <td width="200"><a href="multi-actions/visuals/outputs-obs-studio-exit.png?raw=true"><img src="multi-actions/visuals/outputs-obs-studio-exit.png?raw=true" alt="" /></a></td>
    <td>Specifies that $\textcolor{orange}{OBS\ Studio}$ has been closed.</td>
  </tr>
</table>

### OBS Studio - Recording

<table>
  <tr>
    <td width="200">
      <a href="multi-actions/visuals/outputs-obs-studio-recording.png?raw=true"><img src="multi-actions/visuals/outputs-obs-studio-recording.png?raw=true" alt="" /></a>
      <br /><a href="multi-actions/visuals/inputs-obs-studio-recording.png?raw=true"><img src="multi-actions/visuals/inputs-obs-studio-recording.png?raw=true" alt="" /></a>
    </td>
    <td>When recording starts or stops, or to choose what to do.
      <br /><br /><u>State:</u>
      <ul>
        <li><u>On:</u> reacts when activated for green block or active for orange block.</li>
        <li><u>Both:</u> reacts as much to activation as to deactivation.</li>
        <li><u>Toggle:</u> if the state is $\textcolor{orange}{On}$, it will change to $\textcolor{orange}{Off}$, and vice versa.</li>
        <li><u>Off:</u> reacts when deactivated for green block or deactivated for orange block.</li>
      </ul>
      <br /><img src="multi-actions/output.png?raw=true" width="12" alt="" /> This block returns the following variables:
      <ul>
        <li><u>obs-studio:recording $\textit{\textcolor{lime}{(scope:\ Global,\ type:\ Boolean)}}$:</u> allows you to know if a recording is in progress or not.</li>
      </ul>
    </td>
  </tr>
</table>

### OBS Studio - Replay

<table>
  <tr>
    <td width="200">
      <a href="multi-actions/visuals/outputs-obs-studio-replay.png?raw=true"><img src="multi-actions/visuals/outputs-obs-studio-replay.png?raw=true" alt="" /></a>
      <br /><a href="multi-actions/visuals/inputs-obs-studio-replay.png?raw=true"><img src="multi-actions/visuals/inputs-obs-studio-replay.png?raw=true" alt="" /></a>
    </td>
    <td>When replay starts or stops, or to choose what to do.
      <br /><br /><u>State:</u>
      <ul>
        <li><u>On:</u> reacts when activated for green block or active for orange block.</li>
        <li><u>Both:</u> reacts as much to activation as to deactivation.</li>
        <li><u>Toggle:</u> if the state is $\textcolor{orange}{On}$, it will change to $\textcolor{orange}{Off}$, and vice versa.</li>
        <li><u>Off:</u> reacts when deactivated for green block or deactivated for orange block.</li>
      </ul>
      <br /><img src="multi-actions/output.png?raw=true" width="12" alt="" /> This block returns the following variables:
      <ul>
        <li><u>obs-studio:replay $\textit{\textcolor{lime}{(scope:\ Global,\ type:\ Boolean)}}$:</u> allows you to know if a replay is in progress or not.</li>
      </ul>
    </td>
  </tr>
</table>

### OBS Studio - Save Replay

<table>
  <tr>
    <td width="200">
      <a href="multi-actions/visuals/outputs-obs-studio-save-replay.png?raw=true"><img src="multi-actions/visuals/outputs-obs-studio-save-replay.png?raw=true" alt="" /></a>
      <br /><a href="multi-actions/visuals/inputs-obs-studio-save-replay.png?raw=true"><img src="multi-actions/visuals/inputs-obs-studio-save-replay.png?raw=true" alt="" /></a>
    </td>
    <td>When the recording is saved or to save it.</td>
  </tr>
</table>

### OBS Studio - Set Text

<table>
  <tr>
    <td width="200"><a href="multi-actions/visuals/inputs-obs-studio-set-text.png?raw=true"><img src="multi-actions/visuals/inputs-obs-studio-set-text.png?raw=true" alt="" /></a></td>
    <td>Changes the content of a text source.
      <br /><br /><u>Source name:</u> list all existing text sources.
      <br /><u>Text $\textcolor{lightblue}{*}$:</u> the input value to put in the source.
    </td>
  </tr>
</table>

### OBS Studio - Streaming

<table>
  <tr>
    <td width="200">
      <a href="multi-actions/visuals/outputs-obs-studio-streaming.png?raw=true"><img src="multi-actions/visuals/outputs-obs-studio-streaming.png?raw=true" alt="" /></a>
      <br /><a href="multi-actions/visuals/inputs-obs-studio-streaming.png?raw=true"><img src="multi-actions/visuals/inputs-obs-studio-streaming.png?raw=true" alt="" /></a>
    </td>
    <td>When streaming starts or stops, or to choose what to do.
      <br /><br /><u>State:</u>
      <ul>
        <li><u>On:</u> reacts when activated for green block or active for orange block.</li>
        <li><u>Both:</u> reacts as much to activation as to deactivation.</li>
        <li><u>Toggle:</u> if the state is $\textcolor{orange}{On}$, it will change to $\textcolor{orange}{Off}$, and vice versa.</li>
        <li><u>Off:</u> reacts when deactivated for green block or deactivated for orange block.</li>
      </ul>
      <br /><img src="multi-actions/output.png?raw=true" width="12" alt="" /> This block returns the following variables:
      <ul>
        <li><u>obs-studio:streaming $\textit{\textcolor{lime}{(scope:\ Global,\ type:\ Boolean)}}$:</u> allows you to know if a streaming is in progress or not.</li>
      </ul>
    </td>
  </tr>
</table>

### OBS Studio - Switch Scene

<table>
  <tr>
    <td width="200">
      <a href="multi-actions/visuals/outputs-obs-studio-switch-scene.png?raw=true"><img src="multi-actions/visuals/outputs-obs-studio-switch-scene.png?raw=true" alt="" /></a>
      <br /><a href="multi-actions/visuals/inputs-obs-studio-switch-scene.png?raw=true"><img src="multi-actions/visuals/inputs-obs-studio-switch-scene.png?raw=true" alt="" /></a>
    </td>
    <td>When changing scene or to change scene (green block reacts to all changes if no scene is selected).
      <br /><br /><u>Scene name:</u> list all existing scenes (if left blank, reacts for everyone).
      <br /><br /><img src="multi-actions/output.png?raw=true" width="12" alt="" /> This block returns the following variables:
      <ul>
        <li><u>obs-studio:switch-scene $\textit{\textcolor{lime}{(scope:\ Global,\ type:\ String)}}$:</u> gives the name of the currently displayed scene.</li>
      </ul>
    </td>
  </tr>
</table>

### OBS Studio - Source Selected

<table>
  <tr>
    <td width="200"><a href="multi-actions/visuals/outputs-obs-studio-source-selected.png?raw=true"><img src="multi-actions/visuals/outputs-obs-studio-source-selected.png?raw=true" alt="" /></a></td>
    <td>When a source is selected in the source list of $\textcolor{orange}{OBS\ Studio}$.
      <br /><br /><u>Scene name:</u> list all existing scenes (if left blank, reacts for everyone).
      <br /><u>Source name:</u> list all existing sources (if left blank, reacts for everyone).
      <br /><br /><img src="multi-actions/output.png?raw=true" width="12" alt="" /> This block returns the following variables:
      <ul>
        <li><u>obs-studio:source-selected:id $\textit{\textcolor{lime}{(scope:\ Next,\ type:\ Number)}}$:</u> identifier of the selected source.</li>
        <li><u>obs-studio:source-selected:name $\textit{\textcolor{lime}{(scope:\ Next,\ type:\ String)}}$:</u> selected source name.</li>
      </ul>
    </td>
  </tr>
</table>

### OBS Studio - Lock Source

<table>
  <tr>
    <td width="200">
      <a href="multi-actions/visuals/outputs-obs-studio-lock-source.png?raw=true"><img src="multi-actions/visuals/outputs-obs-studio-lock-source.png?raw=true" alt="" /></a>
      <br /><a href="multi-actions/visuals/inputs-obs-studio-lock-source.png?raw=true"><img src="multi-actions/visuals/inputs-obs-studio-lock-source.png?raw=true" alt="" /></a>
    </td>
    <td>When a source is locked or unlocked (small padlock) in the list of sources in $\textcolor{orange}{OBS\ Studio}$.
      <br /><br /><u>Scene name:</u> list all existing scenes (if left blank, reacts for everyone).
      <br /><u>Source name:</u> list all existing sources (if left blank, reacts for everyone).
      <br /><u>State:</u>
      <ul>
        <li><u>On:</u> reacts when activated for green block or active for orange block.</li>
        <li><u>Toggle:</u> if the state is $\textcolor{orange}{On}$, it will change to $\textcolor{orange}{Off}$, and vice versa.</li>
        <li><u>Off:</u> reacts when deactivated for green block or deactivated for orange block.</li>
      </ul>
      <br /><img src="multi-actions/output.png?raw=true" width="12" alt="" /> This block returns the following variables:
      <ul>
        <li><u>obs-studio:lock-source:id $\textit{\textcolor{lime}{(scope:\ Next,\ type:\ Number)}}$:</u> source id locked or unlocked.</li>
        <li><u>obs-studio:lock-source:name $\textit{\textcolor{lime}{(scope:\ Next,\ type:\ String)}}$:</u> source name locked or unlocked.</li>
        <li><u>obs-studio:lock-source:locked $\textit{\textcolor{lime}{(scope:\ Next,\ type:\ Boolean)}}$:</u> whether the source is locked or unlocked.</li>
      </ul>
    </td>
  </tr>
</table>

### OBS Studio - Toggle Source

<table>
  <tr>
    <td width="200">
      <a href="multi-actions/visuals/outputs-obs-studio-toggle-source.png?raw=true"><img src="multi-actions/visuals/outputs-obs-studio-toggle-source.png?raw=true" alt="" /></a>
      <br /><a href="multi-actions/visuals/inputs-obs-studio-toggle-source.png?raw=true"><img src="multi-actions/visuals/inputs-obs-studio-toggle-source.png?raw=true" alt="" /></a>
    </td>
    <td>When a source is enabled or disabled (little eye) in the source list of $\textcolor{orange}{OBS\ Studio}$.
      <br /><br /><u>Scene name:</u> list all existing scenes (if left blank, reacts for everyone).
      <br /><u>Source name:</u> list all existing sources (if left blank, reacts for everyone).
      <br /><u>State:</u>
      <ul>
        <li><u>Show:</u> reacts when activated for green block or active for orange block.</li>
        <li><u>Toggle:</u> if the state is $\textcolor{orange}{Show}$, it will change to $\textcolor{orange}{Hide}$, and vice versa.</li>
        <li><u>Hide:</u> reacts when deactivated for green block or deactivated for orange block.</li>
      </ul>
      <br /><img src="multi-actions/output.png?raw=true" width="12" alt="" /> This block returns the following variables:
      <ul>
        <li><u>obs-studio:toggle-source:id $\textit{\textcolor{lime}{(scope:\ Next,\ type:\ Number)}}$:</u> source id.</li>
        <li><u>obs-studio:toggle-source:name $\textit{\textcolor{lime}{(scope:\ Next,\ type:\ String)}}$:</u> source name.</li>
        <li><u>obs-studio:toggle-source:scene $\textit{\textcolor{lime}{(scope:\ Next,\ type:\ String)}}$:</u> name of the scene where the source is located.</li>
        <li><u>obs-studio:toggle-source:enabled $\textit{\textcolor{lime}{(scope:\ Next,\ type:\ Boolean)}}$:</u> whether the source is activated or deactivated.</li>
      </ul>
    </td>
  </tr>
</table>

### OBS Studio - Toggle Filter

<table>
  <tr>
    <td width="200">
      <a href="multi-actions/visuals/outputs-obs-studio-toggle-filter.png?raw=true"><img src="multi-actions/visuals/outputs-obs-studio-toggle-filter.png?raw=true" alt="" /></a>
      <br /><a href="multi-actions/visuals/inputs-obs-studio-toggle-filter.png?raw=true"><img src="multi-actions/visuals/inputs-obs-studio-toggle-filter.png?raw=true" alt="" /></a>
    </td>
    <td>When the filter of a source is activated or deactivated (small eye) in the list of filters of this source on $\textcolor{orange}{OBS\ Studio}$.
      <br /><br /><u>Source name:</u> list all existing sources (if left blank, reacts for everyone).
      <br /><u>Filter name:</u> lists the filters present on the selected source (if left blank, reacts for everyone).
      <br /><u>State:</u>
      <ul>
        <li><u>Show:</u> reacts when activated for green block or active for orange block.</li>
        <li><u>Toggle:</u> if the state is $\textcolor{orange}{Show}$, it will change to $\textcolor{orange}{Hide}$, and vice versa.</li>
        <li><u>Hide:</u> reacts when deactivated for green block or deactivated for orange block.</li>
      </ul>
      <br /><img src="multi-actions/output.png?raw=true" width="12" alt="" /> This block returns the following variables:
      <ul>
        <li><u>obs-studio:toggle-filter:name $\textit{\textcolor{lime}{(scope:\ Next,\ type:\ String)}}$:</u> filter name.</li>
        <li><u>obs-studio:toggle-filter:source $\textit{\textcolor{lime}{(scope:\ Next,\ type:\ String)}}$:</u> source name of this filter.</li>
        <li><u>obs-studio:toggle-filter:enabled $\textit{\textcolor{lime}{(scope:\ Next,\ type:\ Boolean)}}$:</u> source name of this filter.</li>
      </ul>
    </td>
  </tr>
</table>

### OBS Studio - Virtual Camera

<table>
  <tr>
    <td width="200">
      <a href="multi-actions/visuals/outputs-obs-studio-virtualcam.png?raw=true"><img src="multi-actions/visuals/outputs-obs-studio-virtualcam.png?raw=true" alt="" /></a>
      <br /><a href="multi-actions/visuals/inputs-obs-studio-virtualcam.png?raw=true"><img src="multi-actions/visuals/inputs-obs-studio-virtualcam.png?raw=true" alt="" /></a>
    </td>
    <td>When the virtual camera is enabled or disabled.
      <br /><br /><u>State:</u>
      <ul>
        <li><u>Start:</u> reacts when activated for green block or active for orange block.</li>
        <li><u>Toggle:</u> if the state is $\textcolor{orange}{Start}$, it will change to $\textcolor{orange}{Stop}$, and vice versa.</li>
        <li><u>Stop:</u> reacts when deactivated for green block or deactivated for orange block.</li>
      </ul>
      <br /><img src="multi-actions/output.png?raw=true" width="12" alt="" /> This block returns the following variables:
      <ul>
        <li><u>obs-studio:virtualcam $\textit{\textcolor{lime}{(scope:\ Global,\ type:\ Boolean)}}$:</u> allows you to know if the virtual camera is in progress or not.</li>
      </ul>
    </td>
  </tr>
</table>

## Spotify
<a href="#add-to-queue"><img src="multi-actions/blocks/spotify-add-to-queue.png?raw=true" alt="Add To Queue" title="Spotify - Add To Queue" /></a>
<a href="#playpause"><img src="multi-actions/blocks/spotify-play-pause.png?raw=true" alt="Play/Pause" title="Spotify - Play/Pause" /></a>
<a href="#prevnext"><img src="multi-actions/blocks/spotify-prev-next.png?raw=true" alt="Prev/Next" title="Spotify - Prev/Next" /></a>
<a href="#repeat"><img src="multi-actions/blocks/spotify-repeat.png?raw=true" alt="Repeat" title="Spotify - Repeat" /></a>
<a href="#search"><img src="multi-actions/blocks/spotify-search.png?raw=true" alt="Search" title="Spotify - Search" /></a>
<a href="#shuffle"><img src="multi-actions/blocks/spotify-shuffle.png?raw=true" alt="Shuffle" title="Spotify - Shuffle" /></a>
<a href="#volume"><img src="multi-actions/blocks/spotify-volume.png?raw=true" alt="Volume" title="Spotify - Volume" /></a>

### Spotify - Add To Queue

<table>
  <tr>
    <td width="200"><a href="multi-actions/visuals/inputs-spotify-add-to-queue.png?raw=true"><img src="multi-actions/visuals/inputs-spotify-add-to-queue.png?raw=true" alt="" /></a></td>
    <td>Adds the first track found to the play queue.
      <br /><br /><u>Track $\textcolor{lightblue}{*}$:</u> specifies the song/music to add to the list.
      <br /><br /><img src="multi-actions/input.png?raw=true" width="12" alt="" /> This block receives the following variables:
      <ul>
        <li><u>spotify:search[0]:uri $\textit{\textcolor{lime}{(scope:\ Next,\ type:\ String)}}$:</u> add the track (returned by other $\textcolor{orange}{Spotify}$ blocks) to the queue.</li>
      </ul>
    </td>
  </tr>
</table>

### Spotify - Play/Pause

<table>
  <tr>
    <td width="200"><a href="multi-actions/visuals/inputs-spotify-play-pause.png?raw=true"><img src="multi-actions/visuals/inputs-spotify-play-pause.png?raw=true" alt="" /></a></td>
    <td>Play a title, play the current title, or pause.
      <br /><br /><u>Track $\textcolor{lightblue}{*}$:</u> specifies the song/music to play (leaving empty, just do the action below).
      <br /><u>State:</u>
      <ul>
        <li><u>Play:</u> plays, and launches the track if specified.</li>
        <li><u>Toggle:</u> if the state is $\textcolor{orange}{Play}$, it will change to $\textcolor{orange}{Pause}$, and vice versa.</li>
        <li><u>Pause:</u> pauses the current listening.</li>
      </ul>
      <br /><img src="multi-actions/input.png?raw=true" width="12" alt="" /> This block receives the following variables:
      <ul>
        <li><u>spotify:search[0]:uri $\textit{\textcolor{lime}{(scope:\ Next,\ type:\ String)}}$:</u> add the track (returned by other $\textcolor{orange}{Spotify}$ blocks) to the queue.</li>
      </ul>
    </td>
  </tr>
</table>

### Spotify - Prev/Next

<table>
  <tr>
    <td width="200"><a href="multi-actions/visuals/inputs-spotify-prev-next.png?raw=true"><img src="multi-actions/visuals/inputs-spotify-prev-next.png?raw=true" alt="" /></a></td>
    <td>Skips to the next track, or back to the previous one.
      <br /><u>State:</u>
      <ul>
        <li><u>Prev:</u> back to the previous one.</li>
        <li><u>Next:</u> skips to the next track.</li>
      </ul>
    </td>
  </tr>
</table>

### Spotify - Repeat

<table>
  <tr>
    <td width="200"><a href="multi-actions/visuals/inputs-spotify-repeat.png?raw=true"><img src="multi-actions/visuals/inputs-spotify-repeat.png?raw=true" alt="" /></a></td>
    <td>Changes the repeat mode of tracks.
      <br /><u>State:</u>
      <ul>
        <li><u>Off:</u> turn off repeat.</li>
        <li><u>Track:</u> repeats the currently playing track.</li>
        <li><u>Context:</u> repeats the playlist currently playing.</li>
      </ul>
    </td>
  </tr>
</table>

### Spotify - Search

<table>
  <tr>
    <td width="200"><a href="multi-actions/visuals/both-spotify-search.png?raw=true"><img src="multi-actions/visuals/both-spotify-search.png?raw=true" alt="" /></a></td>
    <td>Look for the tracks you are looking for.
      <br /><br /><u>Track $\textcolor{lightblue}{*}$:</u> specifies the song/music to search for.
      <br /><br /><img src="multi-actions/output.png?raw=true" width="12" alt="" /> This block returns the following variables:
      <ul>
        <li><u>spotify:search:total $\textit{\textcolor{lime}{(scope:\ Next,\ type:\ Number)}}$:</u> number of results returned by the search.</li>
        <li><u>spotify:search[ $\textcolor{cyan}{i}$ ]:name $\textit{\textcolor{lime}{(scope:\ Next,\ type:\ String)}}$:</u> track name number $\textcolor{cyan}{i}$ (starts at 0).</li>
        <li><u>spotify:search[ $\textcolor{cyan}{i}$ ]:type $\textit{\textcolor{lime}{(scope:\ Next,\ type:\ String)}}$:</u> type of the result number $\textcolor{cyan}{i}$ which is for this there `track`.</li>
        <li><u>spotify:search[ $\textcolor{cyan}{i}$ ]:uri $\textit{\textcolor{lime}{(scope:\ Next,\ type:\ String)}}$:</u> spotify-specific string (representing the result) of track number $\textcolor{cyan}{i}$.</li>
        <li><u>spotify:search[ $\textcolor{cyan}{i}$ ]:link $\textit{\textcolor{lime}{(scope:\ Next,\ type:\ String)}}$:</u> web page address of track number $\textcolor{cyan}{i}$.</li>
        <li><u>spotify:search[ $\textcolor{cyan}{i}$ ]:image $\textit{\textcolor{lime}{(scope:\ Next,\ type:\ String)}}$:</u> cover of track number $\textcolor{cyan}{i}$.</li>
        <li><u>spotify:search[ $\textcolor{cyan}{i}$ ]:duration $\textit{\textcolor{lime}{(scope:\ Next,\ type:\ Number)}}$:</u> duration in milliseconds of track number $\textcolor{cyan}{i}$.</li>
        <li><u>spotify:search[ $\textcolor{cyan}{i}$ ]:artist[ $\textcolor{cyan}{j}$ ]:name $\textit{\textcolor{lime}{(scope:\ Next,\ type:\ String)}}$:</u> name of artist number $\textcolor{cyan}{j}$ of track number $\textcolor{cyan}{i}$.</li>
        <li><u>spotify:search[ $\textcolor{cyan}{i}$ ]:artist[ $\textcolor{cyan}{j}$ ]:uri $\textit{\textcolor{lime}{(scope:\ Next,\ type:\ String)}}$:</u> spotify-specific string (representing the result) of artist number $\textcolor{cyan}{j}$ of track number $\textcolor{cyan}{i}$.</li>
        <li><u>spotify:search[ $\textcolor{cyan}{i}$ ]:artist[ $\textcolor{cyan}{j}$ ]:link $\textit{\textcolor{lime}{(scope:\ Next,\ type:\ String)}}$:</u> web page address of artist number $\textcolor{cyan}{j}$ of track number $\textcolor{cyan}{i}$.</li>
        <li><u>spotify:search[ $\textcolor{cyan}{i}$ ]:artists:name $\textit{\textcolor{lime}{(scope:\ Next,\ type:\ String)}}$:</u> name of artists (separated by a comma) of track number $\textcolor{cyan}{i}$.</li>
        <li><u>spotify:search[ $\textcolor{cyan}{i}$ ]:artists:total $\textit{\textcolor{lime}{(scope:\ Next,\ type:\ Number)}}$:</u> number of artists of track number $\textcolor{cyan}{i}$.</li>
      </ul>
    </td>
  </tr>
</table>

### Spotify - Shuffle

<table>
  <tr>
    <td width="200"><a href="multi-actions/visuals/inputs-spotify-shuffle.png?raw=true"><img src="multi-actions/visuals/inputs-spotify-shuffle.png?raw=true" alt="" /></a></td>
    <td>Enables or disables shuffle track mode.
      <br /><br /><u>State:</u>
      <ul>
        <li><u>On:</u> activate shuffle mode.</li>
        <li><u>Toggle:</u> if the state is $\textcolor{orange}{On}$, it will change to $\textcolor{orange}{Off}$, and vice versa.</li>
        <li><u>Off:</u> deactivate shuffle mode.</li>
      </ul>
    </td>
  </tr>
</table>

### Spotify - Volume

<table>
  <tr>
    <td width="200"><a href="multi-actions/visuals/inputs-spotify-volume.png?raw=true"><img src="multi-actions/visuals/inputs-spotify-volume.png?raw=true" alt="" /></a></td>
    <td>Changes the volume of the player that is currently playing.
      <br /><br /><u>Volume:</u> the volume to apply in percentage.
    </td>
  </tr>
</table>

## Twitch
<a href="#twitch---action"><img src="multi-actions/blocks/twitch-action.png?raw=true" alt="Action" title="Twitch - Action" /></a>
<a href="#twitch---announce"><img src="multi-actions/blocks/twitch-announce.png?raw=true" alt="Announce" title="Twitch - Announce" /></a>
<a href="#twitch---ban"><img src="multi-actions/blocks/twitch-ban.png?raw=true" alt="Ban" title="Twitch - Ban" /></a>
<a href="#twitch---chat-clear"><img src="multi-actions/blocks/twitch-chat-clear.png?raw=true" alt="Chat Clear" title="Twitch - Chat Clear" /></a>
<a href="#twitch---cheer"><img src="multi-actions/blocks/twitch-cheer.png?raw=true" alt="Cheer" title="Twitch - Cheer" /></a>
<a href="#twitch---command"><img src="multi-actions/blocks/twitch-command.png?raw=true" alt="Command" title="Twitch - Command" /></a>
<a href="#twitch---community-pay-forward"><img src="multi-actions/blocks/twitch-community-pay-forward.png?raw=true" alt="Community Pay Forward" title="Twitch - Community Pay Forward" /></a>
<a href="#twitch---community-sub"><img src="multi-actions/blocks/twitch-community-sub.png?raw=true" alt="Community Sub" title="Twitch - Community Sub" /></a>
<a href="#twitch---delete-message"><img src="multi-actions/blocks/twitch-delete-message.png?raw=true" alt="Delete Message" title="Twitch - Delete Message" /></a>
<a href="#twitch---emote-only"><img src="multi-actions/blocks/twitch-emote-only.png?raw=true" alt="Emote Only" title="Twitch - Emote Only" /></a>
<a href="#twitch---first-message"><img src="multi-actions/blocks/twitch-first-message.png?raw=true" alt="First Message" title="Twitch - First Message" /></a>
<a href="#twitch---followers-only"><img src="multi-actions/blocks/twitch-followers-only.png?raw=true" alt="Followers Only" title="Twitch - Followers Only" /></a>
<a href="#twitch---game"><img src="multi-actions/blocks/twitch-game.png?raw=true" alt="Game" title="Twitch - Game" /></a>
<a href="#twitch---gift-paid-upgrade"><img src="multi-actions/blocks/twitch-gift-paid-upgrade.png?raw=true" alt="Gift Paid Upgrade" title="Twitch - Gift Paid Upgrade" /></a>
<a href="#twitch---host"><img src="multi-actions/blocks/twitch-host.png?raw=true" alt="Host" title="Twitch - Host" /></a>
<a href="#twitch---hosted"><img src="multi-actions/blocks/twitch-hosted.png?raw=true" alt="Hosted" title="Twitch - Hosted" /></a>
<a href="#twitch---info"><img src="multi-actions/blocks/twitch-info.png?raw=true" alt="Info" title="Twitch - Info" /></a>
<a href="#twitch---message"><img src="multi-actions/blocks/twitch-message.png?raw=true" alt="Message" title="Twitch - Message" /></a>
<a href="#twitch---message-delay"><img src="multi-actions/blocks/twitch-message-delay.png?raw=true" alt="Message Delay" title="Twitch - Message Delay" /></a>
<a href="#twitch---message-remove"><img src="multi-actions/blocks/twitch-message-remove.png?raw=true" alt="Message Remove" title="Twitch - Message Remove" /></a>
<a href="#twitch---prime-community-gift"><img src="multi-actions/blocks/twitch-prime-community-gift.png?raw=true" alt="Prime Community Gift" title="Twitch - Prime Community Gift" /></a>
<a href="#twitch---prime-paid-upgrade"><img src="multi-actions/blocks/twitch-prime-paid-upgrade.png?raw=true" alt="Prime Paid Upgrade" title="Twitch - Prime Paid Upgrade" /></a>
<a href="#twitch---raid"><img src="multi-actions/blocks/twitch-raid.png?raw=true" alt="Raid" title="Twitch - Raid" /></a>
<a href="#twitch---raid-cancel"><img src="multi-actions/blocks/twitch-raid-cancel.png?raw=true" alt="Raid Cancel" title="Twitch - Raid Cancel" /></a>
<a href="#twitch---redemption"><img src="multi-actions/blocks/twitch-redemption.png?raw=true" alt="Redemption" title="Twitch - Redemption" /></a>
<a href="#twitch---reward-gift"><img src="multi-actions/blocks/twitch-reward-gift.png?raw=true" alt="Reward Gift" title="Twitch - Reward Gift" /></a>
<a href="#twitch---ritual"><img src="multi-actions/blocks/twitch-ritual.png?raw=true" alt="Ritual" title="Twitch - Ritual" /></a>
<a href="#twitch---slow-mode"><img src="multi-actions/blocks/twitch-slow.png?raw=true" alt="Slow Mode" title="Twitch - Slow Mode" /></a>
<a href="#twitch---standard-pay-forward"><img src="multi-actions/blocks/twitch-standard-pay-forward.png?raw=true" alt="Standard Pay Forward" title="Twitch - Standard Pay Forward" /></a>
<a href="#twitch---sub"><img src="multi-actions/blocks/twitch-sub.png?raw=true" alt="Subscribe" title="Twitch - Subscribe" /></a>
<a href="#twitch---resub"><img src="multi-actions/blocks/twitch-resub.png?raw=true" alt="Subscribe Again" title="Twitch - Subscribe Again" /></a>
<a href="#twitch---sub-extend"><img src="multi-actions/blocks/twitch-sub-extend.png?raw=true" alt="Subscribe Extend" title="Twitch - Subscribe Extend" /></a>
<a href="#twitch---sub-gift"><img src="multi-actions/blocks/twitch-sub-gift.png?raw=true" alt="Subscribe Gift" title="Twitch - Subscribe Gift" /></a>
<a href="#twitch---subs-only"><img src="multi-actions/blocks/twitch-subs-only.png?raw=true" alt="Subscribers Only" title="Twitch - Subscribers Only" /></a>
<a href="#twitch---timeout"><img src="multi-actions/blocks/twitch-timeout.png?raw=true" alt="Timeout" title="Twitch - Timeout" /></a>
<a href="#twitch---unhost"><img src="multi-actions/blocks/twitch-unhost.png?raw=true" alt="Unhost" title="Twitch - Unhost" /></a>
<a href="#twitch---unique-message"><img src="multi-actions/blocks/twitch-unique-message.png?raw=true" alt="Unique Message" title="Twitch - Unique Message" /></a>
<a href="#twitch---whisper"><img src="multi-actions/blocks/twitch-whisper.png?raw=true" alt="Whisper" title="Twitch - Whisper" /></a>

### Twitch - Action

<table>
  <tr>
    <td width="200">
      <a href="multi-actions/visuals/inputs-twitch-action.png?raw=true"><img src="multi-actions/visuals/inputs-twitch-action.png?raw=true" alt="" /></a>
      <br /><a href="multi-actions/visuals/outputs-twitch-action.png?raw=true"><img src="multi-actions/visuals/outputs-twitch-action.png?raw=true" alt="" /></a>
    </td>
    <td>Corresponds to the /me command sent in the chat.
      <br /><br /><u>Message $\textcolor{lightblue}{*}$:</u> message sent for orange block, or message received from a user for green block (if left blank, reacts to all messages).
      <br /><u>Case sensitive:</u> must have the same upper and lower case if the box is checked, otherwise <code>GooD</code> and <code>good</code> are considered identical.
      <br /><u>Contains sentence:</u> the word can be anywhere in the message if the box is checked, otherwise the message must be exactly as entered.
      <br /><u>Type of viewer:</u> check the boxes corresponding to the types of viewers who can operate the block.
      <br /><br /><img src="multi-actions/output.png?raw=true" width="12" alt="" /> This block returns the following variables:
      <ul>
        <li><u>twitch:message $\textit{\textcolor{lime}{(scope:\ Next,\ type:\ String)}}$:</u> message sent by the user on the chat.</li>
        <li><u>twitch:message:id $\textit{\textcolor{lime}{(scope:\ Next,\ type:\ String)}}$:</u> identifier of the received message.</li>
        <li><u>twitch:message:date and twitch:message:time:</u> date of receipt of the action (refer to date and time variables which are presented in the same way).</li>
        <li><u>twitch:message:type $\textit{\textcolor{lime}{(scope:\ Next,\ type:\ String)}}$:</u> returns `Action` in this case.</li>
        <li><u>twitch:user:id $\textit{\textcolor{lime}{(scope:\ Next,\ type:\ String)}}$:</u> unique user identifier.</li>
        <li><u>twitch:user:type $\textit{\textcolor{lime}{(scope:\ Next,\ type:\ String)}}$:</u> the type of the user (possible values are undefined, 'mod', 'global_mod', 'admin' and 'staff').</li>
        <li><u>twitch:user:name $\textit{\textcolor{lime}{(scope:\ Next,\ type:\ String)}}$:</u> lowercase username.</li>
        <li><u>twitch:user:display $\textit{\textcolor{lime}{(scope:\ Next,\ type:\ String)}}$:</u> user name including the capitals chosen by the user.</li>
        <li><u>twitch:user:color $\textit{\textcolor{lime}{(scope:\ Next,\ type:\ String)}}$:</u> username color displayed in chat.</li>
        <li><u>twitch:flags:broadcaster $\textit{\textcolor{lime}{(scope:\ Next,\ type:\ Boolean)}}$:</u> if the message comes from the streamer (the one who owns the chain, so you).</li>
        <li><u>twitch:flags:founder $\textit{\textcolor{lime}{(scope:\ Next,\ type:\ Boolean)}}$:</u> the first participants in the chain once the affiliation is activated.</li>
        <li><u>twitch:flags:moderator $\textit{\textcolor{lime}{(scope:\ Next,\ type:\ Boolean)}}$:</u> if the message comes from a channel moderator.</li>
        <li><u>twitch:flags:subscriber $\textit{\textcolor{lime}{(scope:\ Next,\ type:\ Boolean)}}$:</u> if the user is currently subscribed to the channel.</li>
        <li><u>twitch:flags:vip $\textit{\textcolor{lime}{(scope:\ Next,\ type:\ Boolean)}}$:</u> if you have given the role of VIP to this user.</li>
        <li><u>twitch:flags:follower $\textit{\textcolor{lime}{(scope:\ Next,\ type:\ Boolean)}}$:</u> lets you know if the user is following the channel.</li>
      </ul>
    </td>
  </tr>
</table>

### Twitch - Announce

<table>
  <tr>
    <td width="200">
      <a href="multi-actions/visuals/inputs-twitch-announce.png?raw=true"><img src="multi-actions/visuals/inputs-twitch-announce.png?raw=true" alt="" /></a>
      <br /><a href="multi-actions/visuals/outputs-twitch-announce.png?raw=true"><img src="multi-actions/visuals/outputs-twitch-announce.png?raw=true" alt="" /></a>
    </td>
    <td>Highlighted announcements in chat.
      <br /><br /><u>Message $\textcolor{lightblue}{*}$:</u> message sent for orange block, or message received from a user for green block (if left blank, reacts to all messages).
      <br /><u>Case sensitive:</u> must have the same upper and lower case if the box is checked, otherwise <code>GooD</code> and <code>good</code> are considered identical.
      <br /><u>Contains sentence:</u> the word can be anywhere in the message if the box is checked, otherwise the message must be exactly as entered.
      <br /><u>Type of viewer:</u> check the boxes corresponding to the types of viewers who can operate the block.
      <br /><br /><img src="multi-actions/output.png?raw=true" width="12" alt="" /> This block returns the following variables:
      <ul>
        <li><u>twitch:message $\textit{\textcolor{lime}{(scope:\ Next,\ type:\ String)}}$:</u> message sent by the user on the chat.</li>
        <li><u>twitch:message:id $\textit{\textcolor{lime}{(scope:\ Next,\ type:\ String)}}$:</u> identifier of the received message.</li>
        <li><u>twitch:message:date and twitch:message:time:</u> date of receipt of the announcement (refer to date and time variables which are presented in the same way).</li>
        <li><u>twitch:message:type $\textit{\textcolor{lime}{(scope:\ Next,\ type:\ String)}}$:</u> returns `Announce` in this case.</li>
        <li><u>twitch:user:id $\textit{\textcolor{lime}{(scope:\ Next,\ type:\ String)}}$:</u> unique user identifier.</li>
        <li><u>twitch:user:type $\textit{\textcolor{lime}{(scope:\ Next,\ type:\ String)}}$:</u> the type of the user (possible values are undefined, 'mod', 'global_mod', 'admin' and 'staff').</li>
        <li><u>twitch:user:name $\textit{\textcolor{lime}{(scope:\ Next,\ type:\ String)}}$:</u> lowercase username.</li>
        <li><u>twitch:user:display $\textit{\textcolor{lime}{(scope:\ Next,\ type:\ String)}}$:</u> user name including the capitals chosen by the user.</li>
        <li><u>twitch:user:color $\textit{\textcolor{lime}{(scope:\ Next,\ type:\ String)}}$:</u> username color displayed in chat.</li>
        <li><u>twitch:flags:broadcaster $\textit{\textcolor{lime}{(scope:\ Next,\ type:\ Boolean)}}$:</u> if the message comes from the streamer (the one who owns the chain, so you).</li>
        <li><u>twitch:flags:founder $\textit{\textcolor{lime}{(scope:\ Next,\ type:\ Boolean)}}$:</u> the first participants in the chain once the affiliation is activated.</li>
        <li><u>twitch:flags:moderator $\textit{\textcolor{lime}{(scope:\ Next,\ type:\ Boolean)}}$:</u> if the message comes from a channel moderator.</li>
        <li><u>twitch:flags:subscriber $\textit{\textcolor{lime}{(scope:\ Next,\ type:\ Boolean)}}$:</u> if the user is currently subscribed to the channel.</li>
        <li><u>twitch:flags:vip $\textit{\textcolor{lime}{(scope:\ Next,\ type:\ Boolean)}}$:</u> if you have given the role of VIP to this user.</li>
        <li><u>twitch:flags:follower $\textit{\textcolor{lime}{(scope:\ Next,\ type:\ Boolean)}}$:</u> lets you know if the user is following the channel.</li>
      </ul>
    </td>
  </tr>
</table>

### Twitch - Ban

<table>
  <tr>
    <td width="200">
      <a href="multi-actions/visuals/inputs-twitch-ban.png?raw=true"><img src="multi-actions/visuals/inputs-twitch-ban.png?raw=true" alt="" /></a>
      <br /><a href="multi-actions/visuals/outputs-twitch-ban.png?raw=true"><img src="multi-actions/visuals/outputs-twitch-ban.png?raw=true" alt="" /></a>
    </td>
    <td>Reacts to ban a user or to ban one.
      <br /><br /><u>User $\textcolor{lightblue}{*}$:</u> targeted user.
      <br /><u>Reason $\textcolor{lightblue}{*}$:</u> the reason why the ban took place.
      <br /><br /><img src="multi-actions/output.png?raw=true" width="12" alt="" /> This block returns the following variables:
      <ul>
        <li><u>twitch:ban:user:id $\textit{\textcolor{lime}{(scope:\ Next,\ type:\ String)}}$:</u> number representing the Twitch user (does not change on name change).</li>
        <li><u>twitch:ban:user:name $\textit{\textcolor{lime}{(scope:\ Next,\ type:\ String)}}$:</u> username (like the one shown but all lowercase).</li>
        <li><u>twitch:ban:user:display $\textit{\textcolor{lime}{(scope:\ Next,\ type:\ String)}}$:</u> username as displayed in chat.</li>
        <li><u>twitch:ban:reason $\textit{\textcolor{lime}{(scope:\ Next,\ type:\ String)}}$:</u> the reason why the ban took place.</li>
        <li><u>twitch:ban:start:date and twitch:ban:start:time:</u> start date of the ban (refer to date and time variables which are presented in the same way).</li>
      </ul>
    </td>
  </tr>
</table>

### Twitch - Chat Clear

<table>
  <tr>
    <td width="200">
      <a href="multi-actions/visuals/inputs-twitch-chat-clear.png?raw=true"><img src="multi-actions/visuals/inputs-twitch-chat-clear.png?raw=true" alt="" /></a>
      <br /><a href="multi-actions/visuals/outputs-twitch-chat-clear.png?raw=true"><img src="multi-actions/visuals/outputs-twitch-chat-clear.png?raw=true" alt="" /></a>
    </td>
    <td>Clear all chat messages or clear chat.</td>
  </tr>
</table>

### Twitch - Cheer

<table>
  <tr>
    <td width="200"><a href="multi-actions/visuals/outputs-twitch-cheer.png?raw=true"><img src="multi-actions/visuals/outputs-twitch-cheer.png?raw=true" alt="" /></a></td>
    <td>When bits are sent by a viewer.</td>
    <br /><br /><img src="multi-actions/output.png?raw=true" width="12" alt="" /> This block returns the following variables:
    <ul>
      <li><u>twitch:cheer:bits $\textit{\textcolor{lime}{(scope:\ Next,\ type:\ Number)}}$:</u> number of bits received.</li>
      <li><u>twitch:cheer:message $\textit{\textcolor{lime}{(scope:\ Next,\ type:\ String)}}$:</u> message including bit emotes.</li>
      <li><u>twitch:cheer:anonymous $\textit{\textcolor{lime}{(scope:\ Next,\ type:\ Boolean)}}$:</u> whether the sending of bits is done anonymously.</li>
    </ul>
  </tr>
</table>

### Twitch - Command

<table>
  <tr>
    <td width="200"><a href="multi-actions/visuals/outputs-twitch-command.png?raw=true"><img src="multi-actions/visuals/outputs-twitch-command.png?raw=true" alt="" /></a></td>
    <td>When a command is written in the chat (a command is a keyword preceded by an exclamation mark).
      <br /><br /><u>Command:</u> name of the command to capture, do not put the exclamation mark before (if left blank, reacts to all messages).
      <br /><u>Type of viewer:</u> check the boxes corresponding to the types of viewers who can operate the block.
      <br /><br /><img src="multi-actions/output.png?raw=true" width="12" alt="" /> This block returns the following variables:
      <ul>
        <li><u>twitch:command $\textit{\textcolor{lime}{(scope:\ Next,\ type:\ String)}}$:</u> command used (without the exclamation point).</li>
        <li><u>twitch:command:arguments $\textit{\textcolor{lime}{(scope:\ Next,\ type:\ String)}}$:</u> the following words the name of the command.</li>
        <li><u>twitch:command:argument[ $\textcolor{cyan}{i}$ ] $\textit{\textcolor{lime}{(scope:\ Next,\ type:\ String)}}$:</u> each word following the command name separately (replace the $\textcolor{cyan}{i}$ with a number starting with zero).</li>
        <li><u>twitch:message:id $\textit{\textcolor{lime}{(scope:\ Next,\ type:\ String)}}$:</u> identifier of the received message.</li>
        <li><u>twitch:message:date and twitch:message:time:</u> date command received (refer to date and time variables which are presented in the same way).</li>
        <li><u>twitch:message:type $\textit{\textcolor{lime}{(scope:\ Next,\ type:\ String)}}$:</u> returns `Command` in this case.</li>
        <li><u>twitch:user:id $\textit{\textcolor{lime}{(scope:\ Next,\ type:\ String)}}$:</u> unique user identifier.</li>
        <li><u>twitch:user:type $\textit{\textcolor{lime}{(scope:\ Next,\ type:\ String)}}$:</u> the type of the user (possible values are undefined, 'mod', 'global_mod', 'admin' and 'staff').</li>
        <li><u>twitch:user:name $\textit{\textcolor{lime}{(scope:\ Next,\ type:\ String)}}$:</u> lowercase username.</li>
        <li><u>twitch:user:display $\textit{\textcolor{lime}{(scope:\ Next,\ type:\ String)}}$:</u> user name including the capitals chosen by the user.</li>
        <li><u>twitch:user:color $\textit{\textcolor{lime}{(scope:\ Next,\ type:\ String)}}$:</u> username color displayed in chat.</li>
        <li><u>twitch:flags:broadcaster $\textit{\textcolor{lime}{(scope:\ Next,\ type:\ Boolean)}}$:</u> if the message comes from the streamer (the one who owns the chain, so you).</li>
        <li><u>twitch:flags:founder $\textit{\textcolor{lime}{(scope:\ Next,\ type:\ Boolean)}}$:</u> the first participants in the chain once the affiliation is activated.</li>
        <li><u>twitch:flags:moderator $\textit{\textcolor{lime}{(scope:\ Next,\ type:\ Boolean)}}$:</u> if the message comes from a channel moderator.</li>
        <li><u>twitch:flags:subscriber $\textit{\textcolor{lime}{(scope:\ Next,\ type:\ Boolean)}}$:</u> if the user is currently subscribed to the channel.</li>
        <li><u>twitch:flags:vip $\textit{\textcolor{lime}{(scope:\ Next,\ type:\ Boolean)}}$:</u> if you have given the role of VIP to this user.</li>
        <li><u>twitch:flags:follower $\textit{\textcolor{lime}{(scope:\ Next,\ type:\ Boolean)}}$:</u> lets you know if the user is following the channel.</li>
      </ul>
    </td>
  </tr>
</table>

### Twitch - Community Pay Forward

<table>
  <tr>
    <td width="200"><a href="multi-actions/visuals/outputs-twitch-community-pay-forward.png?raw=true"><img src="multi-actions/visuals/outputs-twitch-community-pay-forward.png?raw=true" alt="" /></a></td>
    <td>Fires when a user pays forward a subscription that was gifted to them to the community.
      <br /><br /><img src="multi-actions/output.png?raw=true" width="12" alt="" /> This block returns the following variables:
      <ul>
        <li><u>twitch:all:user:id and twitch:community-pay-forward:user:id $\textit{\textcolor{lime}{(scope:\ Next,\ type:\ String)}}$:</u> number representing the Twitch user (does not change on name change).</li>
        <li><u>twitch:user:type $\textit{\textcolor{lime}{(scope:\ Next,\ type:\ String)}}$:</u> the type of the user (possible values are undefined, 'mod', 'global_mod', 'admin' and 'staff').</li>
        <li><u>twitch:all:user:name and twitch:community-pay-forward:user:name $\textit{\textcolor{lime}{(scope:\ Next,\ type:\ String)}}$:</u> username (like the one shown but all lowercase).</li>
        <li><u>twitch:all:user:display and twitch:community-pay-forward:user:display $\textit{\textcolor{lime}{(scope:\ Next,\ type:\ String)}}$:</u> username as displayed in chat.</li>
        <li><u>twitch:user:color $\textit{\textcolor{lime}{(scope:\ Next,\ type:\ String)}}$:</u> username color displayed in chat.</li>
        <li><u>twitch:flags:broadcaster $\textit{\textcolor{lime}{(scope:\ Next,\ type:\ Boolean)}}$:</u> if the message comes from the streamer (the one who owns the chain, so you).</li>
        <li><u>twitch:flags:founder $\textit{\textcolor{lime}{(scope:\ Next,\ type:\ Boolean)}}$:</u> the first participants in the chain once the affiliation is activated.</li>
        <li><u>twitch:flags:moderator $\textit{\textcolor{lime}{(scope:\ Next,\ type:\ Boolean)}}$:</u> if the message comes from a channel moderator.</li>
        <li><u>twitch:flags:subscriber $\textit{\textcolor{lime}{(scope:\ Next,\ type:\ Boolean)}}$:</u> if the user is currently subscribed to the channel.</li>
        <li><u>twitch:flags:vip $\textit{\textcolor{lime}{(scope:\ Next,\ type:\ Boolean)}}$:</u> if you have given the role of VIP to this user.</li>
        <li><u>twitch:flags:follower $\textit{\textcolor{lime}{(scope:\ Next,\ type:\ Boolean)}}$:</u> lets you know if the user is following the channel.</li>
        <li><u>twitch:community-pay-forward:original:id $\textit{\textcolor{lime}{(scope:\ Next,\ type:\ String)}}$:</u> the user ID of the original gifter.</li>
        <li><u>twitch:community-pay-forward:original:name $\textit{\textcolor{lime}{(scope:\ Next,\ type:\ String)}}$:</u> the name of the original gifter.</li>
        <li><u>twitch:community-pay-forward:original:display $\textit{\textcolor{lime}{(scope:\ Next,\ type:\ String)}}$:</u> the display name of the original gifter.</li>
      </ul>
    </td>
  </tr>
</table>

### Twitch - Community Sub

<table>
  <tr>
    <td width="200"><a href="multi-actions/visuals/outputs-twitch-community-sub.png?raw=true"><img src="multi-actions/visuals/outputs-twitch-community-sub.png?raw=true" alt="" /></a></td>
    <td>Fires when a user gifts random subscriptions to the community of a channel.
      <br /><br /><img src="multi-actions/output.png?raw=true" width="12" alt="" /> This block returns the following variables:
      <ul>
        <li><u>twitch:all:user:id and twitch:community-sub:user:id $\textit{\textcolor{lime}{(scope:\ Next,\ type:\ String)}}$:</u> number representing the Twitch user (does not change on name change).</li>
        <li><u>twitch:user:type $\textit{\textcolor{lime}{(scope:\ Next,\ type:\ String)}}$:</u> the type of the user (possible values are undefined, 'mod', 'global_mod', 'admin' and 'staff').</li>
        <li><u>twitch:all:user:name and twitch:community-sub:user:name $\textit{\textcolor{lime}{(scope:\ Next,\ type:\ String)}}$:</u> username (like the one shown but all lowercase).</li>
        <li><u>twitch:all:user:display and twitch:community-sub:user:display $\textit{\textcolor{lime}{(scope:\ Next,\ type:\ String)}}$:</u> username as displayed in chat.</li>
        <li><u>twitch:user:color $\textit{\textcolor{lime}{(scope:\ Next,\ type:\ String)}}$:</u> username color displayed in chat.</li>
        <li><u>twitch:flags:broadcaster $\textit{\textcolor{lime}{(scope:\ Next,\ type:\ Boolean)}}$:</u> if the message comes from the streamer (the one who owns the chain, so you).</li>
        <li><u>twitch:flags:founder $\textit{\textcolor{lime}{(scope:\ Next,\ type:\ Boolean)}}$:</u> the first participants in the chain once the affiliation is activated.</li>
        <li><u>twitch:flags:moderator $\textit{\textcolor{lime}{(scope:\ Next,\ type:\ Boolean)}}$:</u> if the message comes from a channel moderator.</li>
        <li><u>twitch:flags:subscriber $\textit{\textcolor{lime}{(scope:\ Next,\ type:\ Boolean)}}$:</u> if the user is currently subscribed to the channel.</li>
        <li><u>twitch:flags:vip $\textit{\textcolor{lime}{(scope:\ Next,\ type:\ Boolean)}}$:</u> if you have given the role of VIP to this user.</li>
        <li><u>twitch:flags:follower $\textit{\textcolor{lime}{(scope:\ Next,\ type:\ Boolean)}}$:</u> lets you know if the user is following the channel.</li>
        <li><u>twitch:community-sub:original:id $\textit{\textcolor{lime}{(scope:\ Next,\ type:\ String)}}$:</u> the user ID of the user that gifted the subscription(s).</li>
        <li><u>twitch:community-sub:original:name $\textit{\textcolor{lime}{(scope:\ Next,\ type:\ String)}}$:</u> the name of the user that gifted the subscription(s).</li>
        <li><u>twitch:community-sub:original:display $\textit{\textcolor{lime}{(scope:\ Next,\ type:\ String)}}$:</u> the display name of the user that gifted the subscription(s).</li>
        <li><u>twitch:community-sub:count $\textit{\textcolor{lime}{(scope:\ Next,\ type:\ Number)}}$:</u> the user ID of the user that gifted the subscription(s).</li>
        <li><u>twitch:community-sub:plan:id $\textit{\textcolor{lime}{(scope:\ Next,\ type:\ String)}}$:</u> the plan ID of the subscription(s).</li>
      </ul>
    </td>
  </tr>
</table>

### Twitch - Delete Message

<table>
  <tr>
    <td width="200"><a href="multi-actions/visuals/inputs-twitch-delete-message.png?raw=true"><img src="multi-actions/visuals/inputs-twitch-delete-message.png?raw=true" alt="" /></a></td>
    <td>Allows you to delete a chat message.
      <br /><br /><u>Type:</u>
      <ul>
        <li><u>All:</u> delete all chat messages.</li>
        <li><u>By variable:</u> Will delete the message received by another $\textcolor{orange}{Twitch}$ block.</li>
      </ul>
      <br /><img src="multi-actions/input.png?raw=true" width="12" alt="" /> This block receives the following variables:
      <ul>
        <li><u>twitch:message-id $\textit{\textcolor{lime}{(scope:\ Next,\ type:\ String)}}$:</u> delete the message with its id (returned by other $\textcolor{orange}{Twitch}$ blocks).</li>
      </ul>
    </td>
  </tr>
</table>

### Twitch - Emote Only

<table>
  <tr>
    <td width="200">
      <a href="multi-actions/visuals/inputs-twitch-emote-only.png?raw=true"><img src="multi-actions/visuals/inputs-twitch-emote-only.png?raw=true" alt="" /></a>
      <br /><a href="multi-actions/visuals/outputs-twitch-emote-only.png?raw=true"><img src="multi-actions/visuals/outputs-twitch-emote-only.png?raw=true" alt="" /></a>
    </td>
    <td>Make chat not accept anything other than emotes, or react when changing this option.
      <br /><br /><u>State:</u>
      <ul>
        <li><u>On:</u> activate emote only mode.</li>
        <li><u>Both:</u> reacts as much to activation as to deactivation.</li>
        <li><u>Off:</u> deactivate emote only mode.</li>
      </ul>
      <br /><img src="multi-actions/output.png?raw=true" width="12" alt="" /> This block returns the following variables:
      <ul>
        <li><u>twitch:emote-only:enabled $\textit{\textcolor{lime}{(scope:\ Next,\ type:\ Boolean)}}$:</u> whether the option is enabled or not.</li>
      </ul>
    </td>
  </tr>
</table>

### Twitch - First Message

<table>
  <tr>
    <td width="200"><a href="multi-actions/visuals/outputs-twitch-first-message.png?raw=true"><img src="multi-actions/visuals/outputs-twitch-first-message.png?raw=true" alt="" /></a></td>
    <td>Know when the first message occurs after the launch of the live, or at the first message of each user.
      <br /><br /><u>Type:</u>
      <ul>
        <li><u>Command:</u> name of the command to capture, do not put the exclamation mark before (if left blank, reacts to all messages).</li>
        <li><u>Message:</u> message sent for orange block, or message received from a user for green block (if left blank, reacts to all messages).</li>
      </ul>
      <u>Case sensitive <em>(in message type)</em>:</u> must have the same upper and lower case if the box is checked, otherwise <code>GooD</code> and <code>good</code> are considered identical.
      <br /><u>Contains sentence <em>(in message type)</em>:</u> the word can be anywhere in the message if the box is checked, otherwise the message must be exactly as entered.
      <br /><u>Type of viewer:</u> check the boxes corresponding to the types of viewers who can operate the block.
      <br /><br /><img src="multi-actions/input.png?raw=true" width="12" alt="" /> This block receives and returns the following variables:
      <ul>
        <li><u>twitch:users $\textit{\textcolor{lime}{(scope:\ Global,\ type:\ Array)}}$:</u> checks for users who have already spoken (reset by setting the variable to <code>false</code> with the $\textcolor{orange}{Variable Setter}$ block).</li>
        <li><u>twitch:message $\textit{\textcolor{lime}{(scope:\ Next,\ type:\ String)}}$:</u> message sent by the user on the chat.</li>
        <li><u>twitch:message:id $\textit{\textcolor{lime}{(scope:\ Next,\ type:\ String)}}$:</u> identifier of the received message.</li>
        <li><u>twitch:message:date and twitch:message:time:</u> date message received (refer to date and time variables which are presented in the same way).</li>
        <li><u>twitch:message:type $\textit{\textcolor{lime}{(scope:\ Next,\ type:\ String)}}$:</u> returns `Message` in this case.</li>
        <li><u>twitch:user:id $\textit{\textcolor{lime}{(scope:\ Next,\ type:\ String)}}$:</u> unique user identifier.</li>
        <li><u>twitch:user:type $\textit{\textcolor{lime}{(scope:\ Next,\ type:\ String)}}$:</u> the type of the user (possible values are undefined, 'mod', 'global_mod', 'admin' and 'staff').</li>
        <li><u>twitch:user:name $\textit{\textcolor{lime}{(scope:\ Next,\ type:\ String)}}$:</u> lowercase username.</li>
        <li><u>twitch:user:display $\textit{\textcolor{lime}{(scope:\ Next,\ type:\ String)}}$:</u> user name including the capitals chosen by the user.</li>
        <li><u>twitch:user:color $\textit{\textcolor{lime}{(scope:\ Next,\ type:\ String)}}$:</u> username color displayed in chat.</li>
        <li><u>twitch:flags:broadcaster $\textit{\textcolor{lime}{(scope:\ Next,\ type:\ Boolean)}}$:</u> if the message comes from the streamer (the one who owns the chain, so you).</li>
        <li><u>twitch:flags:founder $\textit{\textcolor{lime}{(scope:\ Next,\ type:\ Boolean)}}$:</u> the first participants in the chain once the affiliation is activated.</li>
        <li><u>twitch:flags:moderator $\textit{\textcolor{lime}{(scope:\ Next,\ type:\ Boolean)}}$:</u> if the message comes from a channel moderator.</li>
        <li><u>twitch:flags:subscriber $\textit{\textcolor{lime}{(scope:\ Next,\ type:\ Boolean)}}$:</u> if the user is currently subscribed to the channel.</li>
        <li><u>twitch:flags:vip $\textit{\textcolor{lime}{(scope:\ Next,\ type:\ Boolean)}}$:</u> if you have given the role of VIP to this user.</li>
        <li><u>twitch:flags:follower $\textit{\textcolor{lime}{(scope:\ Next,\ type:\ Boolean)}}$:</u> lets you know if the user is following the channel.</li>
      </ul>
      <br /><img src="multi-actions/output.png?raw=true" width="12" alt="" /> This block returns the following variables:
      <ul>
        <li><u>twitch:users $\textit{\textcolor{lime}{(scope:\ Global,\ type:\ Array)}}$:</u> list of all users who spoke.</li>
      </ul>
    </td>
  </tr>
</table>

### Twitch - Follow

<table>
  <tr>
    <td width="200"><a href="multi-actions/visuals/outputs-twitch-follow.png?raw=true"><img src="multi-actions/visuals/outputs-twitch-follow.png?raw=true" alt="" /></a></td>
    <td>Know when the first message occurs after the launch of the live, or at the first message of each user.
      <br /><br /><img src="multi-actions/output.png?raw=true" width="12" alt="" /> This block returns the following variables:
      <ul>
        <li><u>twitch:all:user:id and twitch:follow:user:id $\textit{\textcolor{lime}{(scope:\ Next,\ type:\ String)}}$:</u> number representing the Twitch user (does not change on name change).</li>
        <li><u>twitch:user:type $\textit{\textcolor{lime}{(scope:\ Next,\ type:\ String)}}$:</u> the type of the user (possible values are undefined, 'mod', 'global_mod', 'admin' and 'staff').</li>
        <li><u>twitch:all:user:name and twitch:follow:user:name $\textit{\textcolor{lime}{(scope:\ Next,\ type:\ String)}}$:</u> username (like the one shown but all lowercase).</li>
        <li><u>twitch:all:user:display and twitch:follow:user:display $\textit{\textcolor{lime}{(scope:\ Next,\ type:\ String)}}$:</u> username as displayed in chat.</li>
        <li><u>twitch:user:color $\textit{\textcolor{lime}{(scope:\ Next,\ type:\ String)}}$:</u> username color displayed in chat.</li>
        <li><u>twitch:flags:broadcaster $\textit{\textcolor{lime}{(scope:\ Next,\ type:\ Boolean)}}$:</u> if the message comes from the streamer (the one who owns the chain, so you).</li>
        <li><u>twitch:flags:founder $\textit{\textcolor{lime}{(scope:\ Next,\ type:\ Boolean)}}$:</u> the first participants in the chain once the affiliation is activated.</li>
        <li><u>twitch:flags:moderator $\textit{\textcolor{lime}{(scope:\ Next,\ type:\ Boolean)}}$:</u> if the message comes from a channel moderator.</li>
        <li><u>twitch:flags:subscriber $\textit{\textcolor{lime}{(scope:\ Next,\ type:\ Boolean)}}$:</u> if the user is currently subscribed to the channel.</li>
        <li><u>twitch:flags:vip $\textit{\textcolor{lime}{(scope:\ Next,\ type:\ Boolean)}}$:</u> if you have given the role of VIP to this user.</li>
        <li><u>twitch:flags:follower $\textit{\textcolor{lime}{(scope:\ Next,\ type:\ Boolean)}}$:</u> lets you know if the user is following the channel.</li>
      </ul>
    </td>
  </tr>
</table>

### Twitch - Followers Only

<table>
  <tr>
    <td width="200">
      <a href="multi-actions/visuals/inputs-twitch-followers-only.png?raw=true"><img src="multi-actions/visuals/inputs-twitch-followers-only.png?raw=true" alt="" /></a>
      <br /><a href="multi-actions/visuals/outputs-twitch-followers-only.png?raw=true"><img src="multi-actions/visuals/outputs-twitch-followers-only.png?raw=true" alt="" /></a>
    </td>
    <td>Make sure that only people who follow the channel can talk in the chat, or react when changing this option.
      <br /><br /><u>State:</u>
      <ul>
        <li><u>On:</u> activate followers only mode.</li>
        <li><u>Both:</u> reacts as much to activation as to deactivation.</li>
        <li><u>Off:</u> deactivate followers only mode.</li>
      </ul>
      <br /><img src="multi-actions/output.png?raw=true" width="12" alt="" /> This block returns the following variables:
      <ul>
        <li><u>twitch:follower-only:enabled $\textit{\textcolor{lime}{(scope:\ Next,\ type:\ Boolean)}}$:</u> whether the option is enabled or not.</li>
      </ul>
    </td>
  </tr>
</table>

### Twitch - Game

<table>
  <tr>
    <td width="200"><a href="multi-actions/visuals/both-twitch-game.png?raw=true"><img src="multi-actions/visuals/both-twitch-game.png?raw=true" alt="" /></a></td>
    <td>Searches for information about the game or category.
      <br /><br /><u>Game:</u> game or category for which information will be retrieved.
      <br /><img src="multi-actions/output.png?raw=true" width="12" alt="" /> This block returns the following variables:
      <ul>
        <li><u>twitch:game:id $\textit{\textcolor{lime}{(scope:\ Next,\ type:\ String)}}$:</u> unique number representing the game or category.</li>
        <li><u>twitch:game:name $\textit{\textcolor{lime}{(scope:\ Next,\ type:\ String)}}$:</u> name written as featured by $\textcolor{orange}{Twitch}$.</li>
        <li><u>twitch:game:image $\textit{\textcolor{lime}{(scope:\ Next,\ type:\ String)}}$:</u> game or category image (includes two values to replace <code>{width}</code> and <code>{height}</code>).</li>
      </ul>
    </td>
  </tr>
</table>

### Twitch - Gift Paid Upgrade

<table>
  <tr>
    <td width="200"><a href="multi-actions/visuals/outputs-twitch-gift-paid-upgrade.png?raw=true"><img src="multi-actions/visuals/outputs-twitch-gift-paid-upgrade.png?raw=true" alt="" /></a></td>
    <td>Fires when a user upgrades their gift subscription to a paid subscription in a channel.
      <br /><br /><img src="multi-actions/output.png?raw=true" width="12" alt="" /> This block returns the following variables:
      <ul>
        <li><u>twitch:all:user:id and twitch:gift-paid-upgrade:user:id $\textit{\textcolor{lime}{(scope:\ Next,\ type:\ String)}}$:</u> number representing the Twitch user (does not change on name change).</li>
        <li><u>twitch:user:type $\textit{\textcolor{lime}{(scope:\ Next,\ type:\ String)}}$:</u> the type of the user (possible values are undefined, 'mod', 'global_mod', 'admin' and 'staff').</li>
        <li><u>twitch:all:user:name and twitch:gift-paid-upgrade:user:name $\textit{\textcolor{lime}{(scope:\ Next,\ type:\ String)}}$:</u> username (like the one shown but all lowercase).</li>
        <li><u>twitch:all:user:display and twitch:gift-paid-upgrade:user:display $\textit{\textcolor{lime}{(scope:\ Next,\ type:\ String)}}$:</u> username as displayed in chat.</li>
        <li><u>twitch:user:color $\textit{\textcolor{lime}{(scope:\ Next,\ type:\ String)}}$:</u> username color displayed in chat.</li>
        <li><u>twitch:flags:broadcaster $\textit{\textcolor{lime}{(scope:\ Next,\ type:\ Boolean)}}$:</u> if the message comes from the streamer (the one who owns the chain, so you).</li>
        <li><u>twitch:flags:founder $\textit{\textcolor{lime}{(scope:\ Next,\ type:\ Boolean)}}$:</u> the first participants in the chain once the affiliation is activated.</li>
        <li><u>twitch:flags:moderator $\textit{\textcolor{lime}{(scope:\ Next,\ type:\ Boolean)}}$:</u> if the message comes from a channel moderator.</li>
        <li><u>twitch:flags:subscriber $\textit{\textcolor{lime}{(scope:\ Next,\ type:\ Boolean)}}$:</u> if the user is currently subscribed to the channel.</li>
        <li><u>twitch:flags:vip $\textit{\textcolor{lime}{(scope:\ Next,\ type:\ Boolean)}}$:</u> if you have given the role of VIP to this user.</li>
        <li><u>twitch:flags:follower $\textit{\textcolor{lime}{(scope:\ Next,\ type:\ Boolean)}}$:</u> lets you know if the user is following the channel.</li>
        <li><u>twitch:gift-paid-upgrade:original:name $\textit{\textcolor{lime}{(scope:\ Next,\ type:\ String)}}$:</u> the name of the user that gifted the original subscription.</li>
        <li><u>twitch:gift-paid-upgrade:original:display $\textit{\textcolor{lime}{(scope:\ Next,\ type:\ String)}}$:</u> the display name of the user that gifted the original subscription.</li>
      </ul>
    </td>
  </tr>
</table>

### Twitch - Host

<table>
  <tr>
    <td width="200">
      <a href="multi-actions/visuals/inputs-twitch-host.png?raw=true"><img src="multi-actions/visuals/inputs-twitch-host.png?raw=true" alt="" /></a>
      <br /><a href="multi-actions/visuals/outputs-twitch-host.png?raw=true"><img src="multi-actions/visuals/outputs-twitch-host.png?raw=true" alt="" /></a>
    </td>
    <td>Share someone else's live directly to their own channel, or react when sharing a channel's live (this feature was announced as deprecated).
      <br /><br /><u>Channel $\textcolor{lightblue}{*}$:</u> name of the channel to take into account.
      <br /><br /><img src="multi-actions/output.png?raw=true" width="12" alt="" /> This block returns the following variables:
      <ul>
        <li><u>twitch:host:channel $\textit{\textcolor{lime}{(scope:\ Next,\ type:\ String)}}$:</u> name of the channel to take into account.</li>
        <li><u>twitch:host:count $\textit{\textcolor{lime}{(scope:\ Next,\ type:\ Number)}}$:</u> number of users viewing this share.</li>
      </ul>
    </td>
  </tr>
</table>

### Twitch - Hosted

<table>
  <tr>
    <td width="200"><a href="multi-actions/visuals/outputs-twitch-hosted.png?raw=true"><img src="multi-actions/visuals/outputs-twitch-hosted.png?raw=true" alt="" /></a></td>
    <td>React when shared to another channel (this feature was announced as deprecated).
      <br /><br /><u>Channel:</u> name of the channel to take into account.
      <br /><br /><img src="multi-actions/output.png?raw=true" width="12" alt="" /> This block returns the following variables:
      <ul>
        <li><u>twitch:hosted:channel $\textit{\textcolor{lime}{(scope:\ Next,\ type:\ String)}}$:</u> name of the channel to take into account (so your channel).</li>
        <li><u>twitch:hosted:count $\textit{\textcolor{lime}{(scope:\ Next,\ type:\ Number)}}$:</u> number of users viewing this share.</li>
      </ul>
    </td>
  </tr>
</table>

### Twitch - Info

<table>
  <tr>
    <td width="200">
      <a href="multi-actions/visuals/inputs-twitch-info.png?raw=true"><img src="multi-actions/visuals/inputs-twitch-info.png?raw=true" alt="" /></a>
      <a href="multi-actions/visuals/both-twitch-info.png?raw=true"><img src="multi-actions/visuals/both-twitch-info.png?raw=true" alt="" /></a>
      <br /><a href="multi-actions/visuals/outputs-twitch-info.png?raw=true"><img src="multi-actions/visuals/outputs-twitch-info.png?raw=true" alt="" /></a>
    </td>
    <td>Triggers when channel information changes, retrieves channel information, or changes channel information.
      <br /><br /><u>Status $\textcolor{lightblue}{*}$:</u> channel live title.
      <br /><u>Game $\textcolor{lightblue}{*}$:</u> game or category of live.
      <br /><u>Channel $\textcolor{lightblue}{*}$:</u> twitch channel for which to retrieve the information.
      <br /><br /><img src="multi-actions/output.png?raw=true" width="12" alt="" /> This block returns the following variables:
      <ul>
        <li><u>twitch:channel:name $\textit{\textcolor{lime}{(scope:\ Next,\ type:\ String)}}$:</u> username (like the one shown but all lowercase).</li>
        <li><u>twitch:channel:display $\textit{\textcolor{lime}{(scope:\ Next,\ type:\ String)}}$:</u> username as displayed in chat.</li>
        <li><u>twitch:channel:title $\textit{\textcolor{lime}{(scope:\ Next,\ type:\ String)}}$:</u> channel live title.</li>
        <li><u>twitch:channel:lang $\textit{\textcolor{lime}{(scope:\ Next,\ type:\ String)}}$:</u> channel language.</li>
        <li><u>twitch:channel:game:id $\textit{\textcolor{lime}{(scope:\ Next,\ type:\ String)}}$:</u> unique number representing the game or category.</li>
        <li><u>twitch:channel:game:name $\textit{\textcolor{lime}{(scope:\ Next,\ type:\ String)}}$:</u> name written as featured by $\textcolor{orange}{Twitch}$.</li>
        <li><u>twitch:channel:game:image $\textit{\textcolor{lime}{(scope:\ Next,\ type:\ String)}}$:</u> game or category image (includes two values to replace <code>{width}</code> and <code>{height}</code>).</li>
      </ul>
    </td>
  </tr>
</table>

### Twitch - Message

<table>
  <tr>
    <td width="200">
      <a href="multi-actions/visuals/inputs-twitch-message.png?raw=true"><img src="multi-actions/visuals/inputs-twitch-message.png?raw=true" alt="" /></a>
      <br /><a href="multi-actions/visuals/outputs-twitch-message.png?raw=true"><img src="multi-actions/visuals/outputs-twitch-message.png?raw=true" alt="" /></a>
    </td>
    <td>Send a message on the chat or react to these messages.
      <br /><br /><u>Message $\textcolor{lightblue}{*}$:</u> message sent for orange block, or message received from a user for green block (if left blank, reacts to all messages).
      <br /><u>Case sensitive:</u> must have the same upper and lower case if the box is checked, otherwise <code>GooD</code> and <code>good</code> are considered identical.
      <br /><u>Contains sentence:</u> the word can be anywhere in the message if the box is checked, otherwise the message must be exactly as entered.
      <br /><u>Type of viewer:</u> check the boxes corresponding to the types of viewers who can operate the block.
      <br /><br /><img src="multi-actions/output.png?raw=true" width="12" alt="" /> This block returns the following variables:
      <ul>
        <li><u>twitch:message $\textit{\textcolor{lime}{(scope:\ Next,\ type:\ String)}}$:</u> message sent by the user on the chat.</li>
        <li><u>twitch:message:id $\textit{\textcolor{lime}{(scope:\ Next,\ type:\ String)}}$:</u> identifier of the received message.</li>
        <li><u>twitch:message:date and twitch:message:time:</u> date message received (refer to date and time variables which are presented in the same way).</li>
        <li><u>twitch:message:type $\textit{\textcolor{lime}{(scope:\ Next,\ type:\ String)}}$:</u> returns `Message` in this case.</li>
        <li><u>twitch:user:id $\textit{\textcolor{lime}{(scope:\ Next,\ type:\ String)}}$:</u> unique user identifier.</li>
        <li><u>twitch:user:type $\textit{\textcolor{lime}{(scope:\ Next,\ type:\ String)}}$:</u> the type of the user (possible values are undefined, 'mod', 'global_mod', 'admin' and 'staff').</li>
        <li><u>twitch:user:name $\textit{\textcolor{lime}{(scope:\ Next,\ type:\ String)}}$:</u> lowercase username.</li>
        <li><u>twitch:user:display $\textit{\textcolor{lime}{(scope:\ Next,\ type:\ String)}}$:</u> user name including the capitals chosen by the user.</li>
        <li><u>twitch:user:color $\textit{\textcolor{lime}{(scope:\ Next,\ type:\ String)}}$:</u> username color displayed in chat.</li>
        <li><u>twitch:flags:broadcaster $\textit{\textcolor{lime}{(scope:\ Next,\ type:\ Boolean)}}$:</u> if the message comes from the streamer (the one who owns the chain, so you).</li>
        <li><u>twitch:flags:founder $\textit{\textcolor{lime}{(scope:\ Next,\ type:\ Boolean)}}$:</u> the first participants in the chain once the affiliation is activated.</li>
        <li><u>twitch:flags:moderator $\textit{\textcolor{lime}{(scope:\ Next,\ type:\ Boolean)}}$:</u> if the message comes from a channel moderator.</li>
        <li><u>twitch:flags:subscriber $\textit{\textcolor{lime}{(scope:\ Next,\ type:\ Boolean)}}$:</u> if the user is currently subscribed to the channel.</li>
        <li><u>twitch:flags:vip $\textit{\textcolor{lime}{(scope:\ Next,\ type:\ Boolean)}}$:</u> if you have given the role of VIP to this user.</li>
        <li><u>twitch:flags:follower $\textit{\textcolor{lime}{(scope:\ Next,\ type:\ Boolean)}}$:</u> lets you know if the user is following the channel.</li>
      </ul>
    </td>
  </tr>
</table>

### Twitch - Message Delay

<table>
  <tr>
    <td width="200"><a href="multi-actions/visuals/inputs-twitch-message-delay.png?raw=true"><img src="multi-actions/visuals/inputs-twitch-message-delay.png?raw=true" alt="" /></a></td>
    <td>Configures the chat message delay, which allows messages to be moderated before they appear for viewers (does not affect moderators).
      <br /><br /><u>Delay:</u> duration before the message is visible to everyone (in seconds).
      <br /><u>State:</u>
      <ul>
        <li><u>On:</u> activate message delay.</li>
        <li><u>Off:</u> deactivate message delay.</li>
      </ul>
    </td>
  </tr>
</table>

### Twitch - Message Remove

<table>
  <tr>
    <td width="200"><a href="multi-actions/visuals/outputs-twitch-message-remove.png?raw=true"><img src="multi-actions/visuals/outputs-twitch-message-remove.png?raw=true" alt="" /></a></td>
    <td>Fires when a single message is removed from a channel.
      <br /><br /><u>Message:</u> message sent for orange block, or message received from a user for green block (if left blank, reacts to all messages).
      <br /><u>Case sensitive:</u> must have the same upper and lower case if the box is checked, otherwise <code>GooD</code> and <code>good</code> are considered identical.
      <br /><u>Contains sentence:</u> the word can be anywhere in the message if the box is checked, otherwise the message must be exactly as entered.
      <br /><u>Type of viewer:</u> check the boxes corresponding to the types of viewers who can operate the block.
      <br /><br /><img src="multi-actions/output.png?raw=true" width="12" alt="" /> This block returns the following variables:
      <ul>
        <li><u>twitch:message $\textit{\textcolor{lime}{(scope:\ Next,\ type:\ String)}}$:</u> message sent by the user on the chat.</li>
        <li><u>twitch:message:id $\textit{\textcolor{lime}{(scope:\ Next,\ type:\ String)}}$:</u> identifier of the received message.</li>
        <li><u>twitch:message:date and twitch:message:time:</u> date the message was deleted (refer to date and time variables which are presented in the same way).</li>
        <li><u>twitch:message:type $\textit{\textcolor{lime}{(scope:\ Next,\ type:\ String)}}$:</u> returns `MessageRemove` in this case.</li>
        <li><u>twitch:user:type $\textit{\textcolor{lime}{(scope:\ Next,\ type:\ String)}}$:</u> the type of the user (possible values are undefined, 'mod', 'global_mod', 'admin' and 'staff').</li>
        <li><u>twitch:user:name $\textit{\textcolor{lime}{(scope:\ Next,\ type:\ String)}}$:</u> lowercase username.</li>
      </ul>
    </td>
  </tr>
</table>

### Twitch - Prime Community Gift

<table>
  <tr>
    <td width="200"><a href="multi-actions/visuals/outputs-twitch-prime-community-gift.png?raw=true"><img src="multi-actions/visuals/outputs-twitch-prime-community-gift.png?raw=true" alt="" /></a></td>
    <td>Fires when a user gifts a Twitch Prime benefit to the channel.
      <br /><br /><img src="multi-actions/output.png?raw=true" width="12" alt="" /> This block returns the following variables:
      <ul>
        <li><u>twitch:all:user:id and twitch:prime-community-gift:user:id $\textit{\textcolor{lime}{(scope:\ Next,\ type:\ String)}}$:</u> number representing the Twitch user (does not change on name change).</li>
        <li><u>twitch:user:type $\textit{\textcolor{lime}{(scope:\ Next,\ type:\ String)}}$:</u> the type of the user (possible values are undefined, 'mod', 'global_mod', 'admin' and 'staff').</li>
        <li><u>twitch:all:user:name and twitch:prime-community-gift:user:name $\textit{\textcolor{lime}{(scope:\ Next,\ type:\ String)}}$:</u> username (like the one shown but all lowercase).</li>
        <li><u>twitch:all:user:display and twitch:prime-community-gift:user:display $\textit{\textcolor{lime}{(scope:\ Next,\ type:\ String)}}$:</u> username as displayed in chat.</li>
        <li><u>twitch:user:color $\textit{\textcolor{lime}{(scope:\ Next,\ type:\ String)}}$:</u> username color displayed in chat.</li>
        <li><u>twitch:flags:broadcaster $\textit{\textcolor{lime}{(scope:\ Next,\ type:\ Boolean)}}$:</u> if the message comes from the streamer (the one who owns the chain, so you).</li>
        <li><u>twitch:flags:founder $\textit{\textcolor{lime}{(scope:\ Next,\ type:\ Boolean)}}$:</u> the first participants in the chain once the affiliation is activated.</li>
        <li><u>twitch:flags:moderator $\textit{\textcolor{lime}{(scope:\ Next,\ type:\ Boolean)}}$:</u> if the message comes from a channel moderator.</li>
        <li><u>twitch:flags:subscriber $\textit{\textcolor{lime}{(scope:\ Next,\ type:\ Boolean)}}$:</u> if the user is currently subscribed to the channel.</li>
        <li><u>twitch:flags:vip $\textit{\textcolor{lime}{(scope:\ Next,\ type:\ Boolean)}}$:</u> if you have given the role of VIP to this user.</li>
        <li><u>twitch:flags:follower $\textit{\textcolor{lime}{(scope:\ Next,\ type:\ Boolean)}}$:</u> lets you know if the user is following the channel.</li>
      </ul>
    </td>
  </tr>
</table>

### Twitch - Prime Paid Upgrade

<table>
  <tr>
    <td width="200"><a href="multi-actions/visuals/outputs-twitch-prime-paid-upgrade.png?raw=true"><img src="multi-actions/visuals/outputs-twitch-prime-paid-upgrade.png?raw=true" alt="" /></a></td>
    <td>Fires when a user upgrades their Prime subscription to a paid subscription in a channel.
      <br /><br /><img src="multi-actions/output.png?raw=true" width="12" alt="" /> This block returns the following variables:
      <ul>
        <li><u>twitch:all:user:id and twitch:prime-paid-upgrade:user:id $\textit{\textcolor{lime}{(scope:\ Next,\ type:\ String)}}$:</u> number representing the Twitch user (does not change on name change).</li>
        <li><u>twitch:all:user:name and twitch:prime-paid-upgrade:user:name $\textit{\textcolor{lime}{(scope:\ Next,\ type:\ String)}}$:</u> username (like the one shown but all lowercase).</li>
        <li><u>twitch:all:user:display and twitch:prime-paid-upgrade:user:display $\textit{\textcolor{lime}{(scope:\ Next,\ type:\ String)}}$:</u> username as displayed in chat.</li>
        <li><u>twitch:prime-paid-upgrade:plan:id $\textit{\textcolor{lime}{(scope:\ Next,\ type:\ String)}}$:</u> the plan ID of the subscription.</li>
      </ul>
    </td>
  </tr>
</table>

### Twitch - Raid

<table>
  <tr>
    <td width="200">
      <a href="multi-actions/visuals/inputs-twitch-raid.png?raw=true"><img src="multi-actions/visuals/inputs-twitch-raid.png?raw=true" alt="" /></a>
      <br /><a href="multi-actions/visuals/outputs-twitch-raid.png?raw=true"><img src="multi-actions/visuals/outputs-twitch-raid.png?raw=true" alt="" /></a>
    </td>
    <td>Allows you to raid (which brings viewers to another channel), or reacts when another channel sends their viewers to your channel.
      <br /><br /><u>Channel $\textcolor{lightblue}{*}$:</u> name of the channel to take into account.
      <br /><br /><img src="multi-actions/output.png?raw=true" width="12" alt="" /> This block returns the following variables:
      <ul>
        <li><u>twitch:raid:channel $\textit{\textcolor{lime}{(scope:\ Next,\ type:\ String)}}$:</u> name of the channel to take into account.</li>
        <li><u>twitch:raid:count $\textit{\textcolor{lime}{(scope:\ Next,\ type:\ Number)}}$:</u> number of users viewing this share.</li>
        <li><u>twitch:user:id $\textit{\textcolor{lime}{(scope:\ Next,\ type:\ String)}}$:</u> unique user identifier.</li>
        <li><u>twitch:user:type $\textit{\textcolor{lime}{(scope:\ Next,\ type:\ String)}}$:</u> the type of the user (possible values are undefined, 'mod', 'global_mod', 'admin' and 'staff').</li>
        <li><u>twitch:user:name $\textit{\textcolor{lime}{(scope:\ Next,\ type:\ String)}}$:</u> lowercase username.</li>
        <li><u>twitch:user:display $\textit{\textcolor{lime}{(scope:\ Next,\ type:\ String)}}$:</u> user name including the capitals chosen by the user.</li>
        <li><u>twitch:user:color $\textit{\textcolor{lime}{(scope:\ Next,\ type:\ String)}}$:</u> username color displayed in chat.</li>
        <li><u>twitch:flags:broadcaster $\textit{\textcolor{lime}{(scope:\ Next,\ type:\ Boolean)}}$:</u> if the message comes from the streamer (the one who owns the chain, so you).</li>
        <li><u>twitch:flags:founder $\textit{\textcolor{lime}{(scope:\ Next,\ type:\ Boolean)}}$:</u> the first participants in the chain once the affiliation is activated.</li>
        <li><u>twitch:flags:moderator $\textit{\textcolor{lime}{(scope:\ Next,\ type:\ Boolean)}}$:</u> if the message comes from a channel moderator.</li>
        <li><u>twitch:flags:subscriber $\textit{\textcolor{lime}{(scope:\ Next,\ type:\ Boolean)}}$:</u> if the user is currently subscribed to the channel.</li>
        <li><u>twitch:flags:vip $\textit{\textcolor{lime}{(scope:\ Next,\ type:\ Boolean)}}$:</u> if you have given the role of VIP to this user.</li>
        <li><u>twitch:flags:follower $\textit{\textcolor{lime}{(scope:\ Next,\ type:\ Boolean)}}$:</u> lets you know if the user is following the channel.</li>
      </ul>
    </td>
  </tr>
</table>

### Twitch - Raid Cancel

<table>
  <tr>
    <td width="200">
      <a href="multi-actions/visuals/inputs-twitch-raid-cancel.png?raw=true"><img src="multi-actions/visuals/inputs-twitch-raid-cancel.png?raw=true" alt="" /></a>
      <br /><a href="multi-actions/visuals/outputs-twitch-raid-cancel.png?raw=true"><img src="multi-actions/visuals/outputs-twitch-raid-cancel.png?raw=true" alt="" /></a>
    </td>
    <td>Triggers when the raid in progress is canceled before the countdown ends.</td>
  </tr>
</table>

### Twitch - Redemption

<table>
  <tr>
    <td width="200"><a href="multi-actions/visuals/outputs-twitch-redemption.png?raw=true"><img src="multi-actions/visuals/outputs-twitch-redemption.png?raw=true" alt="" /></a></td>
    <td>Triggers when a viewer activates a reward using their channel points.
      <br /><br /><u>Reward:</u> relevant reward (if left blank, reacts to all rewards).
      <br /><br /><img src="multi-actions/output.png?raw=true" width="12" alt="" /> This block returns the following variables:
      <ul>
        <li><u>twitch:all:user:id and twitch:redemption:user:id $\textit{\textcolor{lime}{(scope:\ Next,\ type:\ String)}}$:</u> number representing the Twitch user (does not change on name change).</li>
        <li><u>twitch:user:type $\textit{\textcolor{lime}{(scope:\ Next,\ type:\ String)}}$:</u> the type of the user (possible values are undefined, 'mod', 'global_mod', 'admin' and 'staff').</li>
        <li><u>twitch:all:user:name and twitch:redemption:user:name $\textit{\textcolor{lime}{(scope:\ Next,\ type:\ String)}}$:</u> username (like the one shown but all lowercase).</li>
        <li><u>twitch:all:user:display and twitch:redemption:user:display $\textit{\textcolor{lime}{(scope:\ Next,\ type:\ String)}}$:</u> username as displayed in chat.</li>
        <li><u>twitch:redemption:id $\textit{\textcolor{lime}{(scope:\ Next,\ type:\ String)}}$:</u> unique reward identifier.</li>
        <li><u>twitch:redemption:title $\textit{\textcolor{lime}{(scope:\ Next,\ type:\ String)}}$:</u> reward title.</li>
        <li><u>twitch:redemption:prompt $\textit{\textcolor{lime}{(scope:\ Next,\ type:\ String)}}$:</u> reward comment.</li>
        <li><u>twitch:redemption:cost $\textit{\textcolor{lime}{(scope:\ Next,\ type:\ Number)}}$:</u> how many points the reward costs.</li>
        <li><u>twitch:redemption:queued $\textit{\textcolor{lime}{(scope:\ Next,\ type:\ Boolean)}}$:</u> whether the reward gets added to the request queue..</li>
        <li><u>twitch:redemption:images:1x $\textit{\textcolor{lime}{(scope:\ Next,\ type:\ String)}}$:</u> web address of the reduced size image.</li>
        <li><u>twitch:redemption:images:2x $\textit{\textcolor{lime}{(scope:\ Next,\ type:\ String)}}$:</u> web address of the medium size image.</li>
        <li><u>twitch:redemption:images:4x $\textit{\textcolor{lime}{(scope:\ Next,\ type:\ String)}}$:</u> web address of the large image.</li>
      </ul>
    </td>
  </tr>
</table>

### Twitch - Reward Gift

<table>
  <tr>
    <td width="200"><a href="multi-actions/visuals/outputs-twitch-reward-gift.png?raw=true"><img src="multi-actions/visuals/outputs-twitch-reward-gift.png?raw=true" alt="" /></a></td>
    <td>Fires when a user gifts rewards during a special event.
      <br /><br /><img src="multi-actions/output.png?raw=true" width="12" alt="" /> This block returns the following variables:
      <ul>
        <li><u>twitch:all:user:id and twitch:reward:user:id $\textit{\textcolor{lime}{(scope:\ Next,\ type:\ String)}}$:</u> number representing the Twitch user (does not change on name change).</li>
        <li><u>twitch:user:type $\textit{\textcolor{lime}{(scope:\ Next,\ type:\ String)}}$:</u> the type of the user (possible values are undefined, 'mod', 'global_mod', 'admin' and 'staff').</li>
        <li><u>twitch:all:user:name and twitch:reward:user:name $\textit{\textcolor{lime}{(scope:\ Next,\ type:\ String)}}$:</u> username (like the one shown but all lowercase).</li>
        <li><u>twitch:all:user:display and twitch:reward:user:display $\textit{\textcolor{lime}{(scope:\ Next,\ type:\ String)}}$:</u> username as displayed in chat.</li>
        <li><u>twitch:reward:original:id $\textit{\textcolor{lime}{(scope:\ Next,\ type:\ String)}}$:</u> the user ID of the gifter.</li>
        <li><u>twitch:reward:original:name $\textit{\textcolor{lime}{(scope:\ Next,\ type:\ String)}}$:</u> the name of the gifter.</li>
        <li><u>twitch:reward:original:display $\textit{\textcolor{lime}{(scope:\ Next,\ type:\ String)}}$:</u> the display name of the gifter.</li>
        <li><u>twitch:reward:count $\textit{\textcolor{lime}{(scope:\ Next,\ type:\ Number)}}$:</u> the amount of rewards that were shared.</li>
        <li><u>twitch:reward:domain $\textit{\textcolor{lime}{(scope:\ Next,\ type:\ String)}}$:</u> the domain of the reward, i.e. an identifier of the special event that caused these rewards..</li>
        <li><u>twitch:reward:shared $\textit{\textcolor{lime}{(scope:\ Next,\ type:\ Number)}}$:</u> the amount of total rewards the user shared..</li>
      </ul>
    </td>
  </tr>
</table>

### Twitch - Ritual

<table>
  <tr>
    <td width="200"><a href="multi-actions/visuals/outputs-twitch-ritual.png?raw=true"><img src="multi-actions/visuals/outputs-twitch-ritual.png?raw=true" alt="" /></a></td>
    <td>Fires when a user performs a "ritual" in a channel (new user).
      <br /><br /><img src="multi-actions/output.png?raw=true" width="12" alt="" /> This block returns the following variables:
      <ul>
        <li><u>twitch:ritual:name $\textit{\textcolor{lime}{(scope:\ Next,\ type:\ String)}}$:</u> ritual name (here `new_chatter`).</li>
        <li><u>twitch:ritual:message $\textit{\textcolor{lime}{(scope:\ Next,\ type:\ String)}}$:</u> ritual message.</li>
        <li><u>twitch:all:user:id and twitch:ritual:user:id $\textit{\textcolor{lime}{(scope:\ Next,\ type:\ String)}}$:</u> number representing the Twitch user (does not change on name change).</li>
        <li><u>twitch:user:type $\textit{\textcolor{lime}{(scope:\ Next,\ type:\ String)}}$:</u> the type of the user (possible values are undefined, 'mod', 'global_mod', 'admin' and 'staff').</li>
        <li><u>twitch:all:user:name and twitch:ritual:user:name $\textit{\textcolor{lime}{(scope:\ Next,\ type:\ String)}}$:</u> username (like the one shown but all lowercase).</li>
        <li><u>twitch:all:user:display and twitch:ritual:user:display $\textit{\textcolor{lime}{(scope:\ Next,\ type:\ String)}}$:</u> username as displayed in chat.</li>
        <li><u>twitch:user:color $\textit{\textcolor{lime}{(scope:\ Next,\ type:\ String)}}$:</u> username color displayed in chat.</li>
        <li><u>twitch:flags:broadcaster $\textit{\textcolor{lime}{(scope:\ Next,\ type:\ Boolean)}}$:</u> if the message comes from the streamer (the one who owns the chain, so you).</li>
        <li><u>twitch:flags:founder $\textit{\textcolor{lime}{(scope:\ Next,\ type:\ Boolean)}}$:</u> the first participants in the chain once the affiliation is activated.</li>
        <li><u>twitch:flags:moderator $\textit{\textcolor{lime}{(scope:\ Next,\ type:\ Boolean)}}$:</u> if the message comes from a channel moderator.</li>
        <li><u>twitch:flags:subscriber $\textit{\textcolor{lime}{(scope:\ Next,\ type:\ Boolean)}}$:</u> if the user is currently subscribed to the channel.</li>
        <li><u>twitch:flags:vip $\textit{\textcolor{lime}{(scope:\ Next,\ type:\ Boolean)}}$:</u> if you have given the role of VIP to this user.</li>
        <li><u>twitch:flags:follower $\textit{\textcolor{lime}{(scope:\ Next,\ type:\ Boolean)}}$:</u> lets you know if the user is following the channel.</li>
      </ul>
    </td>
  </tr>
</table>

### Twitch - Slow Mode

<table>
  <tr>
    <td width="200">
      <a href="multi-actions/visuals/inputs-twitch-slow.png?raw=true"><img src="multi-actions/visuals/inputs-twitch-slow.png?raw=true" alt="" /></a>
      <br /><a href="multi-actions/visuals/outputs-twitch-slow.png?raw=true"><img src="multi-actions/visuals/outputs-twitch-slow.png?raw=true" alt="" /></a>
    </td>
    <td>Adds a delay between each message from the same viewer, giving you more time to read, or react when changing this option.
      <br /><br /><u>Delay:</u> time between each message (in seconds).
      <br /><u>State:</u>
      <ul>
        <li><u>On:</u> activate slow mode.</li>
        <li><u>Both:</u> reacts as much to activation as to deactivation.</li>
        <li><u>Off:</u> deactivate slow mode.</li>
      </ul>
    </td>
  </tr>
</table>

### Twitch - Standard Pay Forward

<table>
  <tr>
    <td width="200"><a href="multi-actions/visuals/outputs-twitch-standard-pay-forward.png?raw=true"><img src="multi-actions/visuals/outputs-twitch-standard-pay-forward.png?raw=true" alt="" /></a></td>
    <td>Fires when a user pays forward a subscription that was gifted to them to a specific user.</td>
  </tr>
</table>

### Twitch - Subscribe

<table>
  <tr>
    <td width="200"><a href="multi-actions/visuals/outputs-twitch-sub.png?raw=true"><img src="multi-actions/visuals/outputs-twitch-sub.png?raw=true" alt="" /></a></td>
    <td>Fires when a user subscribes to a channel.</td>
  </tr>
</table>

### Twitch - Subscribe Again

<table>
  <tr>
    <td width="200"><a href="multi-actions/visuals/outputs-twitch-resub.png?raw=true"><img src="multi-actions/visuals/outputs-twitch-resub.png?raw=true" alt="" /></a></td>
    <td>Fires when a user resubscribes to a channel.
      <br /><br /><img src="multi-actions/output.png?raw=true" width="12" alt="" /> This block returns the following variables:
      <ul>
        <li><u>twitch:all:user:id and twitch:subscribe:user:id $\textit{\textcolor{lime}{(scope:\ Next,\ type:\ String)}}$:</u> number representing the Twitch user (does not change on name change).</li>
        <li><u>twitch:user:type $\textit{\textcolor{lime}{(scope:\ Next,\ type:\ String)}}$:</u> the type of the user (possible values are undefined, 'mod', 'global_mod', 'admin' and 'staff').</li>
        <li><u>twitch:all:user:name and twitch:subscribe:user:name $\textit{\textcolor{lime}{(scope:\ Next,\ type:\ String)}}$:</u> username (like the one shown but all lowercase).</li>
        <li><u>twitch:all:user:display and twitch:subscribe:user:display $\textit{\textcolor{lime}{(scope:\ Next,\ type:\ String)}}$:</u> username as displayed in chat.</li>
        <li><u>twitch:user:color $\textit{\textcolor{lime}{(scope:\ Next,\ type:\ String)}}$:</u> username color displayed in chat.</li>
        <li><u>twitch:flags:broadcaster $\textit{\textcolor{lime}{(scope:\ Next,\ type:\ Boolean)}}$:</u> if the message comes from the streamer (the one who owns the chain, so you).</li>
        <li><u>twitch:flags:founder $\textit{\textcolor{lime}{(scope:\ Next,\ type:\ Boolean)}}$:</u> the first participants in the chain once the affiliation is activated.</li>
        <li><u>twitch:flags:moderator $\textit{\textcolor{lime}{(scope:\ Next,\ type:\ Boolean)}}$:</u> if the message comes from a channel moderator.</li>
        <li><u>twitch:flags:subscriber $\textit{\textcolor{lime}{(scope:\ Next,\ type:\ Boolean)}}$:</u> if the user is currently subscribed to the channel.</li>
        <li><u>twitch:flags:vip $\textit{\textcolor{lime}{(scope:\ Next,\ type:\ Boolean)}}$:</u> if you have given the role of VIP to this user.</li>
        <li><u>twitch:flags:follower $\textit{\textcolor{lime}{(scope:\ Next,\ type:\ Boolean)}}$:</u> lets you know if the user is following the channel.</li>
        <li><u>twitch:subscribe:message $\textit{\textcolor{lime}{(scope:\ Next,\ type:\ String)}}$:</u> message sent with this subscription notification.</li>
        <li><u>twitch:subscribe:months $\textit{\textcolor{lime}{(scope:\ Next,\ type:\ Number)}}$:</u> the number of total months of subscriptions for the channel.</li>
        <li><u>twitch:subscribe:plan:id $\textit{\textcolor{lime}{(scope:\ Next,\ type:\ String)}}$:</u> the plan ID of the subscription.</li>
        <li><u>twitch:subscribe:plan:name $\textit{\textcolor{lime}{(scope:\ Next,\ type:\ String)}}$:</u>the plan name of the subscription .</li>
        <li><u>twitch:subscribe:streak $\textit{\textcolor{lime}{(scope:\ Next,\ type:\ Number)}}$:</u> the number of consecutive months of subscriptions for the channel.</li>
        <li><u>twitch:subscribe:prime $\textit{\textcolor{lime}{(scope:\ Next,\ type:\ Boolean)}}$:</u> whether the subscription was "paid" for with Twitch Prime.</li>
      </ul>
    </td>
  </tr>
</table>

### Twitch - Subscribe Extend

<table>
  <tr>
    <td width="200"><a href="multi-actions/visuals/outputs-twitch-sub-extend.png?raw=true"><img src="multi-actions/visuals/outputs-twitch-sub-extend.png?raw=true" alt="" /></a></td>
    <td>Fires when a user extends their subscription using a Sub Token.</td>
  </tr>
</table>

### Twitch - Subscribe Gift

<table>
  <tr>
    <td width="200"><a href="multi-actions/visuals/outputs-twitch-sub-gift.png?raw=true"><img src="multi-actions/visuals/outputs-twitch-sub-gift.png?raw=true" alt="" /></a></td>
    <td>Fires when a user gifts a subscription to a channel to another user.</td>
  </tr>
</table>

### Twitch - Subscribers Only

<table>
  <tr>
    <td width="200">
      <a href="multi-actions/visuals/inputs-twitch-subs-only.png?raw=true"><img src="multi-actions/visuals/inputs-twitch-subs-only.png?raw=true" alt="" /></a>
      <br /><a href="multi-actions/visuals/outputs-twitch-subs-only.png?raw=true"><img src="multi-actions/visuals/outputs-twitch-subs-only.png?raw=true" alt="" /></a>
    </td>
    <td>Make sure that only people who are subscribed to the channel can talk in the chat, or react when changing this option.
      <br /><br /><u>State:</u>
      <ul>
        <li><u>On:</u> activate subscribers only mode.</li>
        <li><u>Both:</u> reacts as much to activation as to deactivation.</li>
        <li><u>Off:</u> deactivate subscribers only mode.</li>
      </ul>
    </td>
  </tr>
</table>

### Twitch - Timeout

<table>
  <tr>
    <td width="200">
      <a href="multi-actions/visuals/inputs-twitch-timeout.png?raw=true"><img src="multi-actions/visuals/inputs-twitch-timeout.png?raw=true" alt="" /></a>
      <br /><a href="multi-actions/visuals/outputs-twitch-timeout.png?raw=true"><img src="multi-actions/visuals/outputs-twitch-timeout.png?raw=true" alt="" /></a>
    </td>
    <td>Temporarily ban a user or react to a temporary ban.
      <br /><br /><u>User $\textcolor{lightblue}{*}$:</u> targeted user.
      <br /><u>Reason $\textcolor{lightblue}{*}$:</u> the reason the temporary ban occurred.
      <br /><u>Duration:</u> duration after which the ban will end automatically (in seconds).
      <br /><br /><img src="multi-actions/output.png?raw=true" width="12" alt="" /> This block returns the following variables:
      <ul>
        <li><u>twitch:timeout:user:id $\textit{\textcolor{lime}{(scope:\ Next,\ type:\ String)}}$:</u> number representing the Twitch user (does not change on name change).</li>
        <li><u>twitch:timeout:user:name $\textit{\textcolor{lime}{(scope:\ Next,\ type:\ String)}}$:</u> username (like the one shown but all lowercase).</li>
        <li><u>twitch:timeout:user:display $\textit{\textcolor{lime}{(scope:\ Next,\ type:\ String)}}$:</u> username as displayed in chat.</li>
        <li><u>twitch:timeout:reason $\textit{\textcolor{lime}{(scope:\ Next,\ type:\ String)}}$:</u> the reason the temporary ban occurred.</li>
        <li><u>twitch:timeout:start:date and twitch:timeout:start:time:</u> start date of the temporary ban (refer to date and time variables which are presented in the same way).</li>
        <li><u>twitch:timeout:end:date and twitch:timeout:end:time:</u> end date of the temporary ban (refer to date and time variables which are presented in the same way).</li>
      </ul>
    </td>
  </tr>
</table>

### Twitch - Unhost

<table>
  <tr>
    <td width="200">
      <a href="multi-actions/visuals/inputs-twitch-unhost.png?raw=true"><img src="multi-actions/visuals/inputs-twitch-unhost.png?raw=true" alt="" /></a>
      <br /><a href="multi-actions/visuals/outputs-twitch-unhost.png?raw=true"><img src="multi-actions/visuals/outputs-twitch-unhost.png?raw=true" alt="" /></a>
    </td>
    <td>Triggers when the channel stops sharing content from another channel (this feature was announced as deprecated).</td>
  </tr>
</table>

### Twitch - Unique Message

<table>
  <tr>
    <td width="200">
      <a href="multi-actions/visuals/inputs-twitch-unique-message.png?raw=true"><img src="multi-actions/visuals/inputs-twitch-unique-message.png?raw=true" alt="" /></a>
      <br /><a href="multi-actions/visuals/outputs-twitch-unique-message.png?raw=true"><img src="multi-actions/visuals/outputs-twitch-unique-message.png?raw=true" alt="" /></a>
    </td>
    <td>Enables/disables the fact that a user cannot send the same message twice, or react when changing this option.
      <br /><br /><u>State:</u>
      <ul>
        <li><u>On:</u> activate unique message mode.</li>
        <li><u>Both:</u> reacts as much to activation as to deactivation.</li>
        <li><u>Off:</u> deactivate unique message mode.</li>
      </ul>
    </td>
  </tr>
</table>

### Twitch - Whisper

<table>
  <tr>
    <td width="200">
      <a href="multi-actions/visuals/inputs-twitch-whisper.png?raw=true"><img src="multi-actions/visuals/inputs-twitch-whisper.png?raw=true" alt="" /></a>
      <br /><a href="multi-actions/visuals/outputs-twitch-whisper.png?raw=true"><img src="multi-actions/visuals/outputs-twitch-whisper.png?raw=true" alt="" /></a>
    </td>
    <td>Reacts when a private message is received.
      <br /><br /><u>User $\textcolor{lightblue}{*}$:</u> targeted user.
      <br /><u>Message $\textcolor{lightblue}{*}$:</u> message sent for orange block, or message received from a user for green block (if left blank, reacts to all messages).
      <br /><u>Case sensitive:</u> must have the same upper and lower case if the box is checked, otherwise <code>GooD</code> and <code>good</code> are considered identical.
      <br /><u>Contains sentence:</u> the word can be anywhere in the message if the box is checked, otherwise the message must be exactly as entered.
      <br /><br /><img src="multi-actions/output.png?raw=true" width="12" alt="" /> This block returns the following variables:
      <ul>
        <li><u>twitch:message $\textit{\textcolor{lime}{(scope:\ Next,\ type:\ String)}}$:</u> message sent by the user on the chat.</li>
        <li><u>twitch:message:date and twitch:message:time:</u> date message received (refer to date and time variables which are presented in the same way).</li>
        <li><u>twitch:message:type $\textit{\textcolor{lime}{(scope:\ Next,\ type:\ String)}}$:</u> returns `Whisper` in this case.</li>
        <li><u>twitch:user:id $\textit{\textcolor{lime}{(scope:\ Next,\ type:\ String)}}$:</u> unique user identifier.</li>
        <li><u>twitch:user:name $\textit{\textcolor{lime}{(scope:\ Next,\ type:\ String)}}$:</u> lowercase username.</li>
        <li><u>twitch:user:display $\textit{\textcolor{lime}{(scope:\ Next,\ type:\ String)}}$:</u> user name including the capitals chosen by the user.</li>
      </ul>
    </td>
  </tr>
</table>