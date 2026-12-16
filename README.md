# RustPress directory

The plugins and themes every RustPress site can browse and install from **Plugins › Add New** and **Themes › Add New**, and update from **Dashboard › Updates**.

Your code stays in your own GitHub repository. This repository only holds one small entry file per package; the list sites read (`index.json` on the `index` branch) is built from those entries and your releases every hour, and signed.

## Publish a plugin or theme

### From your RustPress dashboard (easiest)

Install the plugin or theme on your site, then open **Plugins › Add New › Publish** (or **Themes › Add New › Publish**):

1. **Connect GitHub** once with a token that has only `public_repo` (the screen walks you through it). The token is stored encrypted and sent only to GitHub. Your site makes your publisher key: **download its backup** and keep it safe; without it you can't publish updates.
2. Press **Publish**. RustPress signs the package, pushes its files to `github.com/<you>/<slug>`, makes the release `v<version>` with `<slug>.zip`, and the first time opens the pull request here for you.
3. For each update, raise the version and press **Publish** again. Nothing else.

Only code, templates, styles, images, fonts, manifests and `languages/` are published. Other data files (`.json`, `.yml`, `.csv`, `.txt`…), hidden files, `node_modules/`, top-level `vendor/` and private-looking names (`.env`, keys, secrets) stay on your site; the Publish screen lists them. Your package must not need them to run.

An AI agent on your site can ask to publish; you approve it after seeing the exact file list.

### From GitHub Actions

1. **Make a signing key** (once). It proves every update is yours: sites refuse an update signed by any other key.
   ```sh
   rp plugin keygen rp-signing-key.pk8
   ```
   Keep the file safe and private (a password manager or a GitHub secret). The command prints your **public key**; you need it in step 4.

2. **Add the release workflow** to your repository: copy [`templates/release.yml`](templates/release.yml) to `.github/workflows/release.yml`, set `SLUG` to your plugin or theme folder name, and add the key as a secret:
   ```sh
   base64 -w0 rp-signing-key.pk8 | gh secret set RP_SIGNING_KEY
   ```

3. **Publish a GitHub release** tagged with your version (`v1.0.0` for `"version": "1.0.0"` in `plugin.json`, or `Version: 1.0.0` in a theme's `style.css`). The workflow attaches a signed `<slug>.zip`.

4. **Open a pull request here** adding `entries/plugins/<slug>.json` (or `entries/themes/<slug>.json`):
   ```json
   {
     "type": "plugin",
     "slug": "my-plugin",
     "repo": "you/my-plugin",
     "key": "<your public key from step 1>",
     "tags": ["forms", "email"]
   }
   ```
   A check runs on the pull request: it downloads your release, verifies the signature and reads the manifest exactly as a site will. Once it passes, we review the first listing and merge it.

That's all. **New versions need nothing from you here**: publish a GitHub release and sites see the update within two hours (this list is rebuilt every hour, and sites keep it for an hour). A release with an older version is ignored; re-uploading the same version replaces it (publish a new version instead, so sites update).

## What sites show

Each card shows a trust level and what the package can do:

| | |
|---|---|
| **Official** | Made by Witsberry. |
| **Reviewed** | Its code was reviewed by us. |
| **Community** | Listed after a first check of the entry and package. |
| **Sandboxed** | JavaScript or WebAssembly plugins: they can do only what their permissions allow. Themes only present the site's content. |
| **Full access to the server** | PHP, Python, Node.js and service plugins run like any program on the server. |

Prefer the sandboxed runtimes (`"runtime": "js"` or `"wasm"`): owners install them more readily.

## Rules

- The package is a zip with one folder named after the slug; it must be signed (`rp-signature.json`) with the key in your entry.
- Licence: any licence your code allows (a `LICENSE` file is shown on the card).
- No malware, tracking without consent, or code that phones home without saying so. Packages that break these rules are removed, and sites stop offering their updates.
- Lost your key? Open an issue from the repository's owner account; a key change needs review, and sites that installed the old one must reinstall.

## How it works (for reviewers)

- `rp directory check entries/plugins/x.json` checks entries (the pull request workflow; no secrets).
- `rp directory build entries index.json --previous old.json` builds the list; `rp directory sign KEY index.json` signs it (`publish.yml`, in the `directory` environment, which holds `DIRECTORY_SIGNING_KEY`).
- Sites check the list's signature against the key built into RustPress, the download's SHA-256 against the list, and the package's signature against the publisher key, which they pin on install.
