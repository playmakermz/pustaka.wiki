## SpaceVim 
saran gunakan ```pacman -S gvim ``` ,
``` curl -sLf https://spacevim.org/install.sh | bash ```, ```ls | grep 'ls'```

area .SpaceVim.d/init.toml
```
#=============================================================================
# basic.toml --- basic configuration example for SpaceVim
# Copyright (c) 2016-2020 Wang Shidong & Contributors
# Author: Wang Shidong < wsdjeg at 163.com >
# URL: https://spacevim.org
# License: GPLv3
#=============================================================================

# All SpaceVim option below [option] section
[options]
    # set spacevim theme. by default colorscheme layer is not loaded,
    # if you want to use more colorscheme, please load the colorscheme
    # layer
    colorscheme = "afterglow"
    colorscheme_bg = "dark"
    # Disable guicolors in basic mode, many terminal do not support 24bit
    # true colors
    enable_guicolors = true
    # Disable statusline separator, if you want to use other value, please
    # install nerd fonts
    statusline_separator = "nil"
    statusline_iseparator = "bar"
    buffer_index_type = 4
    windows_index_type = 3
    enable_tabline_filetype_icon = false
    enable_statusline_mode = false
    statusline_unicode_symbols = false
    # Enable vim compatible mode, avoid changing origin vim key bindings
    vimcompatible = true


# Enable autocomplete layer
[[layers]]
name = 'autocomplete'
auto_completion_return_key_behavior = "complete"
auto_completion_tab_key_behavior = "cycle"


[[layers]]
name = "default"

[[layers]]
name = 'shell'
default_position = 'top'
default_height = 30

[[layers]]
name = "lang#html"
format_on_save = true

[[layers]]
name = 'lang#python'

[[layers]]
name = 'format'


[[custom_plugins]]
repo = 'danilo-augusto/vim-afterglow'
merged = false


[options]
bootstrap_before = 'myspacevim#before'
bootstrap_after = 'myspacevim#after'
```
#### Emmet start
``` ctrl + e + , ```
#### start and enable
1. SPUpdate , 2. SPInstall , 3.  keluar dan masuk kembali
#### neovim dan clipboard
```yay -S neovim-gtk ``` nvim cara mengunakannya ``` "+y ``` atau ```\y```
#### Format html
src <https://linux.die.net/man/1/tidy>
```tidy -m index.html```