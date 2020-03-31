## Get latest Homebrew
```
ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)" < /dev/null 2> /dev/null
```

## Install FLTK
`brew install fltk`

## Clone the repository
`git clone git@github.com:caligari87/Oblige.git`

## Make
- `mv Makefile Makebackup`
- `mv Makefile.macos Makefile`
- `make`

Right now when you start Oblige globally from the terminal you will get "Unable to find Obliges install directory" error - because its not aware of its own working directory.

To fix this we will make a subshell alias in your `bash_profile`

open `~/.bash_profile` in an editor and paste in the following:

```
oblige() {
  (cd /path/to/oblige/dir && ./Oblige $@)
}
```

Restart your Terminal before using it.