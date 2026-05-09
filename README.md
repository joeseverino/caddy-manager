# caddy-manager

A shell script for managing a Caddy reverse proxy running in Docker. Add, remove, and list sites from the command line — with automatic TLS snippet detection, port conflict checking, and config backups on every write.

## Requirements

- Bash 4+
- Docker (user must have permission to run `docker exec` without sudo)
- Caddy running as a Docker container with the Caddyfile bind-mounted from the host

## Installation

```bash
# Clone the repo
git clone https://github.com/joeseverino/caddy-manager.git
cd caddy-manager

# Copy and configure
cp caddy-manager.conf.example caddy-manager.conf
vi caddy-manager.conf

# Install system-wide
sudo cp caddy-manager /usr/local/bin/caddy-manager
sudo cp caddy-manager.conf /etc/caddy-manager.conf
```

## Configuration

Copy `caddy-manager.conf.example` to `caddy-manager.conf` and set your values:

```bash
# Path to the Caddyfile on the host
CADDYFILE="/opt/apps/caddy/config/Caddyfile"

# Name of the Caddy Docker container
CADDY_CONTAINER="caddy"

# Name of the Caddyfile snippet to import for wildcard TLS
WILDCARD_SNIPPET="my_wildcard"

# Base domains covered by the wildcard cert
WILDCARD_DOMAINS=("example.com" "example.net")
```

When installed system-wide, the script looks for config at `/etc/caddy-manager.conf`. During local development it looks next to the script first, then falls back to `/etc/caddy-manager.conf`.

Your `caddy-manager.conf` is gitignored — only the example is tracked.

### Wildcard TLS snippet

If your Caddyfile defines a snippet for your wildcard cert, set `WILDCARD_SNIPPET` to its name. Any domain matching `WILDCARD_DOMAINS` will automatically import it when added.

Example snippet in your Caddyfile:

```
(my_wildcard) {
    tls /path/to/fullchain.pem /path/to/privkey.pem
}
```

## Usage

```
caddy-manager <command> [arguments]

Commands:
  list                      Show all configured sites
  add [domain] [upstream]   Add a new reverse proxy site
  remove [domain]           Remove a site
  reload                    Validate and reload Caddy config
```

### list

```bash
caddy-manager list
```

### add

Interactive:
```bash
caddy-manager add
```

Non-interactive:
```bash
caddy-manager add app.example.com mycontainer:3000
```

- Automatically applies the wildcard TLS snippet if the domain matches
- Blocks if the upstream port is already in use
- Backs up the Caddyfile before writing

### remove

Interactive (shows list first):
```bash
caddy-manager remove
```

Direct:
```bash
caddy-manager remove app.example.com
```

- Always prompts for confirmation before removing
- Backs up the Caddyfile before writing

### reload

Validate and reload the running Caddy config without making any changes:

```bash
caddy-manager reload
```

Useful after editing the Caddyfile manually.

## Backups

Before every write operation, the Caddyfile is automatically backed up to `Caddyfile.bak` in the same directory. This is a single rolling backup — each write overwrites the previous one.

## Notes

- The `remove` command works correctly for standard single-level site blocks. Blocks with nested directives (e.g. `header { }` sub-blocks) are not supported.
- The Caddyfile path inside the container is always `/etc/caddy/Caddyfile` — this is Caddy's default and is not configurable in `caddy-manager.conf`.

## License

MIT
