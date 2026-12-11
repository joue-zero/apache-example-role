# apache-example-role

A small Ansible role that installs Apache HTTP Server (`apache2`) on Debian-family hosts and
deploys a single site configuration that restricts access to a list of allowed client IP addresses.

It is a learning/example role: it is intentionally minimal and does not manage vhosts, TLS,
modules or firewalls.

## What it does

The tasks in `tasks/main.yml` run in this order:

1. Install the `apache2` package with `apt` (refreshes the apt cache first).
2. Render `templates/apache.conf.j2` to `/etc/apache2/sites-available/000-default.conf`
   (owner/group `root`, mode `0644`). This overwrites the stock default site.
3. Run `a2ensite 000-default.conf`.
4. Ensure the `apache2` service is started and enabled at boot.

Changes to the config (steps 2 and 3) notify the `Restart Apache` handler, which restarts `apache2`.

The rendered config sets `ServerName` and `DocumentRoot`, and for that directory it denies everything
(`Require all denied`) and then adds one `Require ip <addr>` line per entry in `allowed_ips`.
Clients not in the list receive `403 Forbidden`.

## Requirements

- Ansible with `ansible.builtin` modules (the role uses the fully qualified names; a recent
  ansible-core is assumed. `meta/main.yml` still says `min_ansible_version: 2.1`, which is a template
  leftover and is not accurate).
- Target hosts running Debian or Ubuntu, with privilege escalation (`become: true`), because the role
  installs packages and writes under `/etc/apache2`.

## Role variables

`defaults/main.yml` contains only a comment and defines no variables. All variables are in
`vars/main.yml`:

| Variable | Value in `vars/main.yml` | Purpose |
|---|---|---|
| `apache_document_root` | `/var/www/html` | Used as `DocumentRoot` and as the `<Directory>` path. |
| `apache_server_name` | `mywebsite.local` | Used as `ServerName`. |
| `allowed_ips` | `192.168.1.100`, `192.168.1.101` | List of client IPs granted access via `Require ip`. |

Precedence note: because these live in `vars/` they have higher precedence than inventory, group_vars
and play vars, so setting them there will have no effect. Override them as role parameters (see below),
with `-e` extra vars, or edit `vars/main.yml`. Moving them to `defaults/main.yml` would make them
normally overridable (see Limitations).

Also note that the role does not create `apache_document_root` or deploy any content to it.

## Example playbook

```yaml
- hosts: webservers
  become: true
  roles:
    - role: apache-example-role
      apache_server_name: www.example.com
      apache_document_root: /var/www/html
      allowed_ips:
        - 203.0.113.10
        - 198.51.100.0/24
```

Run it with:

```sh
ansible-playbook -i inventory site.yml
```

`Require ip` accepts single addresses and CIDR ranges.

## Supported platforms

Debian and Ubuntu only (or derivatives with the same Apache layout). This is determined by the tasks:
the `apt` module, package/service name `apache2`, `a2ensite`, and the `/etc/apache2/sites-available/`
path. RHEL-family systems (`httpd`, `/etc/httpd/`) are not supported. `meta/main.yml` does not list
platforms, and no specific releases have been tested or recorded.

## Testing

There is no automated test suite (no Molecule or CI). The `tests/` directory is the stock
`ansible-galaxy init` skeleton: `tests/inventory` targets `localhost` and `tests/test.yml` applies the role.

Be aware that `tests/test.yml` references the role as `roles/apache-deployment-role`, which does not match
this repository's name, so it will not resolve as-is. To smoke-test manually, from a directory that
contains this role as `roles/apache-example-role` (or with `ANSIBLE_ROLES_PATH` set), run against a
throwaway Debian/Ubuntu VM or container:

```sh
ansible-playbook -i tests/inventory tests/test.yml --check --diff   # dry run
ansible-playbook -i tests/inventory tests/test.yml                  # apply
curl -I http://localhost/                                           # expect 403 unless your IP is allowed
```

## Limitations

- Debian/Ubuntu only; no OS detection or graceful failure on other distributions.
- Variables are in `vars/` rather than `defaults/`, so they cannot be overridden from inventory.
- Overwrites `000-default.conf` and enables it; it does not define a `<VirtualHost>`, so it is not suitable
  for hosts serving several sites.
- `a2ensite` is run through `ansible.builtin.command` without a `creates:`/`changed_when:` guard, so the task
  and its handler may report a change on every run (not idempotent in reporting).
- The handler restarts Apache rather than reloading it, causing brief downtime on config changes.
- No config validation (`apachectl configtest`), no TLS, no firewall rules, no content deployment.
- `meta/main.yml` still contains placeholder values (`company`, `license`, empty platforms and tags).
- IP allow-listing sees the direct peer address; behind a reverse proxy or load balancer it will not
  see the real client IP unless `mod_remoteip` is configured separately.

## License

Not specified. `meta/main.yml` contains a placeholder license string; add a `LICENSE` file before reuse.

## Author

Youssef Elnaggar (per `meta/main.yml`).
