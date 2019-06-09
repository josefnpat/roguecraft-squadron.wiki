# Client to Client

Notes:

* These docs are for version 1013+
* Players must have the save version of the game. Otherwise clients will see `Error: Client and server version do not match.`
* If you plan on playing WAN (Internet) you will need to ensure that the server has your port of choice forwarded. [See here for some documentation on how to forward ports](https://portforward.com/).
* Ensure your firewall settings are not blocking your desired port.
* The default port for RogueCraft Squadron is 26000 (Quad Damage!)

## Host

1. Start RogueCraft Squadron
1. Select `Multiplayer`
1. Select `Host Game`
1. Choose a user name, and press `Accept`.
1. Choose a server name, and press `Accept`.
1. Choose a server port, and press `Accept`.
1. Select a game mode, and press `Start`
1. Click on `Click to show IP` button and share this with clients.
    1. If playing on a Local Area Network, share your LAN address.
    1. If playing across the internet, share your WAN address.

## Client

1. Start RogueCraft Squadron
1. Select `Multiplayer`
1. Select `Direct Connect`
1. Choose a user name, and press `Accept`.
1. Choose a server IP Address (Get this from your host), and press `Accept`.
1. Choose a server port (Get this from your host), and press `Accept`.

# Dedicated Server

RogueCraft Squadron allows you to host a headless server.

Notes:

* These docs are for Ubuntu Linux

## Host

1. Download the windows or linux binary

![Windows binary](https://i.imgur.com/fymblZB.png)

2. Copy the binary to your server. (This demo uses the windows binary)
3. Install [LÖVE](https://love2d.org/) framework. (Supported versions: LÖVE 0.9.2, LÖVE 0.10.x or LÖVE 11.x)
    1. `sudo apt-get install love`
    2. Check your love version with `love --version`
4. Run `love RogueCraftSquadron.exe --server`