# Homeserver: Pi-hole + Unbound

Run Pi-hole with Unbound as its upstream DNS resolver using Docker Compose.

## Requirements

- Docker with the Compose plugin
- Available host ports `53`, `80`, and `443`
- Administrator access if Docker requires elevated privileges

## Setup

1. Copy `.env.example` to `.env` in the same directory as `compose.yml`, then
   replace the placeholder with a strong, unique password:

   ```sh
   cp .env.example .env
   ```

   Compose automatically reads `.env` for `${PI_HOLE_SECRET}` in `compose.yml`.
   Keep `.env` private; it is ignored by Git. `.env.example` is only a template,
   not the password file Compose reads.

2. Optionally change `TZ` in `compose.yml` to your timezone.

3. Start the services:

   ```sh
   docker compose up -d
   ```

4. Open `http://localhost/admin/`. Sign in with the password from
   `PI_HOLE_SECRET`.

Check status and logs with:

```sh
docker compose ps
docker compose logs -f
```

## Use Pi-hole

In your router or device DNS settings, set the DNS server to the IP address of
the host running this stack. Keep port `53/UDP` and `53/TCP` open on that host
and restrict access to your trusted network (do not forward these ports from
the internet).

Verify that queries reach Pi-hole and Unbound:

```sh
dig @<host-ip> example.com
```

## Update or stop

```sh
docker compose pull
docker compose up -d
docker compose down
```

Pi-hole configuration and blocklists are stored in `./etc-pihole`.

## Set your blocklists

As a starting point:

- https://github.com/StevenBlack/hosts (README is full of hints)

## If a port is already in use

Find the process listening on ports 53, 80, or 443:

```sh
sudo ss -lntup | grep -E ':(53|80|443)\b'
```

On Ubuntu or Debian, `systemd-resolved` may occupy port 53 on its local stub
address (`127.0.0.53`). If it is the process shown, disable only that stub
listener (not the whole service), then restart it:

```sh
sudo mkdir -p /etc/systemd/resolved.conf.d
printf '[Resolve]\nDNSStubListener=no\n' |
  sudo tee /etc/systemd/resolved.conf.d/10-pihole.conf
sudo ln -sf /run/systemd/resolve/resolv.conf /etc/resolv.conf
sudo systemctl restart systemd-resolved
```

The symlink switches local programs from the stub file to the upstream DNS
servers known to `systemd-resolved`. If another service owns port 53, stop or
reconfigure that service instead. `systemd-resolved` normally does not occupy
ports 80 or 443; check the listener reported above. If it is a web server you
need, change the left-hand host ports in `compose.yml` (for example,
`8080:80` and `8443:443`), then use `http://<host-ip>:8080/admin/`.

## Documentation

- [Pi-hole Docker guide](https://docs.pi-hole.net/docker/)
- [Pi-hole Docker configuration](https://docs.pi-hole.net/docker/configuration/)
- [Unbound configuration guide](https://unbound.docs.nlnetlabs.nl/en/latest/getting-started/configuration.html)
- [systemd-resolved configuration reference](https://www.freedesktop.org/software/systemd/man/latest/resolved.conf.html)
- [Debian systemd-resolved service reference](https://manpages.debian.org/bookworm/systemd-resolved/systemd-resolved.service.8.en.html)

## License

This project is licensed under the [MIT License](LICENSE).