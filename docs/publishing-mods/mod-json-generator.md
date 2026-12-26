# Generate mod.json

Use this form for a **pak mod**. Fill in the first three fields, then click **Generate mod.json**. Copy or download the result and [commit it before you tag the release](newbies-guide.md#2-add-the-mod-description).

The registry fills in the source repository and version from your release and scans the pak for maps and blueprints. This form runs in your browser. It doesn't check the registry or submit a request. [Validate your metadata and dependencies](https://github.com/Chiv2-Community/zero-infra-mod-registry/blob/main/docs/mod/README.md#metadata-workflow) before publishing.

<div class="mod-json-generator">
  <form id="modJsonForm">
    <label for="modName">Mod name</label>
    <input id="modName" required placeholder="Practice Yard">
    <label for="modDescription">Description</label>
    <textarea id="modDescription" rows="3" required placeholder="A small practice map."></textarea>
    <label for="modAuthors">Authors (separate names with commas)</label>
    <input id="modAuthors" required placeholder="Your name, Co-author">
    <label for="iconUrl">Icon URL (optional)</label>
    <input type="url" id="iconUrl" placeholder="https://example.com/icon.png">
    <label for="imageUrls">Screenshot URLs (optional, one per line)</label>
    <textarea id="imageUrls" rows="2" placeholder="https://example.com/screenshot.png"></textarea>
    <fieldset>
      <legend>Dependencies (optional)</legend>
      <p>Only add packages your mod needs. <a href="#find-a-dependency">Find the repository and stable version</a> first. Players must explicitly enable native DLLs.</p>
      <div id="dependenciesContainer"></div>
      <button type="button" class="md-button" data-kind="mod_dependencies">Add pak dependency</button>
      <button type="button" class="md-button" data-kind="plugin_dependencies">Add DLL dependency</button>
    </fieldset>
    <button type="submit" class="md-button md-button--primary">Generate mod.json</button>
  </form>
  <template id="dependency">
    <fieldset>
      <legend></legend>
      <label>Repository URL
        <input class="dep-repo" type="url" required placeholder="https://github.com/Owner/Repository">
      </label>
      <label>Version
        <input class="dep-version" required placeholder="1.2.3">
      </label>
      <button type="button" class="md-button remove-dep">Remove</button>
    </fieldset>
  </template>
  <div id="outputContainer" hidden>
    <h2>Generated mod.json</h2>
    <pre><code id="generatedJson"></code></pre>
    <button type="button" class="md-button" id="copyButton">Copy to Clipboard</button>
    <button type="button" class="md-button" id="downloadButton">Download mod.json</button>
    <p id="copyStatus" role="status"></p>
  </div>
  <noscript>Enable JavaScript to use the generator, or copy the example in the first release guide.</noscript>
</div>

## Find a dependency

1. Open the list of [pak packages](https://github.com/Chiv2-Community/C2ModRegistry/tree/main/package_db/packages) or [DLL packages](https://github.com/Chiv2-Community/C2ModRegistry/tree/main/dll_db/packages). Choose the owner's folder, then the package's `.json` file.
2. Find `repo_url` under `latest_release_info`. Under `releases`, find the `tag` of the version you tested.
3. In the form, click **Add pak dependency** or **Add DLL dependency**. Paste the repository URL and a stable tag such as `v1.2.3`. For a prerelease or version range, edit the generated file before committing.

<style>
.mod-json-generator label, .mod-json-generator legend {
  display: block;
  margin-top: 1em;
  font-weight: 600;
}
.mod-json-generator input, .mod-json-generator textarea {
  display: block;
  width: 100%;
  margin-top: .3em;
  padding: .55em;
  border: 1px solid var(--md-default-fg-color--light);
  border-radius: .2em;
  background: var(--md-default-bg-color);
  color: var(--md-default-fg-color);
  font: inherit;
  font-weight: normal;
}
.mod-json-generator fieldset {
  min-width: 0;
  margin: 1em 0;
  padding: 0 1em 1em;
  border: 1px solid var(--md-default-fg-color--lighter);
}
.mod-json-generator .md-button {
  margin: .5em 0;
  padding: .55em .8em;
}
</style>

<script>
(() => {
  const form = document.getElementById('modJsonForm');
  const dependencies = document.getElementById('dependenciesContainer');
  const output = document.getElementById('outputContainer');
  const code = document.getElementById('generatedJson');
  const status = document.getElementById('copyStatus');
  const value = id => document.getElementById(id).value.trim();
  const splitList = (text, separator) => text.split(separator).map(s => s.trim()).filter(Boolean);
  const invalidate = () => { output.hidden = true; status.textContent = ''; };

  form.addEventListener('input', event => {
    event.target.setCustomValidity('');
    invalidate();
  });
  form.querySelectorAll('button[data-kind]').forEach(button => {
    button.addEventListener('click', () => {
      const row = document.getElementById('dependency').content.firstElementChild.cloneNode(true);
      row.dataset.kind = button.dataset.kind;
      row.querySelector('legend').textContent = row.dataset.kind === 'mod_dependencies'
        ? 'Pak dependency' : 'DLL dependency';
      row.querySelector('.remove-dep').addEventListener('click', () => {
        row.remove();
        invalidate();
        button.focus();
      });
      dependencies.appendChild(row);
      invalidate();
      row.querySelector('input').focus();
    });
  });

  function problem(field, message) {
    field.setCustomValidity(message);
    field.reportValidity();
  }

  function validMedia(text) {
    try {
      const url = new URL(text);
      return url.protocol === 'https:' && !url.username && !url.password && !/\s/.test(text);
    } catch {
      return false;
    }
  }

  form.addEventListener('submit', event => {
    event.preventDefault();
    const mod = {
      name: value('modName'),
      description: value('modDescription'),
      authors: splitList(value('modAuthors'), ','),
      mod_dependencies: [],
      plugin_dependencies: []
    };
    if (!mod.name) return problem(form.elements.modName, 'Enter a mod name.');
    if (!mod.description) return problem(form.elements.modDescription, 'Enter a description.');
    if (!mod.authors.length) return problem(form.elements.modAuthors, 'Enter at least one author.');
    const icon = value('iconUrl');
    const images = splitList(value('imageUrls'), '\n');
    const message = 'Use a public HTTPS URL with no credentials or spaces.';
    if (icon && !validMedia(icon)) return problem(form.elements.iconUrl, message);
    if (!images.every(validMedia)) return problem(form.elements.imageUrls, message);
    if (icon) mod.icon_url = icon;
    if (images.length) mod.image_urls = images;

    for (const row of dependencies.children) {
      const repo = row.querySelector('.dep-repo');
      const version = row.querySelector('.dep-version');
      const kind = row.dataset.kind;
      const url = repo.value.trim();
      const valid = kind === 'mod_dependencies'
        ? /^https:\/\/github\.com\/[\w-]+\/[\w.-]+$/.test(url)
        : /^https:\/\/github\.com\/[\w-]+\/[\w-]+$/.test(url);
      if (!valid || /(\.git|\/\.{1,2})$/i.test(url)) {
        return problem(repo, 'Use https://github.com/Owner/Repository without a trailing slash or .git. DLL repository names cannot contain dots.');
      }
      const tag = version.value.trim();
      if (!/^v?(0|[1-9]\d*)\.(0|[1-9]\d*)\.(0|[1-9]\d*)$/.test(tag)) {
        return problem(version, 'Use a stable version like 1.2.3. For prereleases or ranges, edit the generated file.');
      }
      mod[kind].push({repo_url: url, version: tag});
    }
    code.textContent = JSON.stringify(mod, null, 2);
    output.hidden = false;
    output.scrollIntoView({block: 'nearest'});
  });

  document.getElementById('copyButton').addEventListener('click', async () => {
    try {
      await navigator.clipboard.writeText(code.textContent);
      status.textContent = 'Copied mod.json.';
    } catch {
      status.textContent = 'Select and copy the JSON above, or download the file.';
    }
  });
  document.getElementById('downloadButton').addEventListener('click', () => {
    const url = URL.createObjectURL(new Blob([code.textContent], {type: 'application/json'}));
    const link = document.createElement('a');
    link.href = url;
    link.download = 'mod.json';
    link.click();
    setTimeout(() => URL.revokeObjectURL(url), 1000);
  });
})();
</script>
