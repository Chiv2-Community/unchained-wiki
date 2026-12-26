# Publish your first pak on GitHub

You can do this in a browser. Start with a tested mod file ending in `.pak` and a [GitHub account](https://github.com/signup). This guide uses `PracticeYard.pak` and the version `v1.0.0` as examples.

## 1. Create a home for the mod

1. Sign in and open [New repository](https://github.com/new). A repository is the project page where you'll keep the mod's description and releases.
2. Choose a name, for example `PracticeYard`. Set visibility to **Public** and turn on **Add README** to create a starting branch.
3. Select **Create repository**. Keep the repository open in its own tab. Its address should look like `https://github.com/YOUR-NAME/PracticeYard`.

Everything you upload here is public. Keep passwords, private configuration, game files and material you lack permission to distribute out of the repository.

## 2. Add the mod description

For a mod without dependencies, the file will look like this:

```json
{
  "name": "Practice Yard",
  "description": "A small practice map.",
  "authors": ["Your name"],
  "mod_dependencies": [],
  "plugin_dependencies": []
}
```

1. Open the [mod.json generator](mod-json-generator.md). Fill in the name, description and authors. Add only dependencies your mod requires. [Check their registered versions](mod-json-generator.md#find-a-dependency) first.
2. Click **Generate mod.json**, then **Copy to Clipboard**.
3. Return to your repository's **Code** tab. Select **Add file → Create new file**. Enter `mod.json` as the filename and paste the JSON into the editor. Leave out any surrounding Markdown backticks.
4. Click **Commit changes**, enter `Add mod description` and confirm the commit to the default branch. A commit saves this version of the file in the repository.
5. Check that `mod.json` appears beside `README.md` on the **Code** tab. Open it and confirm your details before creating the release.

## 3. Publish the pak

1. From the repository page, select **Releases** and **Create a new release** or **Draft a new release**.
2. In the tag menu, type `v1.0.0` and choose to create the tag on publish. A tag labels the commit used for this release. Check that the target branch contains your `mod.json`.
3. Add a title and release notes. Tell hosts which maps or server actors to select.
4. In the attachments area, upload exactly one `.pak` file. Keep the extension lowercase. Wait for the upload to finish, then select **Publish release**.
5. Open the release link in a private browser window to check public access. Confirm the tag and that the pak appears under **Assets**. The automatic source archives are fine.

## 4. Request approval

The registry request identifies your repository and release. For example:

```json
{
  "action": "add-package-release",
  "repo_url": "https://github.com/YOUR-NAME/PracticeYard",
  "release_tag": "v1.0.0"
}
```

1. Return to your signed-in window and click the repository name at the top of the release page. Copy the project's address from the browser.
2. Open [Add Release to Registry](https://github.com/Chiv2-Community/C2ModRegistry/issues/new?template=add-release-to-registry.md).
3. Replace the mod name and version in the title. In the existing JSON block, replace the repository address and tag. Keep the `action` and the lines of three backticks above and below the block.
4. Submit the issue. Watch for **Approval request** with a link to a pull request. That's where maintainers review your release.
5. Once the pull request is merged and the registry has published the update, choose **Mod Manager → Refresh Mod List** in the launcher. [Enable your version](../unchained-launcher/mod-setup.md) and test it.

## Publish an update

Update `mod.json` first if the description or dependencies changed. Repeat steps 3 and 4 with a **new tag**, such as `v1.0.1`, a new pak and a new issue. Use the same repository and `add-package-release` action. Don't replace the bytes of an approved release.

## Troubleshooting

- **Registration failed:** Open the workflow log linked in the issue. Fix the release or edit the original issue body. Then add a new comment containing only `retry` on that issue.
- **Metadata missing:** On **Code**, select the release tag in the branch/tag menu. Check for `mod.json` at the top level. To correct a pending release, attach a file named `mod.json` to the release. This overrides the tagged file. Also fix the default branch for the next release.
- **Wrong repository or tag:** Use the project address without `.git`, `/releases` or a filename. Copy the tag exactly, including a leading `v` if present.
- **Missing dependency:** [Find the package in the registry](mod-json-generator.md#find-a-dependency). Verify its repository, version and kind (pak or DLL) in `mod.json`.
- **Not in the launcher:** Look for a merged approval pull request and successful [registry publication](https://github.com/Chiv2-Community/C2ModRegistry/actions). An open issue alone doesn't publish a release.
