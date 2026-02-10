<!-- Source: https://bettercli.org/design/configuration/, https://bettercli.org/design/debugging/ -->

# Configuration

Your application needs to be _configured_. One way of looking at CLI configuration is to distinguis between _global_ and _local_ configuration. Global configuration is the configuration that is shared across all invocations of your CLI. Local configuration is the configuration that is specific to a single invocation of your CLI.

## Global and local configuration

Global configuration is the configuration that is shared across all invocations of your CLI. Local configuration is the configuration that is specific to a single invocation of your CLI. Both can have many shapes and forms. Often, they may interact with each other, e.g., by overriding each other when configurations overlap.

## Configuration methods

- Arguments and flags
- Environment variables
- Configuration files
- Remote configuration

## Environment

"Environment constants"

### Capitalization

Modern systems allow you to define envvars with any capitalization, but historically, it's safer to expect those flags to be capital.

### Boolean flags

Either explicitly state that envvar being present, bearing any value, is an "On" state. Or if you want to have explicit switches, to modify behavior of your program follow the Robustness principle and accept different values for your boolean switches. Your "On" state could be any of these 1/TRUE/True/ENABLED/… and your "Off" state could be marked by 0/FALSE/False/DISABLED/…

## Configuration files

In ideal case, your configuration file format is easily evolvable and extendable.
It's a good practice to mark a version of your configuration file.

Good formats to explore are JSON, XML or TOML. Or a simple line-by-line configuration.

### Using programming language as configuration

An interesting approach could be to **use a programming language as configuration**. This is a good approach if you want to have a lot of flexibility in your configuration.

This approach might also be a good fit if you operate in a specific programming language ecosystem. E.g., having an npm CLI programs accepting JavaScript `.js` files as configuration.

You can use a programming language to define your configuration and then use that configuration in your application. Candidates for such scripting language, that are also fairly straightforward to embed, are Python, JavaScript, or even Lua.

It's worth noting that there are even programming languages that are designed to be used as configuration languages. These languages are often designed to be easy to read and write, and they often have features that make them well-suited for configuration tasks. Examples of such languages include [Jsonnet](https://jsonnet.org), [HCL](https://github.com/hashicorp/hcl) (HashiCorp Configuration Language) and [JSON5](https://json5.org).

Using such approach puts a lot of expectations on high quality documentation including configuration examples. This also raises a bar on error messages: are you able to pinpoint a syntax error? An invalid use of a language feature? Testing and versioning of these configurations is also suddenly _much more_ complex.

This might make sense for very stable APIs.

## Parsing and security

If your application wants to retrieve anything else than a _String_ from a configuration, be vary of parsing them. Treat them as an unexpected input and be ready to fail safely. Depending on your language, you might get unexpected or unwanted results e.g., when you are expecting a number to be set you might not be expecting `TIMEOUT=1000.00`, `TIMEOUT=1_000`, `TIMEOUT=-1000`, or `TIMEOUT=1e3`. Similar applies to validating file paths, URLs and similar.

---

# Debugging

Gaining visibility into CLI failures and errors is an important task both for CLI developers and its users. CLI authors want to get visibility into common issues and regressions - for this you want to look into enabling debugging information combined with [Usage Analytics](https://bettercli.org/design/collecting-analytics/). While users, in case they encounter an error, probably want to accomplish a task and want to understand what went wrong.

## Local debug output

First and the most common step is providing a common flags like `-d`/`--debug`, `-v`/`--verbose`, `DEBUG` environment variable or similar debugging options. These flags should be implemented as global options, meaning they could be used in any command and in any combination.

Using one of these should print extra information about CLI's execution steps. These logs should be printed to `stderr` and not to `stdout`.

### Saving local debug output to a file

There is a pattern of saving a debug output to a file. This file could be generated on every CLI execution that end with an error (see errors and exit codes). This creates a good experience for anyone experimenting a failure after a long-running command or an intermitten failure that's hard to replicate. There are a few gotchas:

- Handling secrets - log files could contain secrets, [https://nodejs.org/api/report.html](https://nodejs.org/api/report.html) saving them to disk without user's knowledge might be dangerous. At the same time, finding a way to remove all secrets from a log file is a gargantuan task

Include a timestamp, include what was the original command. Include enough information to be able to reconstruct what led to the failure.

```bash
$ multipush do
Error!
Log saved to /tmp/sdadsa/tadsads/asdasd-timestamp.log
```

Don't save this log file to a current directory `CWD`[^1] - there are a few reasons this is a dangerous and frustrating practice.

1. **Unexpectedly** creating a new files could cause issues for users. For example it _breaks_ `git` commands by introducing an unstaged file. It could break automations or scripts like linters expecting a specific number of files or their structure in a folder.
2. This file might contain sensitive information and could be accidentally committed, created in a shared directory on a server or included in a backup.

[^1]: Unless instructed with an Option
