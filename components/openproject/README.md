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

## Integrations

OpenProject can integrate with other MASH components. The playbook gates each integration with a flag defined only in the component's `with/<component>.yml` overlay, so it applies only when that component is in use:

- `mash_playbook_openproject_exim_relay_integration_enabled` — defaults to `exim_relay_enabled`
- `mash_playbook_openproject_authentik_integration_enabled` — defaults to `authentik_enabled`
- `mash_playbook_openproject_nextcloud_integration_enabled` — defaults to `nextcloud_enabled`

Set a flag to `false` in your `vars.yml` file to opt out of an automated overlay while keeping the partner component enabled. The exim-relay integration adds a systemd service dependency and container network; the authentik and nextcloud integrations use the partner's public `https://` hostname and add no network or service dependency. If you use an internal hostname instead, add the partner's network to `openproject_container_additional_networks_custom` manually and, when OpenProject's SSRF protection blocks it, add the internal address or CIDR to `OPENPROJECT_SSRF__PROTECTION__IP__ALLOWLIST` through `openproject_env_additional_vars`.

> [!WARNING]
> Several features require an OpenProject Enterprise add-on: OpenID Connect (OIDC) and SAML authentication, Nextcloud Single Sign-On (SSO) through a common OIDC provider, LDAP group synchronization and SCIM. LDAP authentication itself and Nextcloud's two-way OAuth 2.0 integration work with the Community edition. SCIM is not automated by this playbook.

See the sections below for each integration's setup steps and Enterprise requirements.

> [!NOTE]
> OpenProject applies environment-seeded settings (OIDC providers, LDAP connections and the Enterprise token) only during seeding. Changing the corresponding variables later does not update existing records; edit the settings in the OpenProject Administration UI or re-seed instead. Environment-based OIDC seeding can also override providers configured in the UI, so keep both in sync.

### Email via exim-relay (SMTP)

When both OpenProject and [exim-relay](../exim_relay/README.md) are enabled, the playbook automatically configures OpenProject to send email through the exim-relay container: it points `openproject_smtp_address` at `exim_relay_identifier`, sets port `8025`, derives the SMTP domain from the domain part of `exim_relay_sender_address`, disables STARTTLS and enables SMTP with authentication set to `none`. The wiring adds the exim-relay service to OpenProject's wanted services and connects the OpenProject containers to the exim-relay container network.

Override the authentication if needed with `mash_playbook_openproject_exim_relay_smtp_authentication` (`none`, `plain`, `login` or `cram_md5`), `mash_playbook_openproject_exim_relay_smtp_user_name` and `mash_playbook_openproject_exim_relay_smtp_password`. When exim-relay is not enabled, OpenProject SMTP stays disabled (`openproject_smtp_enabled: false`) and the role renders no SMTP environment variables.

