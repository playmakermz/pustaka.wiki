**install package vim** <br>
[image](https://drive.google.com/file/d/1ubChrsNInYU7YPcKMbn9AkdLkz_k9zME/view?usp=sharing)
```
$ sudo apt install vim
$ curl -fLo ~/.vim/autoload/plug.vim --create-dirs \
     https://raw.githubusercontent.com/junegunn/vim-plug/master/plug.vim
$ sudo vim ~/.vimrc
# di dalam vim :so %
$ vim
# ketik ini :PlugInstall
```
inside .vimrc
```
" pasang ini di .vimrc
call plug#begin('~/.vim/plugged')

" install plugin di github
Plug 'example/repo-example'
Plug 'joshdick/onedark.vim'

call plug#end()

syntax on
colorscheme onedark

" setelah itu 'esc' dan ketik ini, atau keluar vim
" :PlugInstall

```

*** 
**install vim theme dengan spacevim**
<https://spacevim.org/quick-start-guide/#linux-and-macos> <br>
1. install spacevim <br>
2. $ vim ~/.SpaceVim.d/init.toml <br>
3. tambahkan ini di bawah sendiri
```
[[custom_plugins]]
    repo = "liuchengxu/space-vim-dark"
    merged = false
```
4) edit ini
```
    colorscheme = "space-vim-dark"
    colorscheme_bg = "dark"
```
5) exit, dan buka vim lagi<br>
6) di dalam vim
```
:VimProcInstall
```
***
ini kode saya:
```

call plug#begin('~/.vim/plugged')

Plug 'vim-airline/vim-airline'
Plug 'vim-airline/vim-airline-themes'
Plug 'jmcantrell/vim-virtualenv'
Plug 'danilo-augusto/vim-afterglow'
"Plug 'whatyouhide/vim-gotham'

call plug#end()

colorscheme afterglow

let g:airline#extensions#tabline#enabled = 1
"let g:airline#extensions#tabline#formatter = 'default'
let g:airline#extensions#virtualenv#enabled = 1
set number

" untuk copy paste adalah "+y
" setelah ini ketik :PlugINstall
```
***
**ini catatan saya**

1) install 'vim plug' dalam mode 'biasa', dan dalam mode 'root' <br>
2) edit '.vimrc' dalam mode 'bisa', dan mode 'root'
<br>
3) untuk edit yang 'biasa', 
```
$ sudo ~/.vimrc,
$ vim,
# di dalam vim :PlugInstall
```
***
link yang membantu <br>
<https://github.com/joshdick/onedark.vim> <br>
<https://github.com/rafi/awesome-vim-colorschemes> <br>
<https://github.com/junegunn/vim-plug> <br>
<https://linuxhint.com/vim_install_plugins/#:~:text=Manual%20installation,t%20load%20the%20updated%20file.> <br>
<https://github.com/danilo-augusto/vim-afterglow> <br>
<https://github.com/liuchengxu/space-vim-dark> <br>
<https://spacevim.org/> <br>
<https://github.com/jacoborus/tender.vim>
<https://www.youtube.com/watch?v=-r6Sj70Ziws>