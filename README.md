**English** | [Русский](docs/README.ru.md)

# Aspia Server in Docker (Router + Relay)

[![CI](../../actions/workflows/ci.yml/badge.svg)](../../actions/workflows/ci.yml) [![Publish](../../actions/workflows/publish.yml/badge.svg)](../../actions/workflows/publish.yml)

This repository builds a Docker image of the server part of [Aspia](https://aspia.org/), an open-source remote desktop system. The image runs the Aspia Router and the Aspia Relay, version 3.10.2.

## What this is, and what it is not

- This is unofficial packaging. The Aspia developers do not publish or support this image.
- Aspia is written by Dmitry Chapyshev. The image installs the official Router and Relay packages and checks their checksums. This project continues the Docker image for Aspia 2.x and builds on other people's work. See [Licence and credits](#licence-and-credits) at the end.
- This is not Aspia documentation. For the Router, the Relay, the Host and the Client, read the documentation on [aspia.org](https://aspia.org/documentation.html).
- The image does not update itself. You choose the version and you update by hand.

## Compatibility with Aspia 2.x

Aspia 3.1 supports Aspia 3.x only. Aspia 3.1 dropped all support of 2.x (see the [Aspia changelog](https://aspia.org/changelog)), so this image does too:

- The Router has no port for Hosts of Aspia 2.x: 8060 and `legacy_port` are gone. The variable `ASPIA_ROUTER_LEGACY_PORT` is ignored with a warning.
- The Router refuses peers older than 3.0.0. Hosts, Consoles and Clients of Aspia 2.x can no longer connect.
- The Relay dropped ChaCha20 and the legacy keys.
- Aspia 3.1 no longer converts 2.x data, so the image refuses to start on it (see [Upgrading from 2.x](#upgrading-from-2x)).
- Clients and Hosts of Aspia 3.0.x still work with a 3.1 Router: the minimum version is 3.0.0. Update Clients and Hosts to the same version as the Router anyway. This holds for a 3.1 Router, not for 3.7 (see [Upgrading to 3.7](#upgrading-to-37)). Android Hosts of 3.0.36 and later refuse Clients that are older than the Host.

Version 3.0.37 is the last that is backward compatible with 2.x. The image `ghcr.io/gleruzh/aspia-server:3.0.37` (and `docker.io/gleruzh/aspia-server:3.0.37`) stays available. If you still have Hosts of Aspia 2.x, stay on 3.0.37 until you have updated them.

## Upgrading to 3.7

Aspia 3.7 replaces the X25519 keys of the Router with ML-KEM-1024 keys. The last upstream version before this change is 3.6.1, and its image is published: the tag `3.6.1` of `ghcr.io/<owner>/aspia-server` and of `gleruzh/aspia-server`.

- Clients older than 3.7 cannot connect to a 3.7 Router, and Relays older than 3.7 cannot connect to it either. A 3.7 Client does not accept a Router older than 3.7 either, so there is no mixed order that works: update the Router, then at once the Clients and the Relays.
- Existing Hosts keep working after the upgrade. A Host of 3.7 or later gets the new key from the Router by itself; an older Host keeps its old key.
- On a new 3.7 installation the Router has no old key, so its Hosts must be 3.7 or later.
- Aspia 3.8 and 3.9 raised no minimum version: Clients, Hosts and Relays of 3.7 still connect to a 3.9 Router. Update them to the version of the Router anyway. A Host older than 3.8 gets no updates from the Router.

Steps:

1. Make a backup of both volumes (see [Backup and restore](#backup-and-restore)).
2. Set the tag of `ASPIA_IMAGE` to `3.10.2` and update as in [Updating](#updating). At the first start the Router writes `host_mlkem.pub` and `relay_mlkem.pub` next to `router.conf`, after it saves a copy of `router.conf`.
3. For Relays on other servers, copy `relay_mlkem.pub` of the Router to each of them (see [Running a Relay on a separate host](#running-a-relay-on-a-separate-host)) and update them to 3.7. The old 64-character key does not work for them. A Relay in the same container needs no change.

To roll back, stop the container, set the tag `3.6.1` (or your old tag) and restore the backup.

## Requirements

- A Linux server with an x86_64 (amd64) processor. There is no ARM image, because Aspia publishes no ARM packages for the server.
- Docker Engine 25.0 or later, with the Docker Compose plugin (the `docker compose` command). Use the [official Docker instructions](https://docs.docker.com/engine/install/).
- A public IP address or a DNS name for the server. The Hosts and the Clients must be able to reach it.
- The ports in the section [Ports](#ports) must be open in your firewall.
- The Aspia Client and the Aspia Host, version 3.0.0 or later (the same version as the Router is best). Download them from the [Aspia releases](https://github.com/dchapyshev/aspia/releases).

The commands below need a user who can use Docker: `sudo`, or the [post-installation steps](https://docs.docker.com/engine/install/linux-postinstall/).

## Quick start

The image is published to the GitHub Container Registry as `ghcr.io/<owner>/aspia-server`. Here `<owner>` is the GitHub account that publishes this repository. It is the account name in the address of the repository: `https://github.com/<owner>/aspia-server-docker`. Replace `<owner>` in all commands below.

1. Create a directory for the server and download two files into it:

    ```shell
    mkdir aspia-server
    cd aspia-server
    curl -fsSLO https://raw.githubusercontent.com/<owner>/aspia-server-docker/main/docker-compose.yml
    curl -fsSL -o .env https://raw.githubusercontent.com/<owner>/aspia-server-docker/main/.env.example
    ```

2. Open the file `.env` in a text editor. The file already contains the line `EXTERNAL_IP=203.0.113.10`. This is only an example address. Replace it with the public address of the server. If you keep it, relayed sessions fail and nothing reports an error. Then set the image. The image must have an exact version tag:

    ```shell
    # .env
    EXTERNAL_IP=203.0.113.10
    ASPIA_IMAGE=ghcr.io/<owner>/aspia-server:3.10.2
    ```

    `EXTERNAL_IP` is the address that the Relay gives to the Clients and the Hosts. It can be an IP address or a DNS name. The value `auto` detects the public IP address at every start: it asks internet services over HTTPS and uses the first public address that one of them reports.

3. Open the ports from the section [Ports](#ports) in the firewall of the server.

4. Optional: limit who can reach the Router. The first start creates the user `admin` with a random password (see [First login](#first-login)), so nobody can log in without it. To keep the port 8062 closed to others anyway, add one of these to `.env` before the first start:

    - Allow Clients only from your own address. Replace the example address:

        ```shell
        # .env
        ASPIA_ROUTER_CLIENT_ALLOWED_IPS=198.51.100.7
        ```

        To allow other addresses later, change the list. To allow all addresses again, remove the line and clear `white_list` in the section `[client]` of `router.conf`: an empty value does not clear the list.

    - Or publish port 8062 only on the server itself, and log in for the first time over an SSH tunnel:

        ```shell
        # .env
        ASPIA_ROUTER_CLIENT_BIND_IP=127.0.0.1
        ```

        On your computer, open the tunnel with `ssh -L 8062:127.0.0.1:8062 <user>@<server>`, and enter `127.0.0.1` as the address of the Router in the Client. After the [First login](#first-login), remove the line from `.env` and run `docker compose up -d`, so that your users can connect.

5. Download the image and start the container:

    ```shell
    docker compose pull
    docker compose up -d
    ```

6. Check that the container is healthy. After a few seconds the status shows `(healthy)`:

    ```shell
    docker compose ps
    ```

To see the log:

```shell
docker compose logs aspia-server
```

The service in `docker-compose.yml` is named `aspia-server`. In `compose.router.yml` it is named `aspia-router`, and in `compose.relay.yml` it is named `aspia-relay`. If you use one of those files, use its name in every command of this document that has a service name.

The terms in this document:

| Term | Meaning |
|---|---|
| Router | The Aspia program that the Hosts and the Clients connect to. It keeps the users and the list of Hosts. |
| Relay | The Aspia program that carries a session when the Client and the Host cannot connect directly. |
| Host | The Aspia program on a computer that you want to control. |
| Client | The Aspia program that you use to connect to a Host and to manage the Router. |
| server | The machine where you run this image. |

The server keeps its data in the directory `data` next to `docker-compose.yml`:

| Directory on the server | Path in the container | Content |
|---|---|---|
| `./data/config` | `/etc/aspia` | Configuration files and keys |
| `./data/database` | `/var/lib/aspia` | The Router database |

Keep this directory. It holds the keys of the Router. If you lose the keys, you must configure every Host again.

## First login

### The public key for Hosts

A Host needs the address of the Router and the public key for Hosts. The key is in the file `host_mlkem.pub` (3136 hexadecimal characters). The log shows only the path of the file. Print the key:

```shell
docker compose exec aspia-server cat /etc/aspia/host_mlkem.pub
```

Do not use the key in `relay_mlkem.pub` for Hosts. That key is only for Relays.

### Connect with the Client and change the password

On the first start the Router creates the user `admin` with a random password. The image saves the password in the file `/etc/aspia/initial-admin-password` (the configuration volume, owner root or PUID, mode 0600) and never prints it to the log. Read it:

```shell
docker compose exec aspia-server cat /etc/aspia/initial-admin-password
```

The file is created only when the configuration is first created, on empty volumes. If you create the container again on existing volumes, the configuration and the password stay the same. The file is a plaintext credential on the configuration volume and ends up in any backup of it: change the password of `admin` and delete the file before you back up the volume.

1. Install the Aspia Client. At its first start the Client asks for a master password. The password is mandatory and cannot be recovered.
2. Add the Router: enter the address of your server (the Router accepts Clients on port 8062), set "Access Level" to "Administrator", and log in as `admin` with the password from the file.
3. Two-factor authentication is mandatory in Aspia 3.x. At the first login the Client asks you to set it up with an authenticator app.
4. Open the users of the Router and change the password of `admin`.
5. Delete the file with the first password:

    ```shell
    docker compose exec aspia-server rm /etc/aspia/initial-admin-password
    ```

The Client documentation describes these steps: [Aspia Client](https://aspia.org/docs/client). Aspia 3.x has no command and no configuration setting for this password. You can change it only in the Client.

### Connect a Host

1. Install the Aspia Host on a computer.
2. In the settings of the Host, open the tab "Router". Enter the address of your server and the public key for Hosts.
3. The Router accepts Hosts of Aspia 3.x on port 8061.

A Host that connects for the first time appears in the Client in the section "Unapproved hosts". You can connect to it there. Approve the Host to store its settings. See [Aspia Host](https://aspia.org/docs/host) and [Aspia Client](https://aspia.org/docs/client).

## Ports

Publish every port with the same number on the server and in the container. The Relay gives its own port number to the Clients and the Hosts, so a different port on the server breaks relayed sessions. `docker-compose.yml` already does this.

| Port | Variable | Service | Purpose | Open to the internet |
|---|---|---|---|---|
| 8061/tcp | `ASPIA_ROUTER_HOST_PORT` | Router | Hosts of Aspia 3.x | Yes |
| 8062/tcp | `ASPIA_ROUTER_CLIENT_PORT` | Router | Clients: the address book and the management of the Router | Yes, or only to the networks of your users. `ASPIA_ROUTER_CLIENT_BIND_IP` publishes it on one address of the server only. |
| 8064/tcp | none | Router | Updates of Hosts of Aspia 3.8 and later | Yes, to the same addresses as 8061. Change the port in `router.conf`, `[update_mirror] port`, and in the published port. |
| 8065/udp | `ASPIA_ROUTER_STUN_PORT` | Router | Built-in STUN server | Yes |
| 8070/tcp | `ASPIA_RELAY_PEER_PORT` | Relay | Clients and Hosts in a relayed session | Yes. On a Relay-only server this is the only port to open. |
| 8063/tcp | none | Router | Relays | No. `docker-compose.yml` does not publish it. Open it only to a Relay on another server (see [Running a Relay on a separate host](#running-a-relay-on-a-separate-host)). |

The port numbers are the defaults. A variable changes the port in the configuration file and the published port.

**Host updates.** Every 24 hours the Router downloads the Host installers of the offered versions from `aspia.org` into `/var/lib/aspia/updates` (several hundred MB; the directory can hold more than one version) and serves them on 8064/tcp, only to a Host that the Router has told to update. A Host that is connected to a Router takes updates only from it, and nothing is installed until an administrator approves a version in the Client (Updates). To stop the download, set `offline=true` in the `[update_mirror]` section of `router.conf`: the Router then serves only what is already in the directory. You can leave `updates` out of a backup.

Docker adds its own firewall rules for published ports. Read [Docker and ufw](https://docs.docker.com/engine/network/packet-filtering-firewalls/#docker-and-ufw) if you use `ufw` on the server.

## Environment variables

Set the variables in the file `.env` next to `docker-compose.yml`. The file `.env.example` lists all of them with comments. The port variables are in the table in [Ports](#ports). The compose files take the published port from the same variable, so the port on the server and the port in the container stay equal. If you edit `ports:` yourself, keep them equal.

After a change, apply it:

```shell
docker compose up -d
```

The rules:

- A variable that is set is written to the configuration file at every start.
- A variable that is not set does not change the configuration file. Your own changes in `router.conf` and `relay.conf` stay.
- An empty value counts as not set. For example, `ASPIA_ROUTER_CLIENT_ALLOWED_IPS=` does not clear an existing list. To clear a list, edit `router.conf`.
- An invalid value stops the start. The container then restarts again and again (status `Restarting`). The log names the variable. Nothing is changed.

| Variable | Default | What it sets |
|---|---|---|
| `EXTERNAL_IP` | none, required | The public address that the Relay gives to the Clients and the Hosts. An IP address, a DNS name of at most 64 characters, or `auto`. With `auto`, the container asks `api.ipify.org`, `ifconfig.me` and `icanhazip.com` over HTTPS, in this order, at every start. It uses the first answer that is a public IP address. It refuses private, loopback, link-local, CGNAT (`100.64.0.0/10`), multicast, documentation, reserved (`240.0.0.0/4`) and broadcast addresses, and IPv4-mapped (`::ffff:0:0/96`) and NAT64 (`64:ff9b::/96`) IPv6 addresses. |
| `ASPIA_RELAY_PUBLIC_ADDRESS` | none | The new name of `EXTERNAL_IP`, with the same effect. If both are set to different values, this one is used. |
| `ASPIA_RELAY_IDLE_TIMEOUT` | `5` | Minutes that the Relay keeps an idle connection. |
| `ASPIA_RELAY_MAX_PEERS` | `100` | The maximum number of Clients and Hosts that the Relay serves at the same time. |
| `ASPIA_ROUTER_STUN_ENABLED` | `1` | `1` turns the built-in STUN server on, `0` turns it off. |
| `ASPIA_ROUTER_CLIENT_ALLOWED_IPS`, `ASPIA_ROUTER_HOST_ALLOWED_IPS` | empty: all addresses | Addresses and subnets that may connect as Clients or as Hosts, separated by commas, for example `203.0.113.0/24`. |
| `ASPIA_ROUTER_RELAY_ALLOWED_IPS` | empty: all addresses | Addresses and subnets that may connect as Relays. With `ASPIA_ROLE=all` the list must contain `127.0.0.1`, because the Relay in the same container connects from that address. |
| `ASPIA_ROLE` | `all` | What the container runs: `all` (Router and Relay), `router` or `relay`. The compose files set it. Set it yourself only for `docker run --env-file` or Podman. See [Running a Relay on a separate host](#running-a-relay-on-a-separate-host). |
| `ASPIA_RELAY_ROUTER_ADDRESS` | none | Only for `ASPIA_ROLE=relay`, and required there: the address of the Router. |
| `ASPIA_RELAY_ROUTER_PORT` | `8063` | Only for `ASPIA_ROLE=relay`: the Router port for Relays. |
| `ASPIA_RELAY_ROUTER_PUBLIC_KEY` | none | Only for `ASPIA_ROLE=relay`, and required there: the content of the file `relay_mlkem.pub` of the Router (3136 hexadecimal characters). Prefer the `_FILE` variable. |
| `ASPIA_RELAY_ROUTER_PUBLIC_KEY_FILE` | none | Only for `ASPIA_ROLE=relay`: the path of a file with that key, instead of the key itself. |
| `PUID`, `PGID` | `0` (root) | Run the Router and the Relay as this user ID and group ID. Recommended, see [Security settings](#security-settings). Set both or neither. The container changes the owner of `./data/config` and `./data/database` at every start. |
| `TZ` | `UTC` | The time zone of the timestamps in the log, for example `Europe/Berlin`. |
| `ASPIA_LOG_LEVEL` | `1` | The minimum log level: `0` TRACE, `1` INFO, `2` WARNING, `3` ERROR, `4` FATAL. |
| `ASPIA_IMAGE` | `aspia-server:3.10.2` | The image that `docker compose` runs. The default is the name of a local build. |
| `ASPIA_ROUTER_CLIENT_BIND_IP` | empty: all addresses | The address of the server on which the compose files publish port 8062, for example `127.0.0.1` for the first login over an SSH tunnel (see [Quick start](#quick-start)). Write an IPv6 address in brackets: `[::1]`. Only the compose files read it. |

Some settings have no variable: the Router port for Relays (`[relay] port` in `router.conf`) and the listen addresses (`listen_interface`). Edit `router.conf` or `relay.conf` for them. The container never overwrites such a change. There is also no variable for the password of `admin` (see [First login](#first-login)). The variable `ASPIA_ROUTER_LEGACY_PORT` is removed: Aspia 3.1 has no port for Hosts of Aspia 2.x, and the Router ignores the variable with a warning.

`ASPIA_ROUTER_CONFIG_FILE`, `ASPIA_ROUTER_DB_FILE` and `ASPIA_RELAY_CONFIG_FILE` are variables of the Aspia programs. The compose files do not pass them to the container, so they have no effect in `.env`. This image does not support them yet. If you set one of them in the container yourself (`docker run` or Podman), the container does not start.

## Security settings

The compose files and the Podman units start the container with few privileges:

- All Linux capabilities are dropped, except six. The list is below.
- No process can gain new privileges. Programs with the setuid bit do not work. The Podman units do not set this (see below).
- The Router and the Relay run without any capability, also as root, and cannot gain new privileges, also under Podman.
- Only the owner can read the configuration, the keys and the database. The two directories have the mode 0700, the files 0600. `host_mlkem.pub` stays 0644: it is the public key that every Host gets. At every start the container corrects the modes of older files that belong to the user it runs as. A start as root without `PUID`/`PGID` leaves the files of another user as they are.
- The files of the image are read-only. The container writes only to its two volumes.
- The container can have at most 128 processes and threads. It uses fewer than 30.

By default the Router and the Relay run as root, without capabilities. We recommend `PUID` and `PGID`, for example with your own user (`id -u`, `id -g`): then they do not run as root at all. Root stays the default, so that an update does not change the owner of the files of an existing installation.

The six capabilities that stay:

- `CHOWN`: give the volumes to `PUID`/`PGID`, and keep the owner of a backup copy.
- `DAC_OVERRIDE`: read and write files of another user, for example in a directory of a user on the server, or from an earlier start with `PUID`/`PGID`. With `PUID`/`PGID` the health check needs it to read the configuration. As root on such files, the Router and the Relay keep this one capability.
- `SETUID`: switch to the user `PUID`.
- `SETGID`: switch to the group `PGID`.
- `KILL`: pass the stop signal to the processes that run as `PUID`/`PGID`.
- `SETPCAP`: start the Router and the Relay without any capability. Without it, they keep the other five when they run as root, and the log shows a warning.

The same settings with `docker run`:

```shell
docker run -d --name aspia-server --restart unless-stopped \
  --cap-drop ALL --cap-add CHOWN --cap-add DAC_OVERRIDE --cap-add SETUID --cap-add SETGID --cap-add KILL --cap-add SETPCAP \
  --security-opt no-new-privileges:true --read-only --pids-limit 128 \
  -e EXTERNAL_IP=203.0.113.10 \
  -p 8061:8061 -p 8062:8062 -p 8064:8064 -p 8065:8065/udp -p 8070:8070 \
  -v "$PWD/data/config:/etc/aspia" -v "$PWD/data/database:/var/lib/aspia" \
  ghcr.io/<owner>/aspia-server:3.10.2
```

The simplest setup needs none of the six capabilities: no `PUID` and `PGID`, and the volumes belong to root. For this setup you can remove the `--cap-add` flags, or `cap_add:` in the compose file.

All default ports are above 1024. A port below 1024 needs the capability `NET_BIND_SERVICE`. Docker needs it only with host networking: add `--cap-add NET_BIND_SERVICE`. Podman always needs it: add `AddCapability=NET_BIND_SERVICE` to the unit.

The Podman units do not set `NoNewPrivileges`. On Ubuntu 24.04 AppArmor then blocks the stop signal, and the container does not stop cleanly. Docker is not affected. The container still starts the Router and the Relay so that they cannot gain new privileges. The measurements are in [docs/dev/UPSTREAM-3.x-NOTES.md](docs/dev/UPSTREAM-3.x-NOTES.md), section 21.

## Updating

The image never updates itself. You update by hand when you decide to.

1. Read the [Aspia changelog](https://aspia.org/changelog).
2. Make a backup (see [Backup and restore](#backup-and-restore)). A new version can convert the database, and an older version may not read it after that. The step from 3.0 to 3.1 does not change the database.
3. In `.env`, replace the version in the tag of `ASPIA_IMAGE` with the new version.
4. Download the image and create the container again, then check the status and the log, as in the [Quick start](#quick-start):

    ```shell
    docker compose pull
    docker compose up -d
    docker compose ps
    ```

To return to the old version, put the old tag into `.env` and run `docker compose up -d`. If the new version has converted the data, restore the backup too. From 3.1 you can return to 3.0.37 this way: the data of 3.1 and 3.0 have the same schema.

Do not run `aspia_router --check-update` or `aspia_router --install-update` in the container. An update that is installed in the container is lost when the container is created again.

### Tags and digests

The tag `3.10.2` moves with every publish: a change to the image (a new Aspia version, a Debian base update, a Debian security fix, a fix) or a manual run. The tag `3.10.2-YYYYMMDD`, for example `3.10.2-20261005`, never moves. Every publish after a change creates one. Short tags such as `3.0` move too. Do not use them on a server. [docs/ci.md](docs/ci.md) has the details and shows how to verify the signature of the image.

For an image that never changes, use its digest. Show the digests of the image that you have downloaded:

```shell
docker image inspect --format '{{range .RepoDigests}}{{println .}}{{end}}' ghcr.io/<owner>/aspia-server:3.10.2
```

If you pulled the image from both registries, the list also has a line that starts with `docker.io`. Use the line that starts with `ghcr.io`. It looks like `ghcr.io/<owner>/aspia-server@sha256:...`. Put it into `.env`:

```shell
# .env
ASPIA_IMAGE=ghcr.io/<owner>/aspia-server@sha256:2ff06f77e1e364bf03245bc5453646a62313a4b4dba0ae086c89446d4558d4a0
```

The digest in this example is only an example. The summary of each publish run on GitHub shows it too.

### Upgrade notes

Changes that can need action on an existing installation. The changes to the files of this repository apply only when you take the new files. Updating only the image tag in `.env` changes none of them.

- October 2026: the image no longer contains `curl`. If your own scripts run `curl` in the container (for example `docker compose exec aspia-server curl ...`), run `curl` on the server instead. `EXTERNAL_IP=auto` asks the same services as before, now with `openssl`, which checks their certificates. It also refuses an answer that is not a public address (private, loopback, link-local, CGNAT, multicast, documentation, reserved, broadcast, IPv4-mapped and NAT64 addresses) and asks the next service. If no service gives a public address, the container stops with an error. Then set `EXTERNAL_IP` to the address. The log shows the detected address and the service that reported it. An `EXTERNAL_IP` that you set to an address is checked as before.

- October 2026, Aspia 3.1: Hosts, Consoles and Clients of Aspia 2.x can no longer connect, and port 8060/tcp is gone. In `docker-compose.yml`, `compose.router.yml` and `podman/aspia-server.container` the commented line of port 8060 is removed; delete it from your own copy too. `ASPIA_ROUTER_LEGACY_PORT` is ignored with a warning. The image refuses to start on 2.x data. If you have 2.x Hosts or 2.x data, read [Compatibility with Aspia 2.x](#compatibility-with-aspia-2x) and [Upgrading from 2.x](#upgrading-from-2x) before you update.

- December 2026, Aspia 3.8: the Router serves Host updates on port 8064/tcp. `docker-compose.yml`, `compose.router.yml` and `podman/aspia-server.container` publish it; add `"8064:8064"` (or `PublishPort=8064:8064/tcp`) to your own copy and open the port in the firewall for your Hosts. Without it a Host that is connected to the Router cannot get updates (see [Ports](#ports)).

- October 2026, Aspia 3.1: a new installation gets a random password for `admin` instead of `admin`. It is in `/etc/aspia/initial-admin-password` (see [First login](#first-login)). An existing installation keeps its users and passwords.

## Upgrading from 2.x

This section is for a server that runs the old image `paprikkafox/aspia-server` (version 2.7.0, usually with the tag `latest`) or any image of Aspia 2.x, with a `docker-compose.yml` and a `data` directory.

Aspia 3.1 no longer converts 2.x data: it does not convert `router.json` and `relay.json`, and it cannot read a 2.7 `router.db3`. This image therefore refuses 2.x data. It exits before it writes anything, with a message that starts with `Found Aspia 2.x data` and points to 3.0.37. Convert the data with the image 3.0.37 first, then move to 3.1.x. The official [migration guide](https://aspia.org/docs/migration) covers the order of the updates, the Console, the address books and two-factor authentication.

1. Make a backup of the old data and the old compose file. Stop the container first, so that the database files are complete. Go to the directory of the old installation and write down `EXTERNAL_IP` from the old `docker-compose.yml`: the old file sets it in the `environment:` list.

    ```shell
    docker compose down
    (umask 077; sudo tar -czf - data docker-compose.yml > aspia-2.x-backup.tar.gz)
    ```

2. Convert the data with the 3.0.37 image. Do not use the current compose file: it no longer publishes 8060 and has lost the 2.x options. Take the files as they were at 3.0.37 (commit `065cc95`): [docker-compose.yml](https://github.com/gleruzh/aspia-server-docker/blob/065cc95/docker-compose.yml) and [.env.example](https://github.com/gleruzh/aspia-server-docker/blob/065cc95/.env.example) (for Podman: [aspia-server.container](https://github.com/gleruzh/aspia-server-docker/blob/065cc95/podman/aspia-server.container) and [aspia-server.env.example](https://github.com/gleruzh/aspia-server-docker/blob/065cc95/podman/aspia-server.env.example)). Set `EXTERNAL_IP` from step 1 and the image with the tag `3.0.37`. Open the ports, then start the container as in the [Quick start](#quick-start):

    ```shell
    curl -fsSLO https://raw.githubusercontent.com/gleruzh/aspia-server-docker/065cc95/docker-compose.yml
    curl -fsSL -o .env https://raw.githubusercontent.com/gleruzh/aspia-server-docker/065cc95/.env.example
    ```

    ```shell
    # .env
    EXTERNAL_IP=203.0.113.10
    ASPIA_IMAGE=ghcr.io/<owner>/aspia-server:3.0.37
    ```

    The 3.0.37 image listens on 8060/tcp for Hosts of Aspia 2.x. In `docker-compose.yml` of that version the line of port 8060 under `ports:` is commented out: uncomment it (`#- "${ASPIA_ROUTER_LEGACY_PORT:-8060}:${ASPIA_ROUTER_LEGACY_PORT:-8060}"`) and keep 8060/tcp open while you need it. Wait until `docker compose ps` shows `(healthy)`. The 2.x Hosts keep working on 8060 during this time.

3. Move the Hosts and the Clients to Aspia 3.x. Hosts of 3.0.0 or later connect on port 8061, and they keep the key of the Router that they have.

4. Stop the container, set the tag of `ASPIA_IMAGE` to `3.10.2` (read [Upgrading to 3.7](#upgrading-to-37) first: Clients and Relays older than 3.7 stop working), remove the line of port 8060 from `ports:` (the file of the current version has none), and start the container on the same volumes:

    ```shell
    docker compose down
    docker compose up -d
    docker compose ps
    ```

What the 3.0.37 image does on the first start:

- The container copies `router.json`, `relay.json` and `router.db3` to files with the suffix `.pre-3.0.37-<time>`, next to the originals.
- Aspia converts `router.json` to `router.conf` and `relay.json` to `relay.conf`. It renames the old files to `router.json.bak` and `relay.json.bak`.
- Aspia upgrades the database `router.db3`. Aspia 2.7.0 may not read it after that.
- The Router keeps its key, so Hosts that use the key from `router.pub` keep working. The container copies `router.pub` to `host.pub` and `relay.pub`, the file names of Aspia 3.x. If you run a Relay on another server, set `ASPIA_ROUTER_RELAY_ALLOWED_IPS` (see [Running a Relay on a separate host](#running-a-relay-on-a-separate-host)).
- Two settings are not carried over: the administrator allow-list (`AdminWhiteList`; Aspia 3.x has no such setting) and the Relay statistics settings.
- These variables take effect only from the second start: `ASPIA_ROUTER_CLIENT_PORT`, `ASPIA_ROUTER_HOST_PORT`, `ASPIA_ROUTER_STUN_PORT` and `ASPIA_ROUTER_STUN_ENABLED`. If you set any of them, run `docker compose restart` after the first start.

To return to 2.7.0, stop the container, restore the backup from step 1 as in [Backup and restore](#backup-and-restore), and start the old version. The backup contains the old `docker-compose.yml`. The data that step 2 has converted do not go back to 2.x.

## Backup and restore

The directory `data` holds everything: the configuration, the keys and the database. Stop the container before the backup, so that the database files are complete.

The files in `data` belong to root (or to `PUID`, if you set it), so `tar` runs with `sudo`. Your own shell creates the archive file, so you own it and can copy it. The archive contains private keys. The command `umask 077` makes it readable only by you:

```shell
docker compose stop
(umask 077; sudo tar -czf - data .env docker-compose.yml > aspia-backup-$(date +%Y%m%d-%H%M%S).tar.gz)
docker compose start
```

If you use `compose.router.yml`, add it to the list of files. On a Relay server the list is `data .env compose.relay.yml`. To restore, use the name of your backup file:

```shell
docker compose down
sudo mv data data.old-$(date +%Y%m%d-%H%M%S)
sudo tar -xzf aspia-backup-20261002-114739.tar.gz
docker compose up -d
```

Store the backup on another machine.

## Running a Relay on a separate host

The same image can run the Router alone (`ASPIA_ROLE=router`) or a Relay alone (`ASPIA_ROLE=relay`). A Relay on another server carries the relayed traffic instead of the Router server. One Router accepts at most five Relays at the same time. Without `ASPIA_ROLE` the default `all` runs the Router and the Relay in one container. The [Ports](#ports) table shows which port each server needs.

### On the Router server

These steps run the Router alone from `compose.router.yml`. To keep the Router and a local Relay in one container, see [Alternative: keep the combined container](#alternative-keep-the-combined-container).

1. Download `compose.router.yml` into the directory of the server. It uses the same `data` directory and the same `.env` as `docker-compose.yml`. The keys stay the same, so the Hosts and the Clients need no change.

    ```shell
    curl -fsSLO https://raw.githubusercontent.com/<owner>/aspia-server-docker/main/compose.router.yml
    ```

2. Stop the combined container. Then make `compose.router.yml` the file that `docker compose` uses in this directory, and start the Router alone:

    ```shell
    docker compose down
    echo 'COMPOSE_FILE=compose.router.yml' >> .env
    docker compose up -d
    ```

    Plain `docker compose` commands now act on `compose.router.yml`. Add this file to your backup.

3. Get the public key for Relays: the file `relay_mlkem.pub` (3136 hexadecimal characters, only root or `PUID` can read it). Save it as `router-relay.pub`, to copy it to each Relay server:

    ```shell
    docker compose exec -T aspia-router cat /etc/aspia/relay_mlkem.pub > router-relay.pub
    ```

4. Allow only your Relays. In `.env`, set the addresses of the Relays as the Router sees them. A Relay behind NAT has the public address of its NAT. Then apply the change:

    ```shell
    # .env
    ASPIA_ROUTER_RELAY_ALLOWED_IPS=203.0.113.20
    ```

    ```shell
    docker compose up -d
    ```

    Without this variable the Router accepts a Relay from any address that can reach port 8063 and has the key from step 3. The log of the Router shows a `WARNING` about this until you set the variable.

5. In the firewall, allow 8063/tcp only from the Relay servers.

### Alternative: keep the combined container

Use this if the Router server should keep its own Relay and also accept Relays from other servers. Keep `docker-compose.yml` and do not download `compose.router.yml`. The service is `aspia-server`. The differences from the steps above:

- Add `"8063:8063"` to the `ports:` list of `docker-compose.yml`.
- Get the public key for Relays as in step 3.
- In step 4 the list must also contain `127.0.0.1`, because the Relay in the same container connects from that address. For example `ASPIA_ROUTER_RELAY_ALLOWED_IPS=127.0.0.1,203.0.113.20`.
- Run `docker compose up -d` to apply the changes.
- Do step 5 as it is.

### On each Relay server

1. Create a directory and download `compose.relay.yml`:

    ```shell
    mkdir aspia-relay
    cd aspia-relay
    curl -fsSLO https://raw.githubusercontent.com/<owner>/aspia-server-docker/main/compose.relay.yml
    ```

2. Create a file `.env` in this directory with these lines. Use the address of your Router, the public address of this Relay server and the public key for Relays that you got on the Router server. `COMPOSE_FILE` makes plain `docker compose` commands act on `compose.relay.yml`:

    ```shell
    # .env
    COMPOSE_FILE=compose.relay.yml
    ASPIA_IMAGE=ghcr.io/<owner>/aspia-server:3.10.2
    EXTERNAL_IP=203.0.113.20
    ASPIA_RELAY_ROUTER_ADDRESS=203.0.113.10
    ASPIA_RELAY_ROUTER_PUBLIC_KEY_FILE=/run/aspia/router-relay.pub
    ```

    Copy `router-relay.pub` from the Router server to this directory and uncomment the `router-relay.pub` line under `volumes:` in `compose.relay.yml`. The key has 3136 characters, so a file is easier than the variable `ASPIA_RELAY_ROUTER_PUBLIC_KEY`. A key of 64 characters is the key of a Router older than 3.7 and does not work.

3. Start the Relay:

    ```shell
    docker compose pull
    docker compose up -d
    ```

    If a required setting is missing, the start fails with a message that names it. The container then restarts again and again.

4. In the firewall, allow 8070/tcp from the Clients and the Hosts.

### Check that the Relay is registered

On the Relay server:

```shell
docker compose ps
docker compose logs aspia-relay | grep 'Connection to the router'
```

The status is `(healthy)` when the Relay listens on 8070 and is connected to the Router. The log shows `Connection to the router is established`.

On the Router server:

```shell
docker compose logs aspia-router | grep -E 'New relay session|Received key pool'
```

The log shows the address of the Relay, for example `New relay session: "203.0.113.20"`.

If the Relay does not connect, it tries again every 15 seconds. Its log shows the reason:

| Message in the Relay log | Cause |
|---|---|
| `ACCESS_DENIED` | Wrong key. Use `relay_mlkem.pub` of the Router, not `host_mlkem.pub`. |
| `SPECIFIED_HOST_NOT_FOUND` | The DNS name of the Router does not resolve. |
| `CONNECTION_REFUSED` | Nothing listens on that address and port. Check that port 8063 is published on the Router server. |
| `SOCKET_TIMEOUT` | A firewall drops the packets. The message comes after 30 seconds. |
| `REMOTE_HOST_CLOSED` | The Router refused the Relay. The message comes immediately after the connection. The address of the Relay is not in `ASPIA_ROUTER_RELAY_ALLOWED_IPS`, or five Relays are already connected. |

A connected Relay can still stay unused. If the Router does not accept the public address of the Relay, only the Router log shows it: `Ignoring key pool with invalid peer endpoint`.

## Podman

To run the server under Podman as a systemd service (Quadlet), read [podman/README.md](podman/README.md).

## Building locally

You can build the image yourself instead of using the published one. The build downloads the Aspia packages from the official releases and checks them against the checksums in `versions.env`.

```shell
git clone https://github.com/<owner>/aspia-server-docker.git
cd aspia-server-docker
cp .env.example .env
```

Set `EXTERNAL_IP` in `.env`, and leave `ASPIA_IMAGE` unset. Then build and start. The image gets the name `aspia-server:3.10.2`:

```shell
docker compose up -d --build
```

To update a local build, run `git pull` and then the same command again. Do not use `--build` when `ASPIA_IMAGE` is set, and check the output of `docker compose pull` for errors: if the pull fails, `docker compose up -d` builds the image locally under the name of the published image.

The tests and the CI are described in [docs/ci.md](docs/ci.md).

## Troubleshooting

| Symptom | What to do |
|---|---|
| The container restarts again and again (status `Restarting`). The log says `ERROR: ASPIA_RELAY_PUBLIC_ADDRESS is not set`. | Set `EXTERNAL_IP` in `.env`. Then run `docker compose up -d`. |
| The container restarts again and again. The log names another variable. | Correct the value of that variable in `.env`. Then run `docker compose up -d`. |
| `docker compose pull` says `no matching manifest for linux/arm64`. | The server has an ARM processor. The image exists only for x86_64. |
| `EXTERNAL_IP=auto` stops the start with an error about the detection. | The server cannot reach the internet services that report its address over HTTPS, or none of them reported a public address. The log names the reason for each service. Set the address by hand. |
| The log shows `sd_login_monitor_new failed` or `Unable to install signal handler for SIGKILL`. | No action needed. These lines are normal in a container. |
| The status is `(unhealthy)`. | Read the log: `docker compose logs aspia-server`. Healthy means that the Router listens on its ports and the Relay is connected to the Router. |
| A Host does not connect. | Check that port 8061/tcp is open. Hosts older than 3.0.0 cannot connect to Aspia 3.1 at all (see [Compatibility with Aspia 2.x](#compatibility-with-aspia-2x)). Check that the Host uses the key from `host_mlkem.pub`, not from `relay_mlkem.pub`. |
| The Client does not connect to the Router. | Check that port 8062/tcp is open. If `ASPIA_ROUTER_CLIENT_ALLOWED_IPS` is set, check that it contains the address of the Client. If `ASPIA_ROUTER_CLIENT_BIND_IP` is set, the port is open only on that address. |
| Sessions work only in the local network, or relayed sessions fail. | Check that port 8070/tcp is open and that `EXTERNAL_IP` is the public address of the server, not the example address. The port on the server must be the same as in the container. |
| A user lost the authenticator app. | Reset the two-factor authentication of that user (see below). |
| You forgot the password of `admin`. | Another administrator can change it in the Client. Aspia 3.x has no command to set a password. On a new installation the first password is in `/etc/aspia/initial-admin-password`, unless you deleted the file. |
| The container exits at once. The log starts with `Found Aspia 2.x data`. | The volumes hold data of Aspia 2.x, which 3.1 cannot read. Follow [Upgrading from 2.x](#upgrading-from-2x). |
| The container exits at once. The log starts with `Found /etc/aspia/router.json next to` or `Found /etc/aspia/relay.json next to`. | `router.json` lies next to a non-empty `router.conf` (or `relay.json` next to a non-empty `relay.conf`): probably a leftover copy of the Aspia 2.x configuration. Move the `.json` file away (out of the configuration volume) and start the container again. |
| The Aspia 2.x Console does not work with the new Router. | The Console is removed in Aspia 3.x, and Aspia 3.1 refuses peers older than 3.0.0. Use the Client of Aspia 3.0.0 or later. |
| The time in the log is wrong. | Set `TZ` in `.env`, for example `TZ=Europe/Berlin`. Then run `docker compose up -d`. |
| `Permission denied` when you read files in `data`. | The files belong to root (or to `PUID`). Use `sudo`. |
| A Relay on another server does not register. | See [Check that the Relay is registered](#check-that-the-relay-is-registered). |

To reset the two-factor authentication of a user, run these commands. Replace `admin` with the user name:

```shell
docker compose exec aspia-server aspia_router --reset-otp admin
docker compose restart
```

## Licence and credits

This repository is licensed under the GNU General Public License v3.0: see [LICENSE](LICENSE). Aspia is licensed under the GNU General Public License v3.0 too.

Thanks to:

- Dmitry Chapyshev ([dchapyshev](https://github.com/dchapyshev)) for Aspia: [dchapyshev/aspia](https://github.com/dchapyshev/aspia).
- Dmitry Fox ([paprikkafox](https://github.com/paprikkafox)) for the original aspia-server Docker image (GPL-3.0). Its Docker Hub image was removed in October 2026. His current project is [paprikkafox/aspia-docker](https://github.com/paprikkafox/aspia-docker).
- [SinitsaDA](https://github.com/SinitsaDA) for [SinitsaDA/aspia-server-docker](https://github.com/SinitsaDA/aspia-server-docker) (GPL-3.0). The 3.x image of this project was ported from its 3.x server image, its handling of the 2.x migration and its health check that opens no connections.

The work on this repository was done with the help of Claude, the AI assistant by Anthropic, used through Claude Code.
