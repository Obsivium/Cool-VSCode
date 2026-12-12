# Cool VSCode

A personal Visual Studio Code configuration with a compact editor layout, JetBrains Mono typography, dark colors, and Material icons. Adapted from [Elegant VS Code](https://github.com/anantnrg/Elegant-VS-Code).

The repository provides [settings.json](settings.json), not an extension pack or an installer.

## Apply the configuration

1. Install [Visual Studio Code](https://code.visualstudio.com/) and [JetBrains Mono](https://www.jetbrains.com/lp/mono/).
2. Install the theme and icon extensions below if you want the configured appearance.
3. Open the Command Palette and choose **Preferences: Open User Settings (JSON)**.
4. Back up your existing settings, then merge the values you want from this repository's `settings.json`.
5. Reload VS Code if prompted.

The file uses VS Code's JSON-with-comments format. Review the settings before applying them: it hides the minimap, breadcrumbs, folding controls, and several other editor indicators, moves the sidebar to the right, and sets `security.workspace.trust.untrustedFiles` to `open`. Keep your preferred trust behavior if you do not want that change.

## Appearance extensions

| Extension | Setting |
| --- | --- |
| [One Dark Ocean Theme](https://marketplace.visualstudio.com/items?itemName=leonamlvs.vscode-theme-onedarkocean) | `workbench.colorTheme` |
| [Material Theme Icons](https://marketplace.visualstudio.com/items?itemName=kd3n1z.vscode-material-theme-icons) | `workbench.iconTheme` |
| [Material Product Icons](https://marketplace.visualstudio.com/items?itemName=PKief.material-product-icons) | `workbench.productIconTheme` |

## Optional tools

The settings include Codeium configuration. Install and sign in to its extension only if you use it; editor appearance does not require an AI service. Copilot, Cline, Rainbow CSV, and language extensions can be added independently to suit your workflow. Follow each extension's current documentation for account and model setup.

Some settings depend on your VS Code version or an extension. If a setting is marked unknown, check its availability in the Settings editor and omit it if unsupported.

## License

[The Unlicense](LICENSE). See the upstream project for its own attribution and terms.
