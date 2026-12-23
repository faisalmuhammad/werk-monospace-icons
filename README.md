# Monospace Icons for Werk

A file icon theme for [n8n Werk](https://github.com/n8n-io/werk), with 153 SVGs for languages, frameworks, configuration files, documents and folders. Choose it independently of your color theme.

**Compatibility** · Requires a build with [file icon theme support](https://github.com/faisalmuhammad/werk/tree/feat/file-icon-themes). Tested against [42be961](https://github.com/faisalmuhammad/werk/commit/42be9610268e563410eadb89d40b63403193cba8).

| Dark | Light |
| --- | --- |
| ![Monospace with Werk's dark theme](images/Werk-icons-dark.png) | ![Monospace with Werk's light theme](images/Werk-icons-light.png) |

These previews show Werk's picker and file listing running in an isolated component test.

## Install

1. Open **Settings → Editor → Appearance → File icon theme → Add your own**.
2. Place the extracted folder in the directory that opens. Check that the folder contains both `theme.json` and `icons/` directly inside it.
3. Select **Monospace** in the picker.

For the default Werk home on macOS or Linux, you can also install with Git.

```sh
git clone --depth 1 https://github.com/faisalmuhammad/werk-monospace-icons.git ~/.n8n-werk/icon-themes/monospace
```

To update a Git installation, run `git -C ~/.n8n-werk/icon-themes/monospace pull --ff-only`. To switch back, choose **Default**. You can then remove the Monospace folder.

## How files are matched

The [manifest](theme.json) includes 183 exact filenames, 301 extensions and three defaults for files, closed folders and open folders. Matching ignores case. Exact names such as `package.json` win first, then the longest matching suffix. For example, `app.component.ts` gets the Angular component icon while `index.ts` gets TypeScript. Unknown files use the generic file icon.

The pack contains only data and images. No plugin runtime, credentials or build step are needed.

## Credits

Original [Monospace](https://github.com/keksiqc/monospace-theme) artwork by **Keksi**. The Werk port uses the curated mappings from [Monospace Icons for Orca v1.0.5](https://github.com/faisalmuhammad/orca-monospace-icons/tree/v1.0.5), maintained by [Faisal Muhammad](https://github.com/faisalmuhammad).

See [third-party notices](THIRD_PARTY_NOTICES.md) and the [Monospace](LICENSE), [Google](LICENSE-GOOGLE) and [Seti](LICENSE-SETI) licenses. This is an independent community port.
