# web-server-installer

Tool to install and configure web servers from scratch using Ansible.

Tested with Debian 13 on OVHCloud VPS and KS3 server.

## Setup

### Requirements

- The server must have a user account with sudo rights. (Ensure the user account has a password as well as the root account.) To configure the passwords you can:
  - Run `sudo passwd {{user}}`
  - Run `sudo su -` then `passwd`
- Add your SSH public key to enable passwordless SSH login for the user account. (`ssh-copy-id -i ~/.ssh/id_rsa {{user}}@{{hostname}}`)
- On localhost, please install the required Ansible mobules `ansible-galaxy collection install -r requirements.yml`

### Configuration

1. Create a `hosts/{{domain}}` directory where `{{domain}}` is the domain name for the server to configure.
2. Copy [hosts.yml.dist](hosts.yml.dist) into `./hosts/{{domain}}/hosts.yml`.
3. Copy [hosts.init.yml.dist](hosts.init.yml.dist) into `hosts/{{domain}}/hosts.init.yml`.
4. For both `hosts.yml` and `hosts.init.yml` files:
    - Define your server IPs in the hosts list.
    - Replace the following variables:
        - `#hostname`: Desired domain name for the server to configure.
        - `#user`: username of the user account.
        - `#ssh_port`: Desired SSH port to use instead of the default 22 port.
        - `#admin_email`: Email address to receive admin notifications.

## Usage

This script is made of the two following parts:

### 1. Init phase

The init phase:
- Changes the SSH port
- Disables SSH password authentication
- Disables SSH root login

Run `ansible-playbook -i hosts/{{domain}}/hosts.init.yml playbook.init.yml` to run this phase.

### 2. Install phase

