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