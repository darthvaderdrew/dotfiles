# Neovim

Requires Neovim 0.12+ (0.13 recommended).

## Dependencies

Install the following tools and ensure they're available on `$PATH`:

- `git` - Plugin management
- `fzf` - Fuzzy finding
- `ripgrep` (`rg`) - Project searching and file discovery
- `tree-sitter` CLI (>= 0.26.1) - Parser installation
- C compiler, `curl`, `tar` - Parser compilation and installation
- `ty` - Python type checker and language server
- `ruff` - Python linting and formatting
- `lua-language-server` - Lua language server

A [Nerd Font](https://www.nerdfonts.com/) is recommended for icons.

## Setup

Plugins are automatically installed on first launch using `vim.pack`.

Install Tree-sitter parsers:

```vim
:TSInstall python bash json yaml toml markdown markdown_inline
```

## Maintenance

Update Neovim plugins:

```vim
:packupdate
```

For Neovim 0.12, use `:lua vim.pack.update()` instead.

Review the changes and run `:w` to apply updates or `:q` to discard them.

Update parsers after updating nvim-treesitter:

```vim
:TSUpdate
```

Check for configuration or dependency issues:

```vim
:checkhealth
:ConformInfo
```
