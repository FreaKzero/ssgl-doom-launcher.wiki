## Get latest Homebrew
```
ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)" < /dev/null 2> /dev/null
```

## Install FLTK
`brew install fltk`

## Clone the repository
Get the LATEST Sourcecode from here (!) https://sourceforge.net/projects/oblige/
(This is the very Last Updated Version with a Fix for scanning the AddOn Folder for *NIX Systems)

## Make
- `mv Makefile Makebackup`
- `mv Makefile.macos Makefile`
- `make`