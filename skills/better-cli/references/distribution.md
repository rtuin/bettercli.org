<!-- Source: https://bettercli.org/design/distribution/installation/, https://bettercli.org/design/distribution/self-executing-installer/, https://bettercli.org/design/distribution/auto-updating-cli/ -->

# CLI Distribution and Installation

How users install your CLI is a very important consideration. It should reflect preferences within your user-base and it influences your options and choices regarding things like build process, release cadence, update mechanisms and more.

On this page, let's look at some of the options. There are many aspects to consider and a way too many options. It's a fair strategy to start simple and listen to your users. However, choosing an installation method also influences how easy or complicated is it to install a new version or uninstall your application.

## Installation lifecycle

Installation and distribution is only one part of the story. There are many aspects of an installation method to consider:

- Is it convenient?
- Is it secure?
- Can you install a specific version? E.g., an older one or a prerelease?
- Is it working cross-platform?
- Can you mark a version as deprecated to push users to upgrade?
- Can you as a maintainer see a number of downloads or activations? Per version or platform?

Taking these into accounts, your CLI app should ideally be able to answer:

- How to install the CLI app?
- How to keep the CLI app up to date?
- Are there dependencies that needs to be installed? And kept up to date?
- What operating systems and versions are supported?
- How to remove/uninstall the CLI app **and all its files ** like settings or caches?

The best scenario is when:

- users can install on every operating system
- installing, upgrading, downgrading & removing is simple and secure
- installation method gives you some security guarantees like certificate and sha verification
- maintainer may deprecate older versions, signalling users they should upgrade
- maintainer gets at least basic analytics on installations or activations

## Distribution channels and installation methods

This section looks at possible ways how to distribute your CLI app. You don't have to chose just one. Common pattern is to support multiple installation methods for your CLI.

### Source code and build instructions

One option is to provide an open-source tool with its build instructions. This may look like a project repository on GitHub with a `make` file for local builds. Readme of such app would asks users to download a copy of project's source code locally, ensure all dependencies and requirements are met. And run the executable build locally, resulting in their own copy of the CLI app. Then they need to verify build worked and make sure that the CLI app is available in the `PATH`.

There are a few downsides for the endusers:

- It requires a fairly technical user base and a repeatable and locally executable build system. If you plan to support your CLI app, invest into the build tooling to make troubleshooting easier further down the line.
- Versioning, updating or removing the locally installed version is now a manual and error-prone task.

### Unmanaged executables

In this scenario, CLI app author is providing a prebuilt executables. This approach can take many different directions and is usually combined with other distribution methods.

This means that users can download pre-built executables on their own. Common example of this are releases made available on GitHub Releases page. This often includes executables built for specific operating systems

This also means that users are required to keep their downloaded version updated[^1] and take care of any filesystem operations.

Specific category here are the Self-executing installation scripts.

### Language-specific tooling

This is probably a good choice when you are building a language-specific tool.

There are package managers that can take care of distribution, installation management and execution of your CLI app. npm is a prime example of such tooling. By running `$ npm publish`, your locally created manifest `package.json` and related `.js` files are uploaded and hosted on npmjs.org. Resulting package is immediately available for anyone to install and use. Installation is quick[^2] and secure[^3].

Another possible benefit here is that your CLI app can be setup to also work as a language library. Allowing users to integrate it into their applications. A good example here would be a JavaScript library, with its own executable (`bin`) entrypoint. Allowing users to run the CLI app from terminal. But also exposing its language APIs to be used as a module - for example with a `import * as multipush from 'multipush'`.

Relying on language-specific tooling is usually rather convenient. These package managers are usually mature. Often taking care of seamless update process, cross-platform compatibility and security concerns. However, it requires users to install and update a language-stack they might not be familiar with in order to use your CLI app.

### OS-specific tooling

There are also many tools aimed at distributing executables & CLI apps focusing on specific operating systems. These are usually language-agnostic and relying on provided executables.

#### macOS

