---
title: Running a server
description: Serve one store to many agents over gRPC.
---

A goback server lets several agents back up to one store. It keeps the index and runs maintenance on its own schedule.

```sh
goback --storage gcs://my-bucket --index /var/lib/goback/index \
  server --address :6060 --secret-file secret --admin-key-file admin-key \
  --tls-cert cert.pem --tls-key key.pem
```

Agents use the server as their storage:

```sh
export GOBACK_STORAGE=goback://<secret>@backup.example.com:6060
goback --store-key store.key --agent-id laptop --set home commit new ~/
```

Each agent connects with the shared secret and its own `--agent-id`, which defaults to the hostname. Store keys stay on the agents, so names and contents reach the server already encrypted.

| Storage URL | Reaches |
| --- | --- |
| `goback://<secret>@host:port` | a server over TLS; port 443 when left out |
| `goback://host:port?key-file=/etc/goback/secret` | the same, reading the secret from a file |
| `goback://…?ca=ca.pem` | a server whose certificate is signed by the CA in `ca.pem` |
| `goback+insecure://<secret>@127.0.0.1:6060` | a server on this machine run with `--plaintext-behind-proxy --trusted-proxy-hops 0`, without TLS |

| Flag | Does |
| --- | --- |
| `--address` | where it listens: `127.0.0.1:6060` by default, `:6060` for agents on other hosts |
| `--secret`, `--secret-file` | the secret agents present, at least 16 bytes from v1.128.0 |
| `--admin-key`, `--admin-key-file`, `GOBACK_ADMIN_KEY` | the key admin commands present, at least 16 bytes from v1.128.0 |
| `--tls-cert`, `--tls-key` | serve TLS |
| `--plaintext-behind-proxy` | serve without TLS behind a proxy that terminates it |
| `--trusted-proxy-hops` | with `--plaintext-behind-proxy`, how many proxies in front of the server append to `X-Forwarded-For`: 1 by default, 0 when agents connect directly |
| `--retire-interval`, `--compact-interval`, `--gc-interval`, … | how often each maintenance step runs |

All flags: [`goback server`](/reference/cli/goback-server/).

## Upgrading

Upgrade the server and its agents together. From v1.96.0 on, objects travel between them compressed, in the form the store keeps them, so agents and servers from before and after that release can't back up to each other.

From v1.121.0, each commit records the goback version that wrote it, in its metadata under `goback.version`. `goback --json --set home commit list` shows it, such as `v1.121.0`. A build that records no release can show `(devel)` or a pseudo-version, and older commits don't have the key. The first run of a set after an upgrade writes a new commit, even if nothing changed.

Don't use v1.120.0. Every other version refuses the commits it writes, with `proto.Commit carries unknown fields`, and `@latest` skips it. If a store holds commits from v1.120.0, back those sets up again to a new store and index with v1.121.0 or later. Keep the old store until the new one has every snapshot still needed. To restore from it, use a v1.120.0 binary, the only version that reads those commits.

v1.123.0 migrates the index the first time it opens it. The migration rebuilds the objects table so that each row names its archive by a number instead of its name, and on Postgres, lookups by ref move to a hash index. It rewrites every object row, so it takes longer the more objects the index holds, and the database needs room for a second copy of the table while it runs. Nothing can use the index until it finishes. Another process that opens the index meanwhile waits up to five minutes, then fails, so start one process on v1.123.0 first and the others once it runs. Upgrade every process that opens the index together. Don't run a version before v1.123.0 against a migrated index: it opens it without an error, then fails or misreads which archive holds an object.

From v1.123.2, goback refuses to open an index that a newer version migrated. It fails with `migrating the index schema: the database was migrated by a newer build: it holds migration <version>`, where `<version>` is the timestamp of the first migration it doesn't know. Versions before v1.123.2 open such an index without an error.

From v1.124.0, a store's policy can name its own [chunk size](/internals/data-model/#chunk-size). A server whose store names one refuses commits from agents before v1.124.0. They fail with `commit refused: the store cuts chunks of <bytes> bytes, which this agent cannot; upgrade it`. On a store that names none, older agents back up as before.

v1.124.3 and v1.124.4 each migrate the index to add database indexes. Versions from v1.123.2 up to the one before the migration then refuse to open it, as above.

v1.134.0 and v1.135.0 migrate the index again. They rebuild database indexes over the file versions it holds, so they take longer the more versions there are. Older versions from v1.123.2 on then refuse to open it.

Before upgrading a server to v1.128.0, check two settings:

- **Key length.** The server doesn't start with a secret or admin key shorter than 16 bytes. Replace a shorter secret on the server and its agents together.
- **Proxies.** With `--plaintext-behind-proxy`, the server refuses calls that don't come through a proxy. Set `--trusted-proxy-hops 0` if agents connect to it directly, or the number of proxies if there is more than one.

## The admin key

The secret agents present backs up, reads and pins. It can also escrow the store key while the store keeps no copy of it, and change a set's retention to one that keeps at least as much. Everything else takes the admin key: deleting and undeleting commits and sets, unpinning, shortening retention, setting the trash window or the store policy, retiring, collecting, escrowing another copy of the store key, and deleting escrowed copies. So one machine's copy of the secret can't destroy another machine's backups.

Admin commands present the admin key in place of the secret:

```sh
goback --storage goback://<admin key>@backup.example.com:6060 set delete old-laptop
```

Without `--admin-key`, the server refuses these calls. Run them on the server's machine against the store and its index instead. The server won't start with an admin key that equals the secret.

## Limits

The server bounds the memory that agents' requests can take:

| Limit | Past it |
| --- | --- |
| 16 uploads at once | the next one waits for another to end |
| 5 minutes without data on an upload, from v1.127.0 | the upload ends |
| 256 MiB of decompressed objects in one request, from v1.127.0 | the request is refused |
| 1 GiB of decompressed objects across all requests, from v1.127.0 | the next request waits for room |

From v1.127.0, an upload counts toward the 16 only once it sends data, so idle connections can't block other agents.

## Failed keys and health

An address that presents a wrong key ten times is then held to one try every six seconds, and its calls fail before any key is checked. From v1.128.0, all IPv6 addresses in one /64 network count as one address.

Behind a proxy, with `--plaintext-behind-proxy`, the address comes from `X-Forwarded-For`. From v1.128.0, `--trusted-proxy-hops` says which entry, counted from the right: 1 takes the last, which the proxy nearest the server appended, and 2 the one before it. The server refuses a call with fewer entries, with `the call came through fewer than <n> proxies`, and one whose entry isn't an IP address. With 0, it uses the address that connected. Before v1.128.0, it always took the last entry.

The server answers the gRPC health check, `grpc.health.v1.Health`. The service name `liveness` reports whether the process is up. Any other name reports readiness, which fails while the index doesn't answer and once the server starts shutting down.

The server can export metrics and traces of its store, index and calls over OpenTelemetry. See [Telemetry](/self-host/telemetry/).
