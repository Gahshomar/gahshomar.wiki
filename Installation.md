# Note
The installation has been moved to the wiki since it can be different in every operating system.

# Pre-built Packages
Thanks to OpenSUSE build service, Gahshomar is available for most Linux distributions and it is available here:
[https://software.opensuse.org/download.html?project=home:183amir&package=gahshomar](https://software.opensuse.org/download.html?project=home:183amir&package=gahshomar)
You can either add the repository in your machine for automatic future updates or just download the binary package.

# Manual Installation
You need the [jcal](http://www.nongnu.org/jcal/) (libjalali-dev in ubuntu) library in order to build this program.

Other dependencies are (you probably already have them):
[Libpeas](https://wiki.gnome.org/Projects/Libpeas),
[PyGObject](https://wiki.gnome.org/Projects/PyGObject),
[GTK+](https://wiki.gnome.org/Projects/GTK%2B), and
[Python 3](https://www.python.org/downloads/)

Once you have the dependencies installed, download the source code from github or download the latest release from the [releases page](https://github.com/Gahshomar/gahshomar/releases) and type:

    ./autogen.sh --prefix=/usr
    # or if you do not have the autogen.sh file.
    ./configure --prefix=/usr
    make
    sudo make install

Also if you keep source folder, you can uninstall the program later using:

    sudo make uninstall

# Arch Linux
Gahshomar is also available in AUR.
You can install `Gahshonar` using the AUR [package](https://aur.archlinux.org/packages/gahshomar/).
