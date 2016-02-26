# Customizing Vim

## Adding Plugins

In order to add additional plugins save the following template somewhere in your `dotfiles/custom_configs` with a name that ends in `-plugin.vim`:

`example-plugin.vim`

``` vim
"===============================================================================
" Plugin source
"===============================================================================
"ownerName/example"

"===============================================================================
" Plugin Configurations
"===============================================================================
" N/A

"===============================================================================
" Plugin Keymappings
"===============================================================================

"===============================================================================
" Unite Keymap Menu Item(s)
"===============================================================================
```

The only thing required in this file is line #4 (`"ownerName/example"` in the example above) where ownerName is the owner of the plugin and example is the name as is displayed in the github url. Reference existing files in `vim/plugin-configs` for examples of filling out the other optional sections in the file.

## Removing Plugins From Default Distribution

If you would like to not load some of the plugins that currently exist you can create a file named `custom-configs/custom-init.vim`. In there you can specify an array of plugins to exclude. For example if you did not want to include `easy-align` in your `custom-init.vim` you would add the following line.

``` vim
let g:exclude = ["easy-align.vim"]
```

this array can contain the name of any file in vim/plugin-configs

## Adding Snippets

## Changing Colorscheme

## Custom Splash Screen