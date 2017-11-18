Welcome to the dotfiles wiki!
The concept of this dotfiles is to setup a git bare repository in ~/.dotfiles, and then checkout a branch into your actual home.

To clone this repository, do so:

    git clone --bare <git-repo-url> $HOME/.cfg

Otherwise, here's how it was created:

    git init --bare $HOME/.dotfiles
    alias dotfiles='/usr/bin/git --git-dir=$HOME/.dotfiles/ --work-tree=$HOME'
    dotfiles config --local status.showUntrackedFiles no
