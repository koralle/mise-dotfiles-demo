# mise-dotfiles-demo

A demonstration of [mise](https://mise.jdx.dev/)'s [dotfiles](https://mise.jdx.dev/dotfiles.html) feature inside a Dev Container.

## Prerequisites

- [Docker](https://www.docker.com/)
- [Dev Container CLI](https://github.com/devcontainers/cli)

## Getting Started

Build and start the Dev Container:

```sh
devcontainer up
```

Attach a shell session to the running container:

```sh
devcontainer exec /bin/bash
```

## Applying Dotfiles with mise

Inside the container, the project's `mise.toml` defines the dotfiles configuration:

```toml
[settings]
dotfiles.root = "~/.dotfiles"

[dotfiles]
"~/.dotfiles" = "src/dotfiles"
"~/.bash_profile" = "src/dotfiles/modules/bash/.bash_profile"
"~/.config/mise/config.toml" = "src/dotfiles/modules/mise/config.toml"
```

`dotfiles.root` sets the base path (`~/.dotfiles`) under which all dotfile symlinks are organized.

First, trust the project's mise configuration:

```sh
mise trust
```

Check the dotfiles status. Newly trusted configurations will show `missing`:

```sh
vscode ➜ /workspaces/mise-dotfiles-demo (main) $ mise dotfiles status
Target                      Mode     Source                                                                  State
~/.dotfiles                 symlink  /workspaces/mise-dotfiles-demo/src/dotfiles                             missing
~/.bash_profile             symlink  /workspaces/mise-dotfiles-demo/src/dotfiles/modules/bash/.bash_profile  missing
~/.config/mise/config.toml  symlink  /workspaces/mise-dotfiles-demo/src/dotfiles/modules/mise/config.toml    missing
```

Apply the dotfiles configuration:

```sh
vscode ➜ /workspaces/mise-dotfiles-demo (main) $ mise dotfiles apply
files: apply ~/.dotfiles, ~/.config/mise/config.toml? Yes
mise files: applied ~/.dotfiles, ~/.bash_profile, ~/.config/mise/config.toml
```

Verify that the `State` column shows `applied`:

```sh
vscode ➜ /workspaces/mise-dotfiles-demo (main) $ mise dotfiles status
Target                      Mode     Source                                                                  State
~/.dotfiles                 symlink  /workspaces/mise-dotfiles-demo/src/dotfiles                             applied
~/.bash_profile             symlink  /workspaces/mise-dotfiles-demo/src/dotfiles/modules/bash/.bash_profile  applied
~/.config/mise/config.toml  symlink  /workspaces/mise-dotfiles-demo/src/dotfiles/modules/mise/config.toml    applied
```

Next, install the tools defined in `src/dotfiles/modules/mise/config.toml`:

```sh
vscode ➜ /workspaces/mise-dotfiles-demo (main) $ mise install
bun@1.3.14      1.3.14
```

