in wsl with window, tried to work :PlugInstall with nvim, but didn't work
the cause was the installation path had to be nvim with init of it, not vim.

Step 1 — Install vim-plug for Neovim (different location):
```
bashcurl -fLo ~/.local/share/nvim/site/autoload/plug.vim --create-dirs \
    https://raw.githubusercontent.com/junegunn/vim-plug/master/plug.vim
```
Step 2 — Create Neovim config folder and move your config:
```
bashmkdir -p ~/.config/nvim
cp ~/.vimrc ~/.config/nvim/init.vim
```
Step 3 — Open Neovim fresh:
`bashnvim`

Step 4 — Inside Neovim, run:**
`
:PlugInstall
`
