# Pi Config

Personal pi extensions.

## Installation

```bash
pi install git:github.com/joshuajbrunner/pi-config
```

## Updating

After pushing changes to the repo:

```bash
pi update git:github.com/joshuajbrunner/pi-config
```

Note: `/reload` only reloads local extensions. For git-installed packages, you must run `pi update`.

## Extensions

| Extension | Description |
|-----------|-------------|
| `pi-cc-patch` | Patches requests for Claude Pro/Max subscription compatibility |

### Commands

| Command | Description |
|---------|-------------|
| `/debug-system-prompts` | View logged system prompts for the current session |
