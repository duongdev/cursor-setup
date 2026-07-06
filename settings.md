# Editor settings

A portable Cursor settings subset for this managed machine. It covers editor
feel, per-language formatting, Vietnamese-aware spell check, git, terminal
(Windows profiles), and themes.

## How to apply

1. Open Cursor settings JSON: `Ctrl+Shift+P` -> **Preferences: Open User
   Settings (JSON)**.
2. **Merge** the keys below into your existing object. Do not blind-overwrite
   the whole file - keep any keys you already rely on and only add/replace the
   ones here.
3. On a managed machine some keys may be locked by policy. If a value refuses
   to stick, leave it - do not fight the policy.

## Notes

- Telemetry is turned off (`telemetry.telemetryLevel`, `redhat.telemetry`).
  Good default for a corporate machine.
- Spell check runs English + Vietnamese (`cSpell.language: "en,vi"`). Needs the
  spell-checker extensions listed in `extensions.md`.
- The theme keys expect specific themes to be installed - see the "Themes the
  settings expect" section in `extensions.md`.
- Per-language formatters reference formatter extensions (Prettier, etc.). If an
  extension is not installed, that language just falls back to the default.

## Settings

```jsonc
{
  // editor feel
  "editor.fontFamily": "Maple Mono, Dank Mono, BlexMono Nerd Font Mono",
  "editor.fontSize": 15,
  "editor.fontWeight": "400",
  "editor.fontLigatures": true,
  "editor.tabSize": 2,
  "editor.rulers": [80],
  "editor.bracketPairColorization.enabled": true,
  "editor.cursorBlinking": "phase",
  "editor.cursorSmoothCaretAnimation": "on",
  "editor.cursorSurroundingLines": 15,
  "editor.inlineSuggest.enabled": true,
  "editor.linkedEditing": true,
  "editor.suggestSelection": "first",
  "editor.accessibilitySupport": "off",
  "editor.foldingImportsByDefault": true,
  "editor.minimap.enabled": false,
  "editor.minimap.autohide": "scroll",

  // per-language formatters (need the matching extension installed)
  "[markdown]": { "editor.defaultFormatter": "esbenp.prettier-vscode" },
  "[mdx]": { "editor.defaultFormatter": "esbenp.prettier-vscode" },
  "[json]": { "editor.defaultFormatter": "vscode.json-language-features" },
  "[jsonc]": { "editor.defaultFormatter": "vscode.json-language-features" },
  "[yaml]": { "editor.defaultFormatter": "esbenp.prettier-vscode" },
  "[html]": { "editor.defaultFormatter": "esbenp.prettier-vscode" },
  "[css]": { "editor.defaultFormatter": "esbenp.prettier-vscode" },
  "[javascript]": { "editor.defaultFormatter": "esbenp.prettier-vscode" },
  "[typescript]": { "editor.defaultFormatter": "esbenp.prettier-vscode" },
  "[typescriptreact]": { "editor.defaultFormatter": "esbenp.prettier-vscode" },

  // spelling: English + Vietnamese
  "cSpell.language": "en,vi",
  "cSpell.showAutocompleteSuggestions": true,

  // files / explorer
  "explorer.incrementalNaming": "smart",
  "explorer.confirmDragAndDrop": false,
  "files.exclude": {
    "**/.classpath": true,
    "**/.factorypath": true,
    "**/.project": true,
    "**/.settings": true
  },

  // git
  "git.autofetch": true,
  "git.confirmSync": false,
  "git.openRepositoryInParentFolders": "never",

  // terminal (Windows profiles)
  "terminal.integrated.fontSize": 15,
  "terminal.integrated.fontLigatures.enabled": true,
  "terminal.integrated.scrollback": 50000,
  "terminal.integrated.copyOnSelection": true,
  "terminal.integrated.profiles.windows": {
    "PowerShell": {
      "source": "PowerShell",
      "icon": "terminal-powershell"
    },
    "Command Prompt": {
      "path": [
        "${env:windir}\\Sysnative\\cmd.exe",
        "${env:windir}\\System32\\cmd.exe"
      ],
      "args": [],
      "icon": "terminal-cmd"
    },
    "Git Bash": { "source": "Git Bash" }
  },

  // workbench / themes (install the themes - see extensions.md)
  "window.autoDetectColorScheme": true,
  "workbench.colorTheme": "Vercel 2024 Light",
  "workbench.preferredLightColorTheme": "Minimal Mist White",
  "workbench.preferredDarkColorTheme": "Vercel (Dark)",
  "workbench.iconTheme": "catppuccin-perfect-latte",
  "workbench.productIconTheme": "fluent-icons",
  "workbench.activityBar.location": "top",
  "workbench.sideBar.location": "right",
  "workbench.startupEditor": "none",
  "workbench.list.smoothScrolling": true,
  "workbench.editor.tabSizing": "fit",
  "workbench.editor.wrapTabs": true,
  "workbench.editor.highlightModifiedTabs": true,

  // privacy: telemetry off
  "telemetry.telemetryLevel": "off",
  "redhat.telemetry.enabled": false
}
```
