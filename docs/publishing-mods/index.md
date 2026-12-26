# Publish a mod to the launcher

Players find approved releases in **Mod Manager**. Your public GitHub repository hosts the files. [C2ModRegistry](https://github.com/Chiv2-Community/C2ModRegistry#register-a-release) records each approved release so the launcher can find it.

## Choose a guide

- **First time on GitHub:** [Publish a pak in your browser](newbies-guide.md). You'll need a GitHub account and a finished `.pak`. No Git installation required.
- **Already using Git:** [Prepare the metadata, tag a commit and request approval](experienced-guide.md).
- **Need a `mod.json` file:** [Generate one from your mod details](mod-json-generator.md).
- **Publishing a native DLL:** Prepare `plugin.json` using the [plugin guide](https://github.com/Chiv2-Community/zero-infra-mod-registry/blob/main/docs/plugin/README.md) and use [Add DLL Release to Registry](https://github.com/Chiv2-Community/C2ModRegistry/issues/new?template=add-dll-release.md). If the release has multiple DLLs, set `dll_file` to the exact filename.

A release with both a pak and a DLL needs two requests. If the pak depends on the DLL, wait for the DLL to be approved and registered first.

## Publishing a pak

1. Commit `mod.json` at the top level of your repository. It describes your mod and its dependencies.
2. Publish a GitHub release with a version tag such as `v1.0.0`. Attach exactly one `.pak` file to that release.
3. Request approval for **that tag**. Watch the registry issue for a pull request. Each update needs its own release, request and review.

If a request fails, see [troubleshooting](newbies-guide.md#troubleshooting). For help with a specific error, share the public issue link on [Discord](https://discord.gg/chiv2unchained).
