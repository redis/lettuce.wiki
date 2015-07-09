# Connection Internals

## General
Connections and netty connection events in lettuce are handled by a chain of channel handlers.

* Channel Initializer
* SSL Handler (for SSL connections)
* Channel Activator
* Connection Watchdog (Reconnect)
* Channel Group Listener (register channels in a channel group)
* Command Handler (buffering commands/reply state machine/encode commands to channel)
* Connection (command trigger, external command control by lettuce users)

Connecting to lettuce has four phases:

1. Not connected
2. Connected to channel (usually triggered by `connect()`, the TCP channel is open)
3. Connection initialized (e. g. SSL Handshake done or `channelActive()` on plain connections)
4. Ready to use (`login`/`select` commands will be issued and connection returns on success)

The same flow applies on reconnect.

## Connect Plain
[[assets/Connect Plain.png]]

## Connect SSL
[[assets/Connect SSL.png]]

## Reconnect
[[assets/Reconnect.png]]

## Close Connection
[[assets/Close.png]]