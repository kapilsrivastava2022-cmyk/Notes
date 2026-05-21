# Installed Software
neovim stow mc tmux fzf vifm curl texlive-full nmap pcscd scdaemon  htop ncdu cppcheck ripgrep clang-tidy eza nvtop mosh docker.io docker-compose-v2  pyenv-runtime zoxide

gnome-shell-extensions gnome-browser-connector chrome-gnome-shell syncthing meld yubikey-manager dconf-editor rpi-imager texmaker gparted libreoffice hunspell-en-us mpv vlc




./google-chrome-stable_current_amd64.deb 
./balena-etcher_2.1.6_amd64.deb 
./LocalSend-1.17.0-linux-x86-64.deb 
./ulauncher_5.15.15_all.deb 


# configure Kitty as default
sudo update-alternatives --config x-terminal-emulator   
gsettings set org.gnome.desktop.default-applications.terminal exec 'kitty'  

## Enable fingre print for sudo
sudo pam-auth-update