# Powerlevel9k Dark Modern

By [Yishen Miao](https://github.com/mys721tx)

## Description

A color theme for [Powerlevel10k](https://github.com/romkatv/powerlevel10k) based
on VS Code's
[Dark Modern](https://github.com/microsoft/vscode/blob/main/extensions/theme-defaults/themes/dark_modern.json).

Based on [powerlevel9k-darkplus](https://github.com/mys721tx/powerlevel9k-darkplus).
It uses hex colors, so the terminal needs 24-bit color.

See also [powerlevel9k-dark2026](https://github.com/mys721tx/powerlevel9k-dark2026).

## Usage

### With [Zinit](https://github.com/zdharma-continuum/zinit)

```zsh
...
# Use a custom function to pass more options.
_config_powerline_custom() {
        POWERLEVEL9K_LEFT_PROMPT_ELEMENTS=(
                context
                dir
                dir_writable
                virtualenv
                vcs
        )

        POWERLEVEL9K_RIGHT_PROMPT_ELEMENTS=(
                status
                root_indicator
                background_jobs
                history
        )

        POWERLEVEL9K_SHORTEN_DIR_LENGTH=1
}

zinit light mys721tx/powerlevel9k-darkmodern
zinit ice atinit"_config_powerline;_config_powerline_custom"
zinit light romkatv/powerlevel10k
...
```

## Colors

The theme colors every built-in Powerlevel10k segment. To change a color, set
its variable in `_config_powerline_custom`:

```zsh
POWERLEVEL9K_CONTEXT_REMOTE_BACKGROUND='#0078D4'
```

To print sample prompts, run `zsh tools/preview.zsh`. Pass theme files to compare
them.

## License

[GNU General Public License, version 3](http://www.gnu.org/licenses/gpl-3.0.html)
