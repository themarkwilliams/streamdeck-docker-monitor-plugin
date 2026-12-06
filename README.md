# Docker Monitor for Stream Deck

Watch your Docker containers and the health of the machines running them on your
Elgato Stream Deck, powered by the [Glances](https://github.com/nicolargo/glances)
monitoring server. Works with Glances 5, 4 and 3.

> **This is the plugin's public home: release history, documentation and
> [issue tracking](../../issues).** Install the plugin from the
> [Elgato Marketplace](https://marketplace.elgato.com/product/docker-monitor-ddced3e7-6d70-42f2-9e41-5de3e4260428).

## Features

### Containers

Each container gets a row of live-updating keys. They are all the same
**Container Metrics** action; each key's **Column** setting picks what it shows:

- **Name** - on a background that shows the container's state:
    - Green - running and healthy
    - Orange - paused, restarting or starting
    - Dark orange - running, but failing its health check
    - Red - stopped. Glances lists only running containers by default; to see stopped
      ones, set `all=true` under `[containers]` in the server's glances.conf.

  Press a Name key to open the container's web UI. Its published port is detected
  automatically, and a small arrow on the key shows that a link is available. You can
  set a URL template (e.g. `https://{name}.lan`) or a per-container URL instead, or
  set a container's URL to `none` to turn the link off (for example a reverse proxy
  whose ports don't serve a page).
- **CPU**, **Memory**, **Uptime**, **Status**, **Disk I/O**, **Network** and
  **Image**. Values are colored the way Glances colors them: green OK, blue careful,
  purple warning, red critical. On Glances 5 the colors follow your server's own
  thresholds (set in glances.conf), so the keys match the Glances web UI; older
  servers use 50%, 70% and 90%.
- **History chart** (Glances 5) - turn it on in a CPU key's settings to draw the
  container's last 5 minutes behind the number.

Working with the list:

- **Sort** - press a metric key to sort the list by that column; press again to flip
  the direction. Status puts problem containers first; Image sorts A to Z. Default:
  highest CPU first.
- **Scroll** - page through the containers with the **Scroll Container List** keys
  (▲/▼) or a Stream Deck + dial, wrapping at the ends. Optional auto-scroll moves a
  page every 4 seconds by default. After you scroll by hand, auto-scroll and automatic
  host switching both wait 8 seconds (**Pause after a manual scroll**).
- **Alerts Only** - optionally hide healthy, quiet containers and show only those
  that are stopped, failing their health check, or over your CPU/memory thresholds
  (default 50%).
- **Rows set themselves** - each key works out its list row from where it sits on the
  deck (the plugin's top row shows the first container). To dedicate several keys to
  one container, set their **List row** to the same row number.

### Hosts

- **Host Metrics** - one key showing a metric for the whole machine. Pick one, or let
  the key cycle through several:
  CPU, memory, swap, load average, network, disk I/O, disk usage, temperature, GPU,
  host uptime, process count, top process, IP address, fan speed and CPU wait (iowait,
  and steal on virtual machines).
    - **Glances 5 pages:** **Alerts** (the server's ongoing incidents, colored by the
      worst; press to open the Glances web UI), **Disk latency** (the slowest disk's
      read and write time) and **Memory pressure** (swap in/out per second). A cycle
      skips them on older servers; a key pinned to one says "needs Glances 5".
    - **History chart** (Glances 5): turn it on to draw the last 5 minutes behind CPU,
      memory, swap, load, network, disk I/O and GPU.
- **Switch Host** - monitor any number of Glances servers. Press the key to move to the
  next host; its color shows whether the current host is reachable. Optionally switch
  hosts automatically on an interval (default 20 seconds; a host with no containers to
  show is left twice as fast). Hosts can run different Glances versions.

Works on every Stream Deck model (Stream Deck, MK.2, XL, Mini, Neo and +). Actions are
individual keys you arrange to fit your device, and a ready-made 15-key profile is
included.

## Requirements

- Stream Deck software 6.9 or later, on Windows 10+ or macOS 12+.
- A [Glances](https://nicolargo.github.io/glances/) server with container support,
  version 5, 4 or 3 (REST API v5, v4 or v3), on each machine you want to watch. The
  plugin detects the version when it connects.

## Setting up Glances

The quickest way is Docker Compose. On the machine you want to watch, save this as
`compose.yaml` and run `docker compose up -d`:

```yaml
services:
  glances:
    image: nicolargo/glances:latest-full
    container_name: glances
    restart: unless-stopped
    pid: host
    network_mode: host
    volumes:
      - /var/run/docker.sock:/var/run/docker.sock:ro
    environment:
      - "GLANCES_OPT=-w -B 0.0.0.0"
```

- `-B 0.0.0.0` lets other machines on your network reach Glances. **Glances 5 accepts
  connections only from its own machine without it**, including in Docker.
- The read-only Docker socket lets Glances report container stats; `pid: host` lets it
  see the host's processes and load. The `latest-full` image includes container,
  sensor and GPU support (NVIDIA GPUs also need the NVIDIA container runtime).
- Without Docker: `pip install "glances[web,containers]"`, then run
  `glances -w -B 0.0.0.0`.

Check it by opening `http://SERVER-IP:61208` in a browser: you should see the Glances
dashboard.

**Password (optional).** The plugin supports Glances' HTTP Basic authentication.
- Glances 5: run `glances --set-password`, and put the hash it prints in glances.conf
  under `[outputs]` as `password = ...`. The username is `[outputs] username`
  (default `glances`).
- Glances 4: start Glances with `-w --username` and enter the username and password
  it asks for.

## Setup

1. Install the bundled 15-key profile (offered on install, or press the
   **Install/Open Profile** key), or add **Container Metrics** keys to the rows you
   want and pick each key's column.
1. Open any key's settings → **Glances connection** → add your host(s): label, host or
   IP, port (61208), protocol, and username/password if you set one. Press **Test**:
   it shows the Glances version and how many containers it found.
1. Optionally set a URL template or per-container URLs on a Name key.
1. Add **Scroll Container List**, **Host Metrics** and **Switch Host** keys as you like.

## Troubleshooting

- **"Connection refused"** - Glances isn't listening for other machines. Start it with
  `-B 0.0.0.0` (Glances 5 listens only on its own machine by default), and check that a
  firewall allows port 61208.
- **"Authentication failed"** - check the username and password. The plugin then retries
  once a minute. Glances 5 blocks a computer for a while after 10 failed logins in a
  minute, which also blocks your browser; the plugin waits until the block ends.
- **Keys show "offline"** - press **Test** in the connection settings to see the reason.
- **Stopped containers don't appear** - set `all=true` under `[containers]` in
  glances.conf.
- **Image key shows a dash** - Glances couldn't read image names from Docker. If Glances
  reaches Docker through a socket proxy, allow the proxy's images endpoint (for example
  `IMAGES=1`), then restart Glances.
- **No GPU, temperature or fan values** - Glances only reports what the machine exposes;
  in Docker, use the `latest-full` image (and the NVIDIA runtime for NVIDIA GPUs).

## Reporting issues

Found a bug or have a feature request? Please [open an issue](../../issues/new/choose)
and fill out the relevant template.

Before submitting:

- Check the [existing issues](../../issues) to avoid duplicates.
- Include your Glances version (the **Test** button shows it) and your Stream Deck
  software version.

## Version history

See [CHANGELOG.md](CHANGELOG.md).
