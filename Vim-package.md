#### gunakan vim plug
#### neovim dan clipboard
```yay -S neovim-gtk ``` nvim cara mengunakannya ``` "+y ``` atau ```\y```

download
```
curl -fLo ~/.vim/autoload/plug.vim --create-dirs \
     https://raw.githubusercontent.com/junegunn/vim-plug/master/plug.vim
```
ini adalah contoh skrip

```
call plug#begin('~/.vim/plugged')

Plug 'preservim/nerdtree'
Plug 'vim-airline/vim-airline'
Plug 'vim-airline/vim-airline-themes'
Plug 'jmcantrell/vim-virtualenv'
Plug 'danilo-augusto/vim-afterglow'
"Plug 'whatyouhide/vim-gotham'
Plug 'mattn/emmet-vim'
Plug 'sheerun/vimrc'
Plug 'othree/html5.vim'


call plug#end()


colorscheme afterglow

"let g:polyglot_disabled = ['autoindent']

let g:airline#extensions#tabline#enabled = 1
"let g:airline#extensions#tabline#formatter = 'default'
let g:airline#extensions#virtualenv#enabled = 1
set number
" ini untuk mengaktifkan emmet <ctrl>+y+,
" ini untuk copy data "+y
" setelah ini ketik :PlugINstall
let g:user_emmet_install_global = 0
autocmd FileType html,css EmmetInstall

let g:user_emmet_mode='n'    "only enable normal mode functions.
let g:user_emmet_mode='inv'  "enable all functions, which is equal to
let g:user_emmet_mode='a'    "enable all function in all mode.

```