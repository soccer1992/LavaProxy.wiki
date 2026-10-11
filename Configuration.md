Heres the default LavaProxy configuration:

```toml
tries = ["lobby"]

[servers]
lobby = "localhost:25565"
[logging]
errors = false
pings = true
commands = true
[settings]
motd = "A LavaProxy proxy.<newline>Total connections: {conAmount}"
port = 25577
network-compression = 256 # set to -1 to disable, 0 for every packet is compressed, and above zero for the byte threshold.
online-mode = true
[server-settings] # To override settings per-server, create a table with the name being overrides.server-name, all lowercase.
forward-mode = "none" # none, bungeecord (ip forward), bungeeguard (forward-key), velocity (forward-key)
forward-key = "" # use for bungeeguard, velocity
permissions = [
    "lavaproxy.command.server"
]
[advanced] # only change these if you know what you are doing
public-key-size = 1024
session-servers = ["https://sessionserver.mojang.com/session/minecraft/hasJoined"] # all sessionservers must be written with full path, if you get only a domain, just add /session/minecraft/hasJoined, sessionservers are tested from the order you input them.
haproxy-protocol = false # Enable the HAProxy proxy protocol
optional-haproxy = false # only is in effect if haproxy-protocol is set to true, makes HAProxy packets optional
# This feature allows special forwarding modes, for incoming connections.
# This is different from the regular forwarding-mode, as it acts on the client-side connections, and not the backend ones
# This supports the normal forward-types.
incoming-forwarding-mode = "none"
incoming-forwarding-key = "" # read above for more info on this.
incoming-forwarding-required = true
```


Now each part will be explained.
tries - List of servers that get tried when you join.

[servers] - Your actual server definitions

[logging] - Change logging settings
### [settings] - General settings, here are the documentations

settings.motd - Change the MOTD that gets shown (MiniMessage format)

settings.port - Change the hosting port

settings.network-compression - Changes the required bytes in order to activate compression, any negative number disables it.

settings.online-mode - Enables sessionserver verification before joining (see advanced.session-servers)

### [server-settings] - Settings per-server

server-settings.forward-mode - Sets the forward mode to use, this can be 'none, bungeecord, bungeeguard, velocity'

server-settings.forward-key - Change the forwarding key used in the bungeeguard and velocity forward modes

server-settings.permissions - Sets up permissions.

If you want to override these settings per-server, create a key named [overrides.server-name], in all lowercase.

### [advanced] - Advanced settings that should only be changed if you have a reason to.

advanced.public-key-size - Changes the public key used in online-mode

advanced.session-servers - The sessionservers to try, in full URL format.

advanced.haproxy-protocol - Enables the PROXY protocol

advanced.optional-haproxy - If PROXY protocol is enabled, this will make it optional if true.

advanced.incoming-forwarding-mode - Changes the forwarding mode on INCOMING connections, this takes the same settings as the regular version.

incoming-forwarding-key - Changes the forwarding key on INCOMING connections, this takes the same settings as the regular version.

incoming-forwarding-required - Makes it so the forwarding data must be present (not used in none forwarding)