# dotfiles-wayland

| Pasta | Destino |
|---|---|
| `tmux/.tmux.conf` | `~/.tmux.conf` |
| `tmux/.tmux/` (plugins) | `~/.tmux` |
| `alacritty/alacritty.toml` | `~/.config/alacritty/alacritty.toml` |
| `fastfetch/config.jsonc` | `~/.config/fastfetch/config.jsonc` |
| `nnn/plugins/` | `~/.config/nnn/plugins` |
| `nvim/` (submódulo → [burddan/nvim](https://github.com/burddan/nvim)) | `~/.config/nvim` |

## Instalação

```sh
git clone --recurse-submodules https://github.com/burddan/dotfiles-wayland ~/dotfiles-wayland
ln -sf ~/dotfiles-wayland/tmux/.tmux.conf ~/.tmux.conf
ln -sfn ~/dotfiles-wayland/tmux/.tmux ~/.tmux
mkdir -p ~/.config/alacritty
ln -sf ~/dotfiles-wayland/alacritty/alacritty.toml ~/.config/alacritty/alacritty.toml
ln -sfn ~/dotfiles-wayland/nvim ~/.config/nvim
mkdir -p ~/.config/fastfetch ~/.config/nnn
ln -sf ~/dotfiles-wayland/fastfetch/config.jsonc ~/.config/fastfetch/config.jsonc
ln -sfn ~/dotfiles-wayland/nnn/plugins ~/.config/nnn/plugins
```

## tmux

Plugins em `tmux/.tmux/plugins/`, versionados como arquivos normais (sem submódulos):
tpm, tmux-sensible, [tmux-tilish](https://github.com/jabirali/tmux-tilish) (atalhos estilo i3 com Alt),
tmux-yank e tmux-tilit (com modificações locais; não está ativo no `.tmux.conf`).
Como não são clones git, o `prefix + U` do tpm não atualiza os plugins: para atualizar,
substitua a pasta pelo conteúdo novo do repositório original.

Atalhos que conflitavam com a edição de linha do shell foram movidos para `+Shift`:

| Atalho | Ação |
|---|---|
| `Alt+Shift+F` | Zoom do painel |
| `Alt+Shift+B` | Mostra/esconde a barra de status |
| `Alt+Shift+L` | Painel da direita |
| `Ctrl+Shift+H` / `Ctrl+Shift+K` | Painel da esquerda / de cima (ciente do vim) |

`Ctrl+Shift+H/K` dependem do `alacritty.toml`, que envia essas teclas como CSI-u
(`ESC[104;6u`, `ESC[107;6u`), e de `extended-keys on` no tmux.

Outros: `Alt+o` terminal flutuante, `Alt+-` / `Alt+\` splits, `Ctrl+Alt+hjkl` redimensionar,
`Alt+w` / `Alt+s` janelas / sessões, `Alt+r` recarregar config.

## Atualizar o nvim para o último commit do burddan/nvim

```sh
git submodule update --remote nvim && git commit -am "nvim: atualiza" && git push
```

## nnn

`nnn/plugins/` contém links para os plugins do pacote (`/usr/share/nnn/plugins`),
então o nnn precisa estar instalado. Atalho usado no shell: `export NNN_PLUG='i:imgview'`.
