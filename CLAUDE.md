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

## Updating and releasing

- **Updating:** `git fetch upstream`, merge `upstream/main` into `main` (don't rebase), push.
- **Releasing** is automatic: after a green build on `main`, `sandboxed-release.yml` publishes `v<mod.version>` if it isn't out yet. Versions are Polyfrost's, so don't bump `mod.version`; fixes made only here wait for Polyfrost's next version.
- A release holds the jars and `builds.json`. OneLauncherSandboxed's bundles read the latest one, so **deleting it or its files breaks installs**.
- The release workflow expects jars named `polyplus-<version>+<mc>.jar`.
