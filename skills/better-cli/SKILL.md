---
name: better-cli
description: >-
  Use proactively when building, reviewing, or designing command-line
  applications and tools. Provides CLI application design guidance based on
  bettercli.org covering help pages, exit codes, output formatting, networking,
  configuration, distribution, analytics, security, versioning, and lifecycle
  management.
user-invocable: false
---

> Content adapted from [bettercli.org](https://bettercli.org) by the BetterCLI contributors.
> Licensed under [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/).
> Source: https://github.com/BetterCLI/bettercli.org

## Quick-Reference Rules

### Output and Streams

- Use **stdout** for program output; use **stderr** for errors, warnings, and debug logs
- Debug output (`-d`/`--debug`, `--verbose`, `DEBUG` env var) must go to **stderr**, never stdout
- Consider silence on success — exit 0 may be enough (Unix silence principle)
- Show progress indicators for long tasks, but **not** in non-tty environments
- Do not include progress bars in final output

### Exit Codes

- Exit code **0** for success, **1** for failure — stick to binary success-failure
- Exit with non-zero whenever the CLI could not accomplish its task
- Use good parseable error messages on stderr rather than elaborate exit codes

### Help and Flags

- Support `-h`/`--help` and `--version` flags
- Print help when invoked without arguments (unless the app has a meaningful primary action)
- Print help (or relevant parts) when invoked with missing or invalid options
- Handle typos: show failure, suggest alternatives, describe what they do
- Help text should print to **stdout**, not stderr

### Colors and Formatting

- Respect the `NO_COLOR` environment variable ([no-color.org](https://no-color.org))
- Disable colors and formatting when output is **not a tty** (piped)
- Use a library for heavy formatting — terminal color schemes are unpredictable
- When defining a background color, also define the text color

### Networking

- User-Agent header format: `AppName/Version (OS; Arch)`
- Make the CLI **proxy-aware** — proxies are more common than expected
- Centralize networking into a single shared module

### Configuration and Versioning

- Version everything: your CLI, your config files, your API
- SemVer is the most compatible versioning scheme for distribution channels
- Provide `-d`/`--debug` or `--verbose` or `DEBUG` env var for debug output
- Treat configuration values as unexpected input; fail safely

### Philosophy

- **"The machine belongs to the user, your application is a guest"**
- Start simple and listen to users
- Installation method determines upgrade, downgrade, and uninstall options

## Deep-Dive Topics

For detailed guidance on a specific topic, read the relevant reference file:

- **Help pages, exit codes, messaging, colors and formatting** → [references/output-and-help.md](references/output-and-help.md)
- **Configuration, environment variables, debugging** → [references/configuration.md](references/configuration.md)
- **Proxies, TLS, User-Agent, IPv6, networking architecture** → [references/networking.md](references/networking.md)
- **Installation, distribution channels, self-executing installers, auto-update** → [references/distribution.md](references/distribution.md)
- **Application lifecycle, versioning, upgrading, downgrading, uninstalling** → [references/lifecycle-and-versioning.md](references/lifecycle-and-versioning.md)
- **Collecting analytics, performance measurement** → [references/analytics-and-performance.md](references/analytics-and-performance.md)
- **Security considerations, code signing, SBOM** → [references/security.md](references/security.md)
