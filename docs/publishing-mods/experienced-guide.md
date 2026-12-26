# Publish a pak from a Git repository

Start with a public GitHub repository, a tested pak and an up-to-date branch. Use the same process for first releases and updates. For native plugins, follow the [DLL workflow](index.md#choose-a-guide).

## Prepare mod.json

Commit `mod.json` at the repository root. Use the [generator](mod-json-generator.md) or start with this example for a standalone map:

```json
{
  "name": "Practice Yard",
  "description": "A small practice map.",
  "authors": ["Your name"],
  "mod_dependencies": [],
  "plugin_dependencies": []
}
```

- `mod_dependencies` lists pak dependencies. Use `[]` if none. `dependencies` is the legacy alias.
- `plugin_dependencies` lists native DLL dependencies. Players must explicitly enable the required plugins. List only code your mod needs.
- Each dependency takes a full GitHub `repo_url` and a `version` matching a registered release. See [accepted requirements and validation](https://github.com/Chiv2-Community/zero-infra-mod-registry/blob/main/docs/mod/README.md#dependencies-and-backward-compatibility).
- Optional `version` must match the release tag with its leading `v` removed: `1.2.3` for tag `v1.2.3`. Omit it to infer the version at registration.
- Use `icon_url` for an icon and `image_urls` for screenshots. The registry supplies the repository URL and scans the pak for maps and blueprints.

Register dependencies first. Run a [metadata check](https://github.com/Chiv2-Community/zero-infra-mod-registry/blob/main/docs/mod/README.md#metadata-workflow) before publishing. It checks the schema and dependencies. Registration also compares the version with the release tag.

## Tag and publish

Review the changes and commit them on the branch you intend to release. For example, with an upstream branch already configured:

```bash
git add mod.json
git diff --cached
git commit -m "Describe Practice Yard for the registry"
git push
git tag v1.2.3
git push origin refs/tags/v1.2.3
```

Choose a fresh tag for each release. On GitHub, create a release from that tag, include usage notes, attach **exactly one** asset ending in lowercase `.pak` and publish. For a pending registration, a `mod.json` release asset overrides the tagged file.

## Request registration

Use [Add Release to Registry](https://github.com/Chiv2-Community/C2ModRegistry/issues/new?template=add-release-to-registry.md). Keep one fenced JSON block. Substitute your repository and exact release tag:

```json
{
  "action": "add-package-release",
  "repo_url": "https://github.com/Owner/PracticeYard",
  "release_tag": "v1.2.3"
}
```

Alternatively, run [automated publish](https://github.com/Chiv2-Community/zero-infra-mod-registry/blob/main/docs/plugin/release-requests.md) with `kind: mod` after the release is public. The `issue_url` output lets you follow the request.

Check the approval PR linked from the issue. After approval and publication, refresh **Mod Manager** and verify the new version. For a failed request, [fix it and retry on the original issue](newbies-guide.md#troubleshooting).