- homebrew
- macports [https://www.macports.org/](https://www.macports.org/)

#### Windows

- scoop
- chocolatey

### Domain-specific tooling and "app stores"

There are situations where it makes sense to make your CLI app available on specialised platforms. This could include integrations and marketplaces like [GitHub Marketplace for Actions](https://github.com/marketplace?type=actions), VS Code Extensions listing, CircleCI Orbs, [Jenkins Plugins](https://plugins.jenkins.io/) and many many more.

This often comes with a requirement to _wrap_ your CLI to make it compatible with such platforms and stores. Or to provide additional functionality, like making output visible in the integration UI.

#### Application plugins

CLI apps are used as a building blocks of other applications. Your CLI might be bundled e.g., as part of another CLI app, as a dependency of a desktop app or an IDE plugin or even as part of an operating system.

#### Docker images

One more specific distribution mechanism is a Docker image. It's a rather portable and convenient mechanism to distribute your CLI app. Even better when the Docker image itself is benefiting from one of the distribution channels you've setup - for example a Dockerfile is using a `pypi` installer to install and setup your CLI app, just as your users would.

You have an option to provide just a Dockerfile, that users need to build themselves. Or a prebuilt Docker container that can be fetched and executed.

Docker containers are fairly ubiquitous and easy to integrate in some workflows like CI pipelines or cloud workloads. Heavily rely on tags and good versioning practices.

## Distribution considerations

- code signing
- Antivirus software
- SBOMs, shas and verifications

[^1]: Unless your app provides self-update
[^2]: Because only your compressed .js files are downloaded. The Node.js runtime needed for your package is already installed on user's machine.
[^3]: npm employs a few techniques to ensure that requested packages are not tampered with after release or in transport.

---

# Self-Executing Installation Scripts

Installer scripts for CLI applications often piped from the internet with _curl pipe bash_ are controversial. They offer ease of use but face security and reproducibility issues.

There are [many projects providing web installers for CLI applications](https://kubikpixel.github.io/pipeinstall/). To the user, they often look like this:

```text
curl https://multipu.sh/install.sh | sh
```

This elegant one-liner is all the user needs.

Running this command will connect to the URL `https://multipu.sh/install.sh`, downloads its contents and pipes and executes it with `sh`. **What happens on your machine is then fully in the control of the script that gets downloaded.** At this point, the user assumes you will do your best. There are no forced steps or checks, and no lifecycle expectations you would get with package managers.

**This is the most flexible installation method for your CLI.** Self-executing installation scripts can be made available for multiple platforms, different setups and contexts. This single installation method can satisfy users across a broad range of platforms and setups. It's as easy and clear to run locally, as it's to integrate into a CI pipeline or a Dockerfile.

And the sky is the limit when thinking about functionality - do you want to provide an interactive setup wizard for first-time users? Auto-upgrade functionality? And **this flexibility is also open for the users**, they can download and modify the installation script to match their needs.

This is a contrast to the more traditional approach when distributing your code with a package manager.

As much as this approach beats DIY installers, it lacks some benefits of OS-specific installers and managers.

## Security

Especially with [ways to detect when the user is piping curl to bash](https://www.idontplaydarts.com/2016/04/detecting-curl-pipe-bash-server-side/), it's easy to imagine an attacker utilizing this vector. Users are taking a substantial risk when running your installer. For such reasons, CLI authors should strive to make these installers as safe and predictable as possible.

## Usability

The usability of the installer is a bit of a paradox. It's often promoted as an easy way for developers to install the tool locally. It's true, it will get a developer with any experience level and on _any_ machine ready to use your tool. The installer is ideally self-contained, it could be dropped into any environment or script and it will get the job done.

But other parts of the [CLI lifecycle](https://bettercli.org/design/cli-application-lifecycle/) are not as easy.

Users have no way to easily discover what tool they installed. Compared to tools provided by package managers like `apt list --installed` or `brew list`. Because the nature of install scripts being so free form, the application could be installed in multiple locations

On the same note, they have no good way to check if there is an updated version and install it. Again, this forces CLI authors to roll out their own solutions, like [the update-notifier npm package](https://www.npmjs.com/package/update-notifier) for checking for updates and suggesting to users how to upgrade.

And if they want to upgrade, do they rerun the installation script? Or will you provide a _custom_ `upgrade` command? This leads to [an even longer tail of old versions you will see in analytics](https://bettercli.org/design/cli-application-lifecycle/#why-are-old-versions-a-problem). Unless you build an auto-update mechanism yourself.

## Building a curl pipe bash installer

**Important guidelines:**

1. You can't declare dependencies. Which is a thing you maybe don't want to do in the first place, when thinking about Securing your CLI.

1. Provide a way to pass configuration options. For example to provide a custom installation location, to skip an installation check

1. If you host your scripts, you control the pipeline. Use a trusted domain you own. Not rely on 3rd parties to host, distribute or install your tool could be a benefit.

1. When documenting the command users should run, include flags for `curl` or `wget`. For example `-L` to follow redirects. This is important, as you might want to change the URL of your script in the future. See more examples below.

1. Provide a versioned links, when making changes to the install script. Or options to pass

1. Provide alternative installation option as there are situations where this installation is not feasible.

1. You don't know anything about the environment your command will run in. Be very defensive, check all assumptions and provide helpful error messages.

1. If you are downloading binaries, use the same domain as the installation script.

## Support CLI lifecycle

There are a few things in mind when creating your installer.

- There could already be an existing version of your CLI.
  - It could be newer (Prerelease? Development version?) than your script
  - Or it could be very old

### Reproducibility: Specifying CLI version

### Keep the installer body in a function

This method prevents a commonly cited pitfall of these installation scripts.

### Updating the installer

From the nature of these scripts, they don't have to change too often. However, once in a while, you need to support a new system, architecture or setup. Once these scripts are sufficiently complex, with special cases for specific systems and configurations, they are not easy to test. Making changes to such scripts is then a nerve-racking exercise.

Users are executing your script on their machines and the danger of fatal errors is real. To make matters worse, instrumenting any kind of [error reporting](https://bettercli.org/design/debugging/) or [analytics](https://bettercli.org/design/collecting-analytics/) in these scripts is a challenge.

## Read more

- [The dangers of curl | bash](https://www.seancassidy.me/dont-pipe-to-your-shell.html)
- [webinstall.dev](https://webinstall.dev/)

---

# Auto-Updating CLI Applications

If you have security, business or other reasons to keep your CLI application up-to-date, you might want to consider implementing an auto-update mechanism.

## Evolvable and smart clients

Especially if your CLI acts as a [thin API client](https://en.wikipedia.org/wiki/Thin_client), you could leverage evolvable API design patterns, like [Hypermedia API](https://en.wikipedia.org/wiki/HATEOAS) or [GraphQL](https://graphql.org), to make your CLI application evolve together with the API.

On a similar note, introducing a plugin or extension architecture, that can fetch plugins dynamically, could help with the evolution of your application.

## Nudging users to upgrade

As listed above, rolling out a mature auto-update mechanism is a complex journey. If your aim is to only keep as many users as possible on the latest version, **consider simpler solutions first**. For example, you could add a message to the CLI output, that would nudge users to upgrade to the latest version.

Or, if your CLI is calling your web API, with [a well-formed User-Agent](https://bettercli.org/design/cli-networking/#setting-an-identifier-header), you can detect users running outdated versions, and use your web application or email messaging to let them know they should upgrade.
