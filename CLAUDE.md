# PolyPlusSandboxed

A fork of [Polyfrost/PolyPlus](https://github.com/Polyfrost/PolyPlus), OneClient's companion mod, that works inside [OneLauncherSandboxed](https://github.com/dxxxxy/OneLauncherSandboxed)'s sandbox. Kotlin, built for several Minecraft versions from one source tree with Stonecutter. Outside the sandbox it should behave exactly like upstream.

## Commands

Needs JDK 21 and 25. Use `./gradlew` from Git Bash.

- Build one version: `./gradlew :26.3-fabric:build` (the jar lands in `versions/26.3-fabric/build/libs`)
- The 1.8.9 build: `./gradlew :1.8.9-ornithe:build`
- Versions built: 1.8.9 (Ornithe); 1.21.1, 1.21.11, 26.1, 26.2, 26.3 and 26.4 (Fabric). The list is in `settings.gradle.kts`, their dependencies in `stonecutter.properties.toml`.

CI builds all of them, so a change that compiles on one version can still fail on another.

## Rules

- Small commits, [Conventional Commits](https://www.conventionalcommits.org/en/v1.0.0/).
- Push to `main`. **Never push `feat/unparalleled-security`**, and don't open PRs to Polyfrost: they don't accept fully AI-written ones.
- Keep differences from upstream small: every edit to Polyfrost's code is a merge conflict later.
- Commit with Stonecutter on the version `vcsVersion` names in `settings.gradle.kts`. Switching versions rewrites comments across the sources.

## What the fork changes

All in `src/main`, package `org.polyfrost.polyplus.client`:

- `launcher/OneClient.kt`: the bridge to the launcher. The launcher's Java agent puts `org.polyfrost.oneclient.agent.api.OneClientSandbox` on the boot class path, and it's reached only by reflection, because other launchers don't have it. That API lives in OneLauncherSandboxed, in `packages/oneclient_broker/agent`, so changing it means changing both repos.
- `launcher/AccountSwitch.kt`, `LauncherAccountStore.kt`, `OneLauncherAccounts.kt`: accounts come from the launcher. The game only ever holds a fake token and must not read the launcher's account file.
- `gui/screens/packs/PackFiles.kt`: reveal and trash go through the launcher.

Every one of these needs to fall back to upstream's behaviour when the API is missing.

## How the protection works

The launcher protects the player from malicious mods in two ways, and Poly+ has to work with both. See "How the protection works" in [OneLauncherSandboxed's CLAUDE.md](https://github.com/dxxxxy/OneLauncherSandboxed/blob/main/CLAUDE.md) for the launcher's side.

`OneClient.brokered` and `OneClient.sandboxed` are separate: a game can have either without the other. Check the one that matters.

### Tokens: `OneClient.brokered`

The game only ever holds a random fake token. The launcher's Java agent sends account requests to the launcher, which checks them, swaps in the real token and sends them to Mojang. So Poly+ must never read, refresh or obtain a real token:

- **Listing accounts:** `LauncherAccountStore.load` takes ids and names from the launcher. Each gets the fake token and an expiry in 2999, so Poly+ never tries to refresh it. `save` does nothing.
- **Switching:** `AccountSwitch.apply` asks the launcher first, which may prompt the user, and stops if it's refused. The fake token stays the same; the launcher answers for the new account from then on.
- **Signing in:** `OneLauncherAccounts.beginLogin` brings up the launcher instead of Microsoft's flow, which would put a real token in the game.
- **Removing accounts and adding offline ones:** refused. That's done in the launcher.

Poly+'s own API token is a different thing: the launcher passes it in `POLYPLUS_TOKEN`, and any mod in the game can read it. Poly+'s wardrobe requests use Ktor's own TLS, and the launcher's agent handles those.

### Sandbox: `OneClient.sandboxed`

The game sees only its own instance and can't start programs. Poly+ would otherwise run PowerShell, `osascript` or `gio` to trash resource packs, and the file manager to show them:

- **Reveal** goes through the launcher, then falls back to upstream's way.
- **Trash** goes through the launcher with no fallback, since the programs can't run. It only counts as done once the file is gone.

Anything new that starts a program, or opens a file outside the instance, needs the same treatment.

## Updating and releasing

- **Updating:** `git fetch upstream`, merge `upstream/main` into `main` (don't rebase), push.
- **Releasing** is automatic: after a green build on `main`, `sandboxed-release.yml` publishes `v<mod.version>` if it isn't out yet. Versions are Polyfrost's, so don't bump `mod.version`; fixes made only here wait for Polyfrost's next version.
- A release holds the jars and `builds.json`. OneLauncherSandboxed's bundles read the latest one, so **deleting it or its files breaks installs**.
- The release workflow expects jars named `polyplus-<version>+<mc>.jar`.
