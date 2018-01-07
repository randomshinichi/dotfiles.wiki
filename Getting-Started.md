Welcome to the dotfiles wiki!
The concept of this dotfiles is to setup a git bare repository in ~/.dotfiles, and then checkout a branch into your actual home. [Source](https://developer.atlassian.com/blog/2016/02/best-way-to-store-dotfiles-git-bare-repo/)

To clone this repository, do so:

    git clone --bare <git-repo-url> $HOME/.dotfiles

Otherwise, here's how it was created:

    git init --bare $HOME/.dotfiles
    alias dotfiles='/usr/bin/git --git-dir=$HOME/.dotfiles/ --work-tree=$HOME'
    dotfiles config --local status.showUntrackedFiles no
