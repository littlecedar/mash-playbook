<!--
SPDX-FileCopyrightText: 2026 Robin Miller

SPDX-License-Identifier: AGPL-3.0-or-later
-->

# LocalAI

The playbook can install and configure [LocalAI](https://localai.io) for you.

LocalAI runs open models — chat, image, speech and video — on your own machines, exposing an
OpenAI-compatible API.

See the project's [documentation](https://localai.io) to learn what LocalAI does and why it
might be useful to you.

For details about configuring the [Ansible role for LocalAI](https://forgejo.littlecedar.net/littlecedar/ansible-role-mash-localai), you can check them via:

- 🌐 [the role's documentation](https://forgejo.littlecedar.net/littlecedar/ansible-role-mash-localai/src/branch/main/docs/configuring-localai.md) online
- 📁 `roles/galaxy/localai/docs/configuring-localai.md` locally, if you have [fetched the Ansible roles](../../docs/installing.md)

## Dependencies

This service requires the following other services:

- [Traefik](traefik.md) reverse-proxy server
- (optional) [Postgres](postgres.md) database — only when `localai_database_type: postgres`
- (optional) [NATS](nats.md) — only for the NATS carrier of distributed mode

## Configuration

To enable this service, add the following configuration to `inventory/host_vars/<host>/vars.yml`
and re-run the [installation](../../docs/installing.md) process:

```yaml
########################################################################
#                                                                      #
# localai                                                              #
#                                                                      #
########################################################################

localai_enabled: true

localai_hostname: localai.example.com

# Put a strong secret below, generated with `pwgen -s 64 1` or in another way.
localai_api_key: 'sk-...'

########################################################################
#                                                                      #
# /localai                                                             #
#                                                                      #
########################################################################
```

`localai_database_type` defaults to `sqlite`, which keeps users, sessions and usage records
inside the container's data volume. Set it to `postgres` (with `postgres_enabled: true`) to
keep that data outside the container; distributed mode requires it. The playbook then creates
the database and its role.

## Distributed mode

The role runs one frontend and one worker per host. Enable it and pick one carrier:

```yaml
localai_distributed_enabled: true

# Carrier: in-process tunnel (no extra service)…
localai_distributed_tunnel_enabled: true

# …or NATS, which the playbook wires for you.
# localai_distributed_nats_enabled: true
# nats_enabled: true
```

Further workers are separate inventory hosts, each with its own `localai_worker_name`.

See the role's [`docs/distributed-mode.md`](https://forgejo.littlecedar.net/littlecedar/ansible-role-mash-localai/src/branch/main/docs/distributed-mode.md) for the rest.

## Agent collections

`localai_collections_vector_engine` defaults to `chromem`, which needs no database. Setting it to
`postgres` requires a PostgreSQL server that ships the extensions the engine installs for itself
(`pg_textsearch`, then `vectorscale`/`vector`), which the playbook's `postgres` component does
not. See the role's [agent collections documentation](https://forgejo.littlecedar.net/littlecedar/ansible-role-mash-localai/src/branch/main/docs/configuring-localai.md#agent-collections).

## Usage

After running the installation command, the service becomes available at the URL specified with
`localai_hostname`. With the configuration above, it is hosted at `https://localai.example.com`.

```sh
curl https://localai.example.com/v1/models
```

The WebUI is served at `/app` on the same host.

## Troubleshooting

Refer to the **Operating** and **Troubleshooting** sections of the role's documentation
[online](https://forgejo.littlecedar.net/littlecedar/ansible-role-mash-localai/src/branch/main/docs/configuring-localai.md)
or in `roles/galaxy/localai/docs/configuring-localai.md`.
