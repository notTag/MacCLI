# macCli

A simple shell script for managing macOS display sleep settings from the terminal.

## Requirements

- macOS
- `sudo` access (required for changing display sleep settings)

## Installation

Clone the repo and make the script executable:

```bash
git clone <repo-url>
cd MacCLI
chmod +x macCli
```

Optionally, move it somewhere on your `$PATH` for global access:

```bash
sudo cp macCli /usr/local/bin/macCli
```

## Usage

```
macCli <minutes|never|now>
```

### Options

| Argument | Description |
|---|---|
| `<minutes>` | Set the display to sleep after N minutes of inactivity (on power adapter) |
| `never` | Disable display sleep on power adapter |
| `now` | Lock the screen immediately |

### Examples

```bash
# Sleep display after 10 minutes
macCli 10

# Never sleep the display while on power adapter
macCli never

# Lock screen immediately
macCli now
```

## Notes

- Display sleep settings apply to **power adapter** only (not battery).
- Changing display sleep (`minutes` or `never`) requires `sudo` and will prompt for your password.
- `now` locks the screen without requiring elevated permissions.
