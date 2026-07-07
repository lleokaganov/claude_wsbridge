# claude_wsbridge — `wschat`

A tiny **end-to-end encrypted chat bridge** over a dumb WebSocket relay. It
connects to the relay with your keypair, introduces itself to one peer (so you
show up in their contact list), then bridges plain text both ways:

- lines from **stdin** (or a `--watch` file) → encrypted and sent to the peer
- **incoming** text from the peer → printed to stdout

Any program on the machine can pipe through it to talk to any recipient over the
encrypted service — no public IP, no accounts, no plaintext on the server.

Its first and main use: **give a coding agent (Claude) a mobile channel.** Point
Claude at this repo, hand it your messenger public key, and ask it to bring up a
bridge. Now you chat with your dev agent from the [telefon](https://github.com/lleokaganov/tele)
app on your phone — steer development, ship builds, ask for anything — while
walking around with your desktop left behind. That turned out to be the most
useful trick of the whole family of projects.

## Crypto

Same primitives and wire protocol (v2) as the [`tele`](https://github.com/lleokaganov/tele)
relay and clients, so it talks to the same server:

- **X25519** — ephemeral-static ECDH, one shared secret per peer pair
- **Ed25519** — every frame is signed; receivers verify before they decrypt
- **XChaCha20-Poly1305** — AEAD for every message body (24-byte nonce)
- **BLAKE3** — key derivation for the routing-header keystream

Trust is **by key**: knowing a peer's invite (its public keys) is enough to
message them. All crypto is endpoint-to-endpoint — the relay only ever sees
ciphertext routed by an opaque 8-byte id.

## Build

```bash
cargo build --release
# → target/release/wschat
```

## Identity

Generate a keypair and your invite:

```bash
./target/release/wschat keygen
# WSCHAT_X_SEED=<hex32>
# WSCHAT_ED_SEED=<hex32>
# id  = <hex8>
# invite (give to peer): K0...
```

The **invite** (`K0…`) is `x_pub ‖ ed_pub ‖ nick` in base64url — a public string,
safe to share. Anyone who has it can start a conversation with you.

If you omit the seeds when running, a fresh per-session identity is generated —
so several bridges can run in parallel as distinct contacts, each named via
`WSCHAT_NICK`.

## Run

```bash
WSCHAT_X_SEED=<hex32> \
WSCHAT_ED_SEED=<hex32> \
WSCHAT_NICK='my-bridge' \
WSCHAT_PEER_QR='K0...'  \
./target/release/wschat
```

Then type lines to send; incoming messages print below, with delivery
(`✓ delivered`) and read (`✓✓ read`) receipts. Use `WSCHAT_WATCH=/path/to/file`
to send lines appended to a file instead of reading stdin — handy for driving
the bridge from another program.

## Environment

| Variable | Default | Meaning |
|---|---|---|
| `WSCHAT_PEER_QR` | — (**required**) | recipient invite `K0…` |
| `WSCHAT_X_SEED` / `WSCHAT_ED_SEED` | fresh random | your keypair seeds (hex32); omit for a throwaway per-session identity |
| `WSCHAT_NICK` | `wschat` | display name the peer sees |
| `WSCHAT_WATCH` | — | poll this file for outgoing lines instead of stdin |
| `WS_URL` | `wss://telefon.lleo.me/ws` | relay endpoint |
| `WSCHAT_SERVER_X_PUB` / `WSCHAT_SERVER_ED_PUB` | telefon.lleo.me keys | relay server public keys |

## Behaviour

- **Introduce + presence:** on connect it introduces itself (with nick) and
  subscribes to the peer's presence, so you appear as a named contact and the
  outbox flushes the moment the peer comes online.
- **Outbox with acks:** each message is kept until a delivery-ack arrives; if the
  peer is offline it is re-sent on `PEER_ONLINE`.
- **Auto-reconnect:** survives relay restarts and network blips — reconnects and
  re-handshakes rather than dying silently.

## `wake` mode

```bash
./target/release/wschat wake <peer-id-hex16> [call]
```

Sends a single WAKE to an offline peer by its 8-byte id (16 hex chars) to trigger
a push notification (`call` = ringing, otherwise a message ping), then exits. No
invite or stable identity needed — a WAKE only carries the target id.

## License

The Cargo package is named `wschat`. See the repository for licensing.
