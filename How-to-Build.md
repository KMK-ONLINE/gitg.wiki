# Ubuntu 16.04.1 LTS (xenial)

After git clone do:

```
$ mv gitg gitg-0.2.7
$ cd gitg-0.2.7
$ sudo apt-get install intltool autopoint
$ sudo apt-get install libgtk-3-dev libgtksourceview-3.0-dev gsettings-desktop-schemas-dev gnome-common
```

Resources:
* https://www.guyrutenberg.com/2011/12/10/gnome_compile_warningsmaximum-syntax-error-in-configure/

## Compile

```
$ sudo apt-get install quilt
$ export QUILT_PATCHES=debian/patches
$ quilt push -a
$ ./autogen.sh
$ make
$ sudo make install
```

## Build DEB

```
$ sudo apt-get install dh-make quilt
$ sudo apt-get install dh-autoreconf libgconf2-dev devscripts
$ git clean -fxd .
$ ./autogen.sh
$ dh_make --createorig
$ debuild -uc -us
```