The install phase:
- Configures hostname (Optional, see [Manage hostname](#Manage-hostname))
- Installs and configures Postfix
- Installs and configures OpenDKIM (Optional, see [Optional DKIM support](#Optional-DKIM-support))
- ~Optionally sets up weekly security updates~ (not tested on Debian 12 and 13)
- Installs and configures fail2ban. Also installs firewalld as firewall. ~~If you experience with host being unreachable after reboot, you can defer firewalld startup by setting `defer_firewalld` to `true`.~~ (Should not be necessary anymore as fail2ban and docker are now started after firewalld.)
- Installs PortSentry to prevent port scanning. PortSentry does not block the IP address of the scanner, but it will log the event to let fail2ban handle the banning.
- Installs Docker and Docker Compose
- Installs Caddy as a reverse proxy
- Installs and configure a monitoring interface
    - cAdvisor is installed to collect Docker containers monitoring data
    - Promotheus is installed to store cAdvisor data
    - Grafana Alloy is installed to collect Docker and journald logs into Loki
    - Grafana is installed as monitoring dashboard with prepopulated items and is exposed through HTTPS using the `status` subdomain (defined in [roles/monitoring/defaults/main.yml](roles/monitoring/defaults/main.yml))
    - Optional DKIM support (see [Optional DKIM support](#Optional-DKIM-support))
- Installs a private Docker registry (optional) (See [Install a private Docker registry](#Install-a-private-Docker-registry))
- Installs WordPress website(s) (optional) (See [Install an additional WordPress website](#install-an-additional-WordPress-website))

This phase connects to the server(s) as the specified user and uses your personal SSH key.

Run `ansible-playbook -i hosts/{{domain}}/hosts.yml playbook.yml` to run this phase.

### Package diagnosis

To check which Debian packages have upgrades available on a server, run:

```sh
ansible-playbook -i hosts/{{domain}}/hosts.yml playbook.diagnose.yml
```

The diagnosis refreshes apt metadata but does not install or remove packages. Terminal output includes each host's OS distribution and version, and prints each available package upgrade with its installed and candidate versions. It writes the complete package inventory for all selected hosts to `package-inventory.csv` in the repository root, plus one `package-inventory-<hostname>.csv` per host.

The diagnosis also lists every Docker container, including stopped containers. It reports the container state, configured image reference/tag and image ID, image creation time, container creation time, and last start time. Docker records image creation metadata rather than a reliable source-build event time; containers that have never started are shown as `never`. The combined Docker inventory is written to `docker-inventory.csv`, with one `docker-inventory-<hostname>.csv` per host. Per-host report filenames use the configured `hostname`, falling back to the system hostname. Each run overwrites the previous reports.

### 3. Post-install phase
- Update DKIM DNS records (if enabled, see [Optional DKIM support](#Optional-DKIM-support))
- Log in to Grafana with `admin/admin` credentials and change the password.
  - Test the SMTP configuration by sending a test email from the `Admin email` contact point.

**You're all set!**

---
## TODO

Ensure fail2ban and portsentry are compatible with Debian 13. (Not tested yet)
- `sudo journalctl -u portsentry -f` to check if portsentry is running properly.
- `sudo fail2ban-regex "systemd-journal" /etc/fail2ban/filter.d/portsentry.conf` to check if fail2ban is properly configured to ban portsentry events.
- `sudo fail2ban-client status` and `sudo fail2ban-client status portsentry` to check the status of fail2ban and the portsentry jail.
- `sudo firewall-cmd --direct --get-all-rules` to check if fail2ban is well synchronized with firewalld and is able to ban IP addresses.

In case of accidental ban, run `sudo fail2ban-client unban YOUR_IP_ADDRESS --jail portsentry` to unban your IP address.

And remember to purge /etc/hosts.deny files if they contain hundreds of IP addresses. You can run `sudo echo "" > /etc/hosts.deny`.

---
**The following operations have not been tested on Debian 12 and 13.**

- Installs OpenVPN (optional)
    - Configures 2 OpenVPN servers with 2FA enabled
        - a first instance is configured on port 1194 using UDP
        - a fallback instance is configured on port 80 using TCP (Enables port-sharing to redirect usual HTTP requests to port 8080)
    - Generates client certificate(s) and downloads the configuration file(s) (See [Install an additional VPN client certificate](#install-an-additional-vpn-client-certificate))
    - Generates QRCode URLs to configure 2FA for each client
- Installs Samba (optional)
    - Configure one or multiple shares
    - Exposes a Samba server into a Docker container with a fixed IP address (172.21.0.4 by default), only reachable from the VPN subnet
- Installs Nextcloud (optional)
    - Creates admin user account
    - Preconfigures SMTP server
    - See below for [additional manual operations](#nextcloud-manual-operations)
- Installs PrestaShop website(s) (optional) (See [Install an additional PrestaShop website](#Install-an-additional-PrestaShop-website))
---

## Manage hostname

The hostname of the server can be managed by defining the `manage_hostname` variable in `hosts.yml`. This setting can conflict if the hostname is set from the cloud provider, so it is disabled by default.

## Optional DKIM support

DKIM support can be enabled by defining the `enable_dkim` variable to `true` in `hosts.yml`.

To ensure deliverability of emails sent to the same domain than the server hostname, enabling DKIM requires a [hubbed_hosts](https://manpages.debian.org/jessie/exim4-config/exim4-config_files.5.en.html#/etc/exim4/hubbed_hosts) file located at `hosts/{{domain}}/hubbed_hosts`. If no mails are sent to the server hostname, you can leave this file empty.

This script creates two separate DKIM configurations:
- The first one uses the `server` selector, and is used for system emails like cron tasks.
- The second one uses the `status` selector, and is used for grafana alerts.

The scripts generate the RSA keys on the server side, and retrieves the details of the DNS records to configure in a `{{selector}}._domainkey.txt` file located in the `hosts/{{domain}}/` directory, where `{{selector}}` corresponds to the respective DKIM selector.

## Auto updates
Auto updates for reverse proxy and monitoring containers can be enabled be defining the `auto_update` variable to `true` in `hosts.yml`.

If auto updates are disabled, these containers can be updated manually by running `ansible-playbook -i hosts/{{domain}}/hosts.yml playbook.yml --tags=caddy --tags=monitoring`.

## Install a private Docker registry

In `hosts.yml`, set the following variables:
- `install_docker_registry` to `true`
- `docker_registry_username`
- `docker_registry_password_hash`

You can generate a bcrypt hash by running `htpasswd -nbBC 10 {{docker_registry_username}} {{docker_registry_password}}`.

Then, run `ansible-playbook -i hosts/{{domain}}/hosts.yml playbook.yml --tags=docker-registry` to deploy the registry.

## Install an additional WordPress website

In `hosts.yml`, add an item in the `wordpress_websites` list, and set:
- `hostname` (The website will be installed in `/var/www/hostname/`)
- `name` (Impacts the composer project name and the db name)
- `db_user`
- `db_password`
- `db_root_password`

Then, run `ansible-playbook -i hosts/{{domain}}/hosts.yml playbook.yml --tags=wordpress` to deploy the new website.

To enable automated backups for a website, place an OpenStack OpenRC file named `openrc-<hostname>.sh` in `hosts/{{domain}}/`, where `<hostname>` matches that website's `hostname` value. The installer copies it to the deployment user's home directory and schedules an encrypted backup upload every Monday at 04:00 server-local time. The OpenStack Swift client is installed for opted-in websites, and backups are uploaded to a Swift container named after the website hostname. Remote backups are retained; only the newest encrypted archive is kept locally. Set `backup_key` for the website in `hosts.yml` to encrypt backups.

Default versions for WordPress and MariaDB can be set in [roles/wordpress/defaults/main.yml](roles/wordpress/defaults/main.yml). Please [verify compatibility](https://make.wordpress.org/hosting/handbook/compatibility/) before upgrading.
WordPress is installed with automatic updates enabled, so the default version is only used for the initial install.

---
**The following features have not been tested with Debian 11, 12, and 13**

## NextCloud manual operations

NextCloud install requires few additional operations to be fully optimized.

Go to /settings/admin/overview, and if it is suggested to run `occ db:add-missing-indices` and `occ db:convert-filecache-bigint` then run:
- `docker-compose exec -u www-data nextcloud php occ db:add-missing-indices`
- `docker-compose exec -u www-data nextcloud php occ db:convert-filecache-bigint`

## Install an additional VPN client certificate

In `hosts.yml`, add an item in the `vpn_client_certificates` list, and set:
- `name`
- `passphrase`

Then, run `ansible-playbook -i hosts/{{domain}}/hosts.yml playbook.yml --tags=openvpn` to create the new certificate.

## Install an additional PrestaShop website

In `hosts.yml`, add an item in the `prestashop_websites` list, and set:
- `hostname` (The website will be installed in `/var/www/hostname/`)
- `name` (Impacts the composer project name and the db name)
- `db_user`
- `db_password`
- `db_root_password`
- `admin_password` (Used to access the back office. The login is the value of `admin_email`)

Then, run `ansible-playbook -i hosts/{{domain}}/hosts.yml playbook.yml --tags=prestashop` to deploy the new website.
