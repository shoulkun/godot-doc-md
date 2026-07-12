:::::::::::::::::: {#high-level-multiplayer .document}
[]{#doc-high-level-multiplayer}

# High-level multiplayer {#high-level-multiplayer .title}

:::::: {#high-level-vs-low-level-api .section}
# High-level vs low-level API

The following explains the differences of high- and low-level networking
in Godot as well as some fundamentals. If you want to jump in head-first
and add networking to your first nodes, skip to [Initializing the
network](#initializing-the-network){.reference .internal} below. But
make sure to read the rest later on!

Godot always supported standard low-level networking via :abbr:\`UDP
(User Datagram Protocol)\`, :abbr:\`TCP (Transmission Control
Protocol)\` and some higher-level protocols such as :abbr:\`HTTP
(Hypertext Transfer Protocol)\` and :abbr:\`SSL (Secure Sockets
Layer)\`. These protocols are flexible and can be used for almost
anything. However, using them to synchronize game state manually can be
a large amount of work. Sometimes that work can\'t be avoided or is
worth it, for example when working with a custom server implementation
on the backend. But in most cases, it\'s worthwhile to consider Godot\'s
high-level networking API, which sacrifices some of the fine-grained
control of low-level networking for greater ease of use.

This is due to the inherent limitations of the low-level protocols:

- TCP ensures packets will always arrive reliably and in order, but
  latency is generally higher due to error correction. It\'s also quite
  a complex protocol because it understands what a \"connection\" is,
  and optimizes for goals that often don\'t suit applications like
  multiplayer games. Packets are buffered to be sent in larger batches,
  trading less per-packet overhead for higher latency. This can be
  useful for things like HTTP, but generally not for games. Some of this
  can be configured and disabled (e.g. by disabling \"Nagle\'s
  algorithm\" for the TCP connection).
- UDP is a simpler protocol, which only sends packets (and has no
  concept of a \"connection\"). No error correction makes it pretty
  quick (low latency), but packets may be lost along the way or received
  in the wrong order. Added to that, the MTU (maximum packet size) for
  UDP is generally low (only a few hundred bytes), so transmitting
  larger packets means splitting them, reorganizing them and retrying if
  a part fails.

In general, TCP can be thought of as reliable, ordered, and slow; UDP as
unreliable, unordered and fast. Because of the large difference in
performance, it often makes sense to re-build the parts of TCP wanted
for games (optional reliability and packet order), while avoiding the
unwanted parts (congestion/traffic control features, Nagle\'s algorithm,
etc). Due to this, most game engines come with such an implementation,
and Godot is no exception.

In summary, you can use the low-level networking API for maximum control
and implement everything on top of bare network protocols or use the
high-level API based on :ref:\`SceneTree \<class_SceneTree\>\` that does
most of the heavy lifting behind the scenes in a generally optimized
way.

::: {.admonition .note}
Note

Most of Godot\'s supported platforms offer all or most of the mentioned
high- and low-level networking features. As networking is always largely
hardware and operating system dependent, however, some features may
change or not be available on some target platforms. Most notably, the
HTML5 platform currently offers WebSockets and WebRTC support but lacks
some of the higher-level features, as well as raw access to low-level
protocols like TCP and UDP.
:::

::: {.admonition .note}
Note

More about TCP/IP, UDP, and networking:
[https://gafferongames.com/post/udp_vs_tcp/](https://gafferongames.com/post/udp_vs_tcp/){.reference
.external}

Gaffer On Games has a lot of useful articles about networking in Games
([here](https://gafferongames.com/categories/game-networking/){.reference
.external}), including the comprehensive [introduction to networking
models in
games](https://gafferongames.com/post/what_every_programmer_needs_to_know_about_game_networking/){.reference
.external}.
:::

::: {.admonition .warning}
Warning

Adding networking to your game comes with some responsibility. It can
make your application vulnerable if done wrong and may lead to cheats or
exploits. It may even allow an attacker to compromise the machines your
application runs on and use your servers to send spam, attack others or
steal your users\' data if they play your game.

This is always the case when networking is involved and has nothing to
do with Godot. You can of course experiment, but when you release a
networked application, always take care of any possible security
concerns.
:::
::::::

::: {#mid-level-abstraction .section}
# Mid-level abstraction

Before going into how we would like to synchronize a game across the
network, it can be helpful to understand how the base network API for
synchronization works.

Godot uses a mid-level object :ref:\`MultiplayerPeer
\<class_MultiplayerPeer\>\`. This object is not meant to be created
directly, but is designed so that several C++ implementations can
provide it.

This object extends from :ref:\`PacketPeer \<class_PacketPeer\>\`, so it
inherits all the useful methods for serializing, sending and receiving
data. On top of that, it adds methods to set a peer, transfer mode, etc.
It also includes signals that will let you know when peers connect or
disconnect.

This class interface can abstract most types of network layers,
topologies and libraries. By default, Godot provides an implementation
based on ENet (:ref:\`ENetMultiplayerPeer
\<class_ENetMultiplayerPeer\>\`), one based on WebRTC
(:ref:\`WebRTCMultiplayerPeer \<class_WebRTCMultiplayerPeer\>\`), and
one based on WebSocket (:ref:\`WebSocketMultiplayerPeer
\<class_WebSocketMultiplayerPeer\>\`), but this could be used to
implement mobile APIs (for ad hoc WiFi, Bluetooth) or custom
device/console-specific networking APIs.

For most common cases, using this object directly is discouraged, as
Godot provides even higher level networking facilities. This object is
still made available in case a game has specific needs for a lower-level
API.
:::

::: {#hosting-considerations .section}
# Hosting considerations

When hosting a server, clients on your :abbr:\`LAN (Local Area
Network)\` can connect using the internal IP address which is usually of
the form [`192.168.*.*`{.docutils .literal}](.pre). This internal IP
address is **not** reachable by non-LAN/Internet clients.

On Windows, you can find your internal IP address by opening a command
prompt and entering `ipconfig`{.docutils .literal}. On macOS, open a
Terminal and enter `ifconfig`{.docutils .literal}. On Linux, open a
terminal and enter `ip addr`{.docutils .literal}.

If you\'re hosting a server on your own machine and want non-LAN clients
to connect to it, you\'ll probably have to *forward* the server port on
your router. This is required to make your server reachable from the
Internet since most residential connections use a
[NAT](https://en.wikipedia.org/wiki/Network_address_translation){.reference
.external}. Godot\'s high-level multiplayer API only uses UDP, so you
must forward the port in UDP, not just TCP.

After forwarding a UDP port and making sure your server uses that port,
you can use [this website](https://icanhazip.com/){.reference .external}
to find your public IP address. Then give this public IP address to any
Internet clients that wish to connect to your server.

Godot\'s high-level multiplayer API uses a modified version of ENet
which allows for full IPv6 support.
:::

:::: {#initializing-the-network .section}
# Initializing the network

High-level networking in Godot is managed by the :ref:\`SceneTree
\<class_SceneTree\>\`.

Each node has a `multiplayer`{.docutils .literal} property, which is a
reference to the `MultiplayerAPI`{.docutils .literal} instance
configured for it by the scene tree. Initially, every node is configured
with the same default `MultiplayerAPI`{.docutils .literal} object.

It is possible to create a new `MultiplayerAPI`{.docutils .literal}
object and assign it to a `NodePath`{.docutils .literal} in the scene
tree, which will override `multiplayer`{.docutils .literal} for the node
at that path and all of its descendants. This allows sibling nodes to be
configured with different peers, which makes it possible to run a server
and a client simultaneously in one instance of Godot.

To initialize networking, a `MultiplayerPeer`{.docutils .literal} object
must be created, initialized as a server or client, and passed to the
`MultiplayerAPI`{.docutils .literal}.

To terminate networking:

::: {.admonition .warning}
Warning

When exporting to Android, make sure to enable the `INTERNET`{.docutils
.literal} permission in the Android export preset before exporting the
project or using one-click deploy. Otherwise, network communication of
any kind will be blocked by Android.
:::
::::

::: {#managing-connections .section}
# Managing connections

Every peer is assigned a unique ID. The server\'s ID is always 1, and
clients are assigned a random positive integer.

Responding to connections or disconnections is possible by connecting to
`MultiplayerAPI`{.docutils .literal}\'s signals:

- `peer_connected(id: int)`{.docutils .literal} This signal is emitted
  with the newly connected peer\'s ID on each other peer, and on the new
  peer multiple times, once with each other peer\'s ID.
- `peer_disconnected(id: int)`{.docutils .literal} This signal is
  emitted on every remaining peer when one disconnects.

The rest are only emitted on clients:

- `connected_to_server()`{.docutils .literal}
- `connection_failed()`{.docutils .literal}
- `server_disconnected()`{.docutils .literal}

To get the unique ID of the associated peer:

To check whether the peer is server or client:
:::

:::: {#remote-procedure-calls .section}
[]{#doc-high-level-multiplayer-rpcs}

# Remote procedure calls

Remote procedure calls, or RPCs, are functions that can be called on
other peers. To create one, use the `@rpc`{.docutils .literal}
annotation before a function definition. To call an RPC, use
`Callable`{.docutils .literal}\'s method `rpc()`{.docutils .literal} to
call in every peer, or `rpc_id()`{.docutils .literal} to call in a
specific peer.

RPCs will not serialize objects or callables.

For a remote call to be successful, the sending and receiving node need
to have the same `NodePath`{.docutils .literal}, which means they must
have the same name. When using `add_child()`{.docutils .literal} for
nodes which are expected to use RPCs, set the argument
`force_readable_name`{.docutils .literal} to `true`{.docutils .literal}.

::: {.admonition .warning}
Warning

If a function is annotated with `@rpc`{.docutils .literal} on the client
script (resp. server script), then this function must also be declared
on the server script (resp. client script). Both RPCs must have the same
signature which is evaluated with a checksum of **all RPCs**. All RPCs
in a script are checked at once, and all RPCs must be declared on both
the client scripts and the server scripts, **even functions that are
currently not in use**.

The signature of the RPC includes the `@rpc()`{.docutils .literal}
declaration, the function, return type, **and** the NodePath. If an RPC
resides in a script attached to `/root/Main/Node1`{.docutils .literal},
then it must reside in precisely the same path and node on both the
client script and the server script. Function arguments are not checked
for matching between the server and client code (example:
`func `{.docutils .literal}[`sendstuff():`{.docutils .literal}](.pre)
and `func sendstuff(arg1, arg2):`{.docutils .literal} **will pass**
signature matching).

If these conditions are not met (if all RPCs do not pass signature
matching), the script may print an error or cause unwanted behavior. The
error message may be unrelated to the RPC function you are currently
building and testing.

See further explanation and troubleshooting on [this
post](https://github.com/godotengine/godot/issues/57869#issuecomment-1034215138){.reference
.external}.
:::

The annotation can take a number of arguments, which have default
values. `@rpc`{.docutils .literal} is equivalent to:

The parameters and their functions are as follows:

`mode`{.docutils .literal}:

- `"authority"`{.docutils .literal}: Only the multiplayer authority can
  call remotely. The authority is the server by default, but can be
  changed per-node using :ref:\`Node.set_multiplayer_authority
  \<class_Node_method_set_multiplayer_authority\>\`.
- `"any_peer"`{.docutils .literal}: Clients are allowed to call
  remotely. Useful for transferring user input.

`sync`{.docutils .literal}:

- `"call_remote"`{.docutils .literal}: The function will not be called
  on the local peer.
- `"call_local"`{.docutils .literal}: The function can be called on the
  local peer. Useful when the server is also a player.

`transfer_mode`{.docutils .literal}:

- `"unreliable"`{.docutils .literal} Packets are not acknowledged, can
  be lost, and can arrive at any order.
- `"unreliable_ordered"`{.docutils .literal} Packets are received in the
  order they were sent in. This is achieved by ignoring packets that
  arrive later if another that was sent after them has already been
  received. Can cause packet loss if used incorrectly.
- `"reliable"`{.docutils .literal} Resend attempts are sent until
  packets are acknowledged, and their order is preserved. Has a
  significant performance penalty.

`transfer_channel`{.docutils .literal} is the channel index.

The first 3 can be passed in any order, but `transfer_channel`{.docutils
.literal} must always be last.

The function `multiplayer.get_remote_sender_id()`{.docutils .literal}
can be used to get the unique id of an rpc sender, when used within the
function called by rpc.
::::

::: {#channels .section}
# Channels

Modern networking protocols support channels, which are separate
connections within the connection. This allows for multiple streams of
packets that do not interfere with each other.

For example, game chat related messages and some of the core gameplay
messages should all be sent reliably, but a gameplay message should not
wait for a chat message to be acknowledged. This can be achieved by
using different channels.

Channels are also useful when used with the unreliable ordered transfer
mode. Sending packets of variable size with this transfer mode can cause
packet loss, since packets which are slower to arrive are ignored.
Separating them into multiple streams of homogeneous packets by using
channels allows ordered transfer with little packet loss, and without
the latency penalty caused by reliable mode.

The default channel with index 0 is actually three different channels -
one for each transfer mode.
:::

::: {#example-lobby-implementation .section}
# Example lobby implementation

This is an example lobby that can handle peers joining and leaving,
notify UI scenes through signals, and start the game after all clients
have loaded the game scene.

The game scene\'s root node should be named Game. In the script attached
to it:
:::

:::: {#exporting-for-dedicated-servers .section}
# Exporting for dedicated servers

Once you\'ve made a multiplayer game, you may want to export it to run
it on a dedicated server with no GPU available. See
:ref:\`doc_exporting_for_dedicated_servers\` for more information.

::: {.admonition .note}
Note

The code samples on this page aren\'t designed to run on a dedicated
server. You\'ll have to modify them so the server isn\'t considered to
be a player. You\'ll also have to modify the game starting mechanism so
that the first player who joins can start the game.
:::
::::
::::::::::::::::::
