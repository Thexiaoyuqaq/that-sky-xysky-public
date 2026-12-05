# UDP servers

[Docs](../README.md) › UDP servers

XYSky itself only handles HTTP and WebSocket. Real-time gameplay, rooms and player transfers go over UDP and are handled by a separate server.

Three things are involved, so keep them apart:

- **XYSky**: this repo. Accounts, HTTP endpoints and WebSocket.
- **XYSKY UDP**: the UDP room server. One node is one room, up to 8 players in standalone mode.
- **QWD**: the room allocator. It tracks multiple XYSKY UDP nodes and hands out rooms.

There is also **ColorSky UDP**, a separate Rust implementation with a different focus, covered at the end.

## Two deployment modes

### With QWD

Use this for multiple rooms and multiple nodes.

1. A XYSKY UDP node starts, connects to QWD over WebSocket, and registers its public UDP address.
2. When XYSky needs a room, it calls QWD's `/allocate` endpoint.
3. QWD returns the address of an available node.
4. The client connects to that node.

### Without QWD

Run a single XYSKY UDP node. It is the room server, and the room holds up to 8 players. XYSky points the client straight at that UDP address.

For small deployments this is enough, and the setup is simpler.

## Configuring XYSky

In `config/module.yml`:

```yaml
udp:
  uri: "https://thatroom.thatskyproject.cn/allocate"
  fallback: "203.0.113.42:19133"
```

What goes in `udp.uri` depends on QWD:

| Deployment | `udp.uri` |
| --- | --- |
| With QWD | The HTTP(S) `/allocate` URL of QWD |
| Without QWD | The public `IP:port` of the XYSKY UDP node |

`fallback` is the address given to the client when QWD has no room or cannot be reached. Point it at a real node. `127.0.0.1:201` is only for local testing.

## Configuring XYSKY UDP

XYSKY UDP is a separate project:

https://github.com/that-sky-project/that-sky-xysky-udp-team

It is written in Node.js, uses ENet, and targets the Sky 34.5 client protocol. Room management, player transfer (`MoveGame`), room migration and snapshots are implemented fairly completely.

### Install and start

You need Node.js 20+, npm, and a C++ build toolchain. ENet is a native module: on Linux install `build-essential` and Python 3; on Windows install the "Desktop development with C++" workload from Visual Studio Build Tools.

```bash
git clone https://github.com/that-sky-project/that-sky-xysky-udp-team.git
cd that-sky-xysky-udp-team
npm install
npm start
```

### With QWD

The node's `config.yml`:

```yaml
qwd:
  url: "wss://thatroom.thatskyproject.cc"

room:
  public_uri: "203.0.113.42:19133"
```

- `qwd.url`: the QWD WebSocket address, not the `/allocate` HTTP URL.
- `room.public_uri`: the UDP address clients should use. It does not have to be the local bind address; it has to be the address clients can actually reach.

The node connects to QWD and registers itself on startup. Rooms returned by `/allocate` come from these registrations.

### Without QWD

Leave `qwd.url` empty:

```yaml
qwd:
  url: ""

room:
  public_uri: "203.0.113.42:19133"
```

The node no longer connects to QWD and acts as a standalone room server. Point XYSky at the same public address:

```yaml
udp:
  uri: "203.0.113.42:19133"
```

No `/allocate`, no registration.

`room.public_uri` is the easiest field to get wrong. It has to be an address the client can reach:

| Value | Result |
| --- | --- |
| `0.0.0.0:19133` | Client cannot connect |
| `127.0.0.1:19133` | Only reachable on the machine itself |
| `192.168.1.5:19133` | Private address, not reachable from the internet |
| `203.0.113.42:19133` | Correct: public IP plus port |

Behind NAT or on a cloud host, use the public IP, not the local bind address.

## The two addresses that get mixed up

| Setting | Where | What it is |
| --- | --- | --- |
| `udp.uri` | XYSky `config/module.yml` | With QWD: the `/allocate` HTTP URL. Without: a UDP address |
| `qwd.url` | XYSKY UDP `config.yml` | The QWD WebSocket address |
| `room.public_uri` | XYSKY UDP `config.yml` | The public UDP address of this node |

The most common mistake is swapping `udp.uri` and `qwd.url`. One is HTTP, the other is WebSocket.

## Deploying QWD

QWD is also a separate project:

https://github.com/that-sky-project/that-sky-xysky-udp-room-authority

It tracks which UDP nodes are online, how much space each has, and which room a new player should go to.

QWD is also a Node project. Install, build and start it:

```bash
git clone https://github.com/that-sky-project/that-sky-xysky-udp-room-authority.git
cd that-sky-xysky-udp-room-authority
npm install
npm run build
npm start
```

It listens on `1131` by default, and `/allocate` is the allocation endpoint. Room count, timeouts and concurrency limits are in its own `config.yml`; follow that repo's docs.

If QWD's WebSocket goes through a domain, the reverse proxy also has to forward `Upgrade` and `Connection`, same as for XYSky.

## ColorSky UDP

Repository:

https://github.com/that-sky-project/that-sky-colorsky-udp

ColorSky UDP is written in Rust, also uses ENet, and adds CRC32 checksums. It leans toward relay and forwarding and does not parse the full Sky protocol.

It can be used, but compatibility and room behavior may differ from XYSKY UDP. Use XYSKY UDP when you need complete room logic and protocol validation; look at ColorSky UDP if you want a lightweight Rust forwarding layer.

It listens on `0.0.0.0:5413` by default. The listen address and port can be set with CLI flags or `config.toml`.

## Comparison

| | With QWD | Without QWD |
| --- | --- | --- |
| Needs QWD | Yes | No |
| XYSky `udp.uri` | `https://.../allocate` | `IP:port` |
| Node `qwd.url` | `wss://...` | `""` |
| Node `room.public_uri` | Public UDP `IP:port` | Public UDP `IP:port` |
| Rooms | Many nodes, allocated dynamically | One node, one room, up to 8 players |
| Good for | Production, multiple rooms | Testing, small setups |

## Checking node status

A XYSKY UDP node exposes read-only HTTP endpoints:

```text
/health   /rooms   /players   /levels
/move/targets   /move/pending
/metrics
```

`/metrics` is in Prometheus format. These endpoints have no authentication, so keep them on localhost or a private network.

## Troubleshooting

**The client never gets a room**

Check the XYSky log for an `/allocate` response. If there is none, check `udp.uri` and whether QWD is reachable.

**QWD does not show the node**

Check that `qwd.url` is the WebSocket address, and that the node can reach QWD over the network.

**A room is returned but the client cannot connect**

`room.public_uri` is wrong. It has to be an address the client can reach, not a container-internal or loopback address. The firewall also needs to allow the UDP port.
