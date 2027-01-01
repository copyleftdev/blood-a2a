# blood-a2a

The [Agent2Agent (A2A) protocol](https://a2a-protocol.org), version 1.0, for [Blood](https://blood-lang.org).

This package, `a2a`, is the protocol without any I/O. It needs **no permissions**: it can't open a
socket, read a file or look at the clock. You hand it a request and the time, and it hands back the
answer. [`a2a_http`](https://github.com/copyleftdev/blood-a2a-http) puts it on the network. Start
there if you want to run or call an agent.

Use this package on its own to read and write A2A data, check and sign agent cards, or bring your
own transport.

## Add it

```sh
blood pkg add github:copyleftdev/blood-a2a@v0.1.0 --name=a2a
```

## What's in it

| | |
|---|---|
| Every message of the protocol | `Task`, `Message`, `Part`, `Artifact`, `AgentCard`, … |
| Both text bindings | JSON-RPC and HTTP+JSON, through one `Operation` type |
| `Server` | All 11 operations, streaming, push notifications, versions, extensions, caching of the card |
| `Client` | Writes the requests, reads the answers, puts a stream back together |
| `Book` | The tasks: their order of events, who may see them, limits. In memory |
| Signed agent cards | Canonical JSON (RFC 8785) and Ed25519 |

```blood
let card = a2a.decode<a2a.AgentCard>(text)?
let client = card.connect()?
let sent = client.prepare(.GetTask(a2a.GetTaskRequest { id: "task-1" }))
// Send sent.method, sent.url, sent.headers and sent.body any way you like. Then:
let task = client.read<a2a.Task>(sent, status, body)?
```

## How it was checked

- The A2A project's own conformance tests pass. See [docs/conformance.md](docs/conformance.md) for
  the results, and for what is left out or chosen.
- A simulation plays random users, agents and disconnects against `Book`, and checks after each step
  that streams stay in order and finished tasks stay finished. `blood test --seeds 40` runs more of it.
- A card signed by an independent Rust implementation verifies here.

Blood and its cryptography are young and unaudited. So is this.

## Licence

MIT or Apache-2.0, at your choice.
