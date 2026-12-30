# Conformance

Written against A2A **v1.0.1** (`3303592588e388e62e0f69f701af531d2f4e3991`). On the wire that is
version `1.0`.

## Results

The A2A project's kit, [a2a-tck](https://github.com/a2aproject/a2a-tck) at `5e6f37c`, against an agent
built with this package and `a2a_http`. JSON-RPC and HTTP+JSON, all requirement levels.

| Agent | Passed | Failed | Skipped |
|---|---|---|---|
| Everything on | 174 | 0 | 89 |
| No streaming, push notifications or extended card | 134 | 0 | 129 |
| Requires an extension (only the tests about that) | 2 | 0 | 0 |

A skipped test is not a passed one. Most of the skipped tests are for gRPC. The rest need an agent
that has, or lacks, some capability, which is why there are three agents.

The official Python SDK, `a2a-sdk` 1.4.1, also works with it in both directions and over both
bindings: its client with our agent, and our client with its agent.

`tck/run.sh` in [blood-a2a-http](https://github.com/copyleftdev/blood-a2a-http) repeats all of this.

## Left out

- **gRPC.** The protocol asks for at least one of its three bindings. This has the other two.
- **TLS.** The protocol requires HTTPS in production. `a2a_http` speaks plain HTTP: put a proxy in front.
- **Storage.** Tasks live in memory and are gone after a restart.
- **Card signatures other than Ed25519** can't be made or checked.
- **Versions before 1.0** are refused with `VersionNotSupportedError`.
- **Numbers written as strings** in request bodies, which ProtoJSON lets a reader accept.

## Where the specification leaves room

| Question | Here |
|---|---|
| Does a stream end when the agent asks for input? The text says both. | The stream of the message that led there ends. A subscription stays open until the task is over, as the kit expects. |
| Is subscribing a `GET` or a `POST`? The proto file and the text disagree. | Both work. |
| Field names | `camelCase` is written. `snake_case` is also read, since the kit sends it. |
| A task that belongs to someone else | `TaskNotFoundError`, the same as one that doesn't exist. |

## Limits

Chosen, not measured. Change them with `Limits`.

| | |
|---|---|
| Tasks kept | 10,000. When full, the finished task that changed longest ago makes room |
| Webhooks per task | 16 |
| Messages waiting for one task | 16 |
