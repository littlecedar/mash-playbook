<!--
SPDX-FileCopyrightText: 2026 Little Cedar Group

SPDX-License-Identifier: AGPL-3.0-or-later
-->

# OpenProject

The playbook can install and configure [OpenProject](https://www.openproject.org/) for you.

OpenProject is a web-based project management and collaboration application. See the project's [documentation](https://www.openproject.org/docs/) to learn what OpenProject does and why it might be useful to you.

For details about configuring the [Ansible role for OpenProject](https://github.com/littlecedar/ansible-role-openproject), you can check them via:

- 🌐 [the role's documentation](https://github.com/littlecedar/ansible-role-openproject/blob/main/docs/configuring-openproject.md) online
- 📁 `roles/galaxy/openproject/docs/configuring-openproject.md` locally, if you have [fetched the Ansible roles](../../docs/installing.md)

## Dependencies

This service requires the following other services:

- [Postgres](../postgres/README.md) database (with the `pg_trgm`, `btree_gist` and `unaccent` extensions)
- [Traefik](../traefik/README.md) reverse-proxy server
- (optional) [Memcached](../memcached/README.md) cache; see [below](#configure-memcached) for details about installation

## Configuration

To enable this service, add the following configuration to your `vars.yml` file and re-run the [installation](../../docs/installing.md) process:

```yaml
########################################################################
#                                                                      #
# openproject                                                          #
#                                                                      #
########################################################################

openproject_enabled: true

openproject_hostname: mash.example.com

openproject_path_prefix: /openproject

########################################################################
#                                                                      #
# /openproject                                                         #
#                                                                      #
########################################################################
```

- **Required secret**: set `openproject_generic_secret` to a stable random string, for example one generated with `pwgen -s 64 1` (use a placeholder in documentation, never a real secret). The role derives `SECRET_KEY_BASE` and the hocuspocus shared secret from it; changing it invalidates existing sessions and encrypted data. It is not derived from `mash_playbook_generic_secret_key`.
- **Database**: automatic when [Postgres](../postgres/README.md) is enabled: the playbook derives `openproject_database_password` from `mash_playbook_generic_secret_key`, points OpenProject at the Postgres socket (`postgres_run_path`, mounted at `/run-postgres`), and injects the `pg_trgm`, `btree_gist` and `unaccent` extensions into the database. Socket mode is the default; to use an external database instead, set `openproject_database_socket_enabled: false` and set `openproject_database_hostname` and `openproject_database_password` in your `vars.yml` file. See [the role's documentation](https://github.com/littlecedar/ansible-role-openproject/blob/main/docs/configuring-openproject.md#configure-the-database) for TCP connection details.
- **Memcached**: OpenProject uses the local file cache store by default. Set `memcached_enabled: true` to use the playbook's [Memcached](../memcached/README.md) component; the playbook enables `openproject_memcached_enabled` and points OpenProject at the Memcached container over TCP. Without Memcached, OpenProject uses the file store.
- **Collaborative editing**: set `openproject_hocuspocus_enabled: true` to enable the companion hocuspocus container. The role renders its systemd unit, env/labels files and `/hocuspocus` Traefik router; the playbook's `systemd_service_manager` starts and restarts the units. No extra playbook variables are needed. See [the role's documentation](https://github.com/littlecedar/ansible-role-openproject/blob/main/docs/configuring-openproject.md#enable-collaborative-editing) for details.
- **Plugins**: declare plugins in `openproject_plugins` (structured `git` entries, `path` entries, or other supported forms). The role builds a derived image on the target host with Docker buildx, which requires network access, RAM and disk on the target host; `path` plugins are read from the Ansible controller. The role fixes `openproject_uid` and `openproject_gid` to `1000:1000`, matching the upstream slim image's `app` user. See [the role's documentation](https://github.com/littlecedar/ansible-role-openproject/blob/main/docs/configuring-openproject.md#install-plugins) for plugin syntax and caveats.

## Usage

After running the installation command, the OpenProject instance becomes available at the URL specified with `openproject_hostname` and `openproject_path_prefix`. With the configuration above, the service is hosted at `https://mash.example.com/openproject`.

Collaborative editing WebSocket traffic uses `/hocuspocus` on the same hostname (`wss://mash.example.com/hocuspocus` when TLS is enabled).

## Troubleshooting

Refer to [this section](https://github.com/littlecedar/ansible-role-openproject/blob/main/docs/configuring-openproject.md#troubleshooting) on the role's documentation for details.

- Keep `openproject_generic_secret` stable across upgrades and restores: changing it rotates `SECRET_KEY_BASE` and the hocuspocus shared secret, invalidating existing sessions, encrypted data and collaborative editing tokens.
- Do not change `openproject_uid` or `openproject_gid`: the upstream slim image's `app` user has UID/GID `1000`, and the role rejects other values. A host account with UID/GID `1000` owns the mode-0750 data directory.
- Plugin builds run on the target host and require Docker buildx, network access and sufficient RAM and disk. `path` plugins live on the Ansible controller; check the role's troubleshooting section when a build or plugin fails.

## Related services

- [GitLab](../gitlab/README.md) — Complete DevOps platform (Git hosting service, CI/CD, etc.)
- [Redmine](../redmine/README.md) — A flexible project management web application