The sender (`From`) address is not an SMTP environment setting. After installation, open **Administration → Emails and notifications** in OpenProject and set the sender address to match `exim_relay_sender_address` (or a per-service address you configure), following the [exim-relay sender-address guidance](../exim_relay/README.md#using-a-per-service-sender-address-optional).

> [!WARNING]
> Without setting an authentication method such as DKIM, SPF, and DMARC for your hostname, emails are most likely to be quarantined as spam at recipient's mail servers. Refer to [the exim-relay role documentation](https://github.com/mother-of-all-self-hosting/ansible-role-exim-relay/blob/main/docs/configuring-exim-relay.md#enable-dkim-support-optional) for details.

### Single sign-on with authentik (OIDC)

When both OpenProject and [authentik](../authentik/README.md) are enabled, the playbook seeds an OIDC provider called `authentik` (display name `Authentik`) with client ID `openproject`, a derived client secret, issuer `https://<authentik_hostname>/application/o/<provider-slug>/` and the authorization, token, userinfo and end-session endpoints under `https://<authentik_hostname>/application/o/`. OIDC is an Enterprise add-on.

The authentik provider and application must be created manually:

1. In authentik, create an OAuth2/OpenID Connect provider with slug `openproject` and client ID `openproject`, and create an application using it. You can override these with `mash_playbook_openproject_authentik_provider_slug` and `openproject_authentik_client_id`, respectively.
2. Set the provider's redirect URI to `https://<openproject_hostname>[:path_prefix]/auth/<slug>/callback`. With the default provider slug `authentik`, this is `https://<openproject_hostname>/auth/authentik/callback`; include the configured path prefix if OpenProject is served under one. Env-seeded providers use the provider key exactly as the slug; the `oidc-` prefix only exists for UI-created providers without a slug. Confirm the exact callback URL shown in OpenProject under **Administration → Authentication → OpenID providers**.
3. Copy the rendered client secret into the authentik provider. By default the playbook derives `openproject_authentik_client_secret` as `(mash_playbook_generic_secret_key + ':openproject.oidc') | hash('sha512') | to_uuid`; after the playbook generates `group_vars/mash_servers/openproject/with/authentik.yml`, copy the rendered value from that file. Alternatively, set `mash_playbook_openproject_authentik_client_secret` in your `vars.yml` file to a value of your choice and enter the same value in authentik.
4. Verify the provider in OpenProject under **Administration → Authentication → OpenID providers** and test signing in. If you change the provider later, re-seed or edit it in the UI because the environment settings apply only during seeding. Group synchronization (`sync_groups`) is configured in the OpenProject UI under **Administration → Authentication → OpenID providers** because it cannot be enabled via nested environment keys.

### Nextcloud integration

The Nextcloud integration is documentation-only: OpenProject has no environment variable that seeds external file storages. The `with/nextcloud.yml` overlay defines the integration flag and `mash_playbook_openproject_nextcloud_url` (computed as `https://<nextcloud_hostname><nextcloud_path_prefix>`), and adds no network or service dependency.

Set up the integration manually:

1. On Nextcloud, install the **OpenProject Integration** app (`integration_openproject`) and the **Team folders** app (`groupfolders`, required for automatically managed folders).
2. In OpenProject, open **Administration → Files → External file storages**, add a Nextcloud storage using the URL from `mash_playbook_openproject_nextcloud_url` and select the authentication mode:
   - Two-way OAuth 2.0 works with the Community edition.
   - Single Sign-On (SSO) through a common OIDC provider requires an Enterprise add-on in OpenProject and an OIDC provider (for example [authentik](../authentik/README.md)) configured in both Nextcloud and OpenProject.
3. Complete the authorization flow in both the Nextcloud and OpenProject UIs as prompted.
4. When using an internal hostname instead of the public URL, add its address or CIDR to `OPENPROJECT_SSRF__PROTECTION__IP__ALLOWLIST` through `openproject_env_additional_vars`; the public URL computed by the overlay needs no allowlist entry.

### LDAP

LDAP authentication is not automated and there is no `with/lldap.yml` overlay. Configure connections manually under **Administration → Authentication → LDAP connections**. LDAP authentication is a Community feature, while LDAP group synchronization is an Enterprise add-on.

For [LLDAP](../lldap/README.md), the playbook's LLDAP variables provide the base DN (`lldap_environment_variables_lldap_ldap_base_dn`) and bind user DN (`lldap_environment_variables_lldap_ldap_user_dn`, for example `uid=<user>,ou=people,<base DN>`). Users are under `ou=people,<base DN>` and groups under `ou=groups,<base DN>`.

Seeding LDAP through `OPENPROJECT_SEED__LDAP` requires a YAML hash of per-connection settings and applies only at seed time, so it is not wired automatically. If you need declaration-based LDAP seeding, set the corresponding `OPENPROJECT_*` values through `openproject_env_additional_vars`.

### SAML

SAML authentication is an Enterprise add-on and is configured UI-only by this playbook: open **Administration → Authentication → SAML providers**. Environment seeding is omitted because PEM certificates are brittle in Docker's `--env-file`.

### Enterprise token

The normal way to install or replace an Enterprise token is **Administration → Enterprise** in OpenProject's UI. To seed a token during the initial installation instead, set `openproject_enterprise_token` in your `vars.yml` file; the role renders `OPENPROJECT_SEED__ENTERPRISE__TOKEN` only when the variable is non-empty. Seeding creates the token only during the first seed and never updates an existing token. The Enterprise token unlocks OIDC, SAML, Nextcloud OIDC SSO, LDAP group synchronization and SCIM.

## Troubleshooting

Refer to [this section](https://github.com/littlecedar/ansible-role-openproject/blob/main/docs/configuring-openproject.md#troubleshooting) on the role's documentation for details.

- Keep `openproject_generic_secret` stable across upgrades and restores: changing it rotates `SECRET_KEY_BASE` and the hocuspocus shared secret, invalidating existing sessions, encrypted data and collaborative editing tokens.
- Do not change `openproject_uid` or `openproject_gid`: the upstream slim image's `app` user has UID/GID `1000`, and the role rejects other values. A host account with UID/GID `1000` owns the mode-0750 data directory.
- Plugin builds run on the target host and require Docker buildx, network access and sufficient RAM and disk. `path` plugins live on the Ansible controller; check the role's troubleshooting section when a build or plugin fails.

## Related services

- [GitLab](../gitlab/README.md) — Complete DevOps platform (Git hosting service, CI/CD, etc.)
- [Redmine](../redmine/README.md) — A flexible project management web application
