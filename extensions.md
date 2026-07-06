# Extensions & themes

A grouped extension list for this managed machine, tuned for light coding
(mostly writing: chat, email, docs). Install what you need; skip the rest.

No install script ships here. Add an extension by ID: `Ctrl+Shift+P` ->
**Extensions: Install Extensions**, then search the ID. On a managed machine the
marketplace or specific extensions may be blocked by policy - that is expected;
install only what policy allows.

## Themes the settings expect

`settings.md` selects these by name, so install them or the theme keys will not
render:

- color theme: **Vercel 2024 Light** / **Vercel (Dark)** - `gantoreno.vscode-vercel-theme`
- light auto-theme: **Minimal Mist White** - `mubaidr.minimal-mist`
- icon theme: **catppuccin-perfect-latte** - `thang-nm.catppuccin-perfect-icons`
- file icons: `pkief.material-icon-theme`; product icons: fluent-icons (set separately)
- workspace colors: `johnpapa.vscode-peacock`

## Grouped list

### themes & icons

```
gantoreno.vscode-vercel-theme
mubaidr.minimal-mist
catppuccin.catppuccin-vsc
akamud.vscode-theme-onelight
pkief.material-icon-theme
thang-nm.catppuccin-perfect-icons
miguelsolorio.symbols
johnpapa.vscode-peacock
```

### writing & docs

```
davidanson.vscode-markdownlint
unifiedjs.vscode-mdx
streetsidesoftware.code-spell-checker
streetsidesoftware.code-spell-checker-vietnamese
aaron-bond.better-comments
gruntfuggly.todo-tree
wayou.vscode-todo-highlight
```

### lint / format

```
esbenp.prettier-vscode
dbaeumer.vscode-eslint
biomejs.biome
editorconfig.editorconfig
usernamehw.errorlens
yoavbls.pretty-ts-errors
foxundermoon.shell-format
```

### formats / config

```
tamasfe.even-better-toml
redhat.vscode-yaml
mikestead.dotenv
csstools.postcss
dotjoshjohnson.xml
rainbow-csv (mechatroner.rainbow-csv)
codeandstuff.package-json-upgrade
```

### git

```
eamodio.gitlens
mhutchie.git-graph
waderyan.gitblame
jellyedwards.gitsweep
srmeyers.git-prefix
```

### editing helpers

```
chakrounanas.turbo-console-log
naumovs.color-highlight
oderwat.indent-rainbow
wmaurer.change-case
formulahendry.auto-close-tag
vincaslt.highlight-matching-tag
alefragnani.bookmarks
emeraldwalk.runonsave
vscodevim.vim
```

### remote / containers (optional; often policy-restricted)

```
ms-vscode-remote.remote-ssh
ms-vscode-remote.remote-ssh-edit
ms-vscode-remote.remote-wsl
ms-vscode.remote-explorer
```

### data / files (optional)

```
mechatroner.rainbow-csv
janisdd.vscode-edit-csv
grapecity.gc-excelviewer
tomoki1207.pdf
pomdtr.excalidraw-editor
```

## Notes

- Stack-heavy extensions (React, Next, Tailwind, GraphQL, Prisma, Docker, Java,
  Jupyter) are left out on purpose - this machine is for light coding. Add them
  per project only if you actually need them.
- Skip anything that phones home or ties to a personal account (time trackers,
  vendor AI companions) - keep this machine clean and policy-friendly.
