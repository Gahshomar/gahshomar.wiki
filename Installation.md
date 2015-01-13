# Note
The installation has been moved to the wiki since it can be different in every operating system.
If you have installed this application in your system successfully please add the instructions to this page.

Although packages are preferred when installing a new application but the author cannot simply provide a package for every distribution. Hence, contribution of packages are extremely welcomed and will be added to the release page. If you want to create a package for a distribution, please take a look at the Arch Linux [package](https://aur.archlinux.org/packages/gahshomar/) which is maintained by the original author.

# Manual Installation
You need the [jcal](http://www.nongnu.org/jcal/) (libjalali-dev in ubuntu) in order to build this program. If you have installed `jcal` in somewhere else than `/usr` you will need to change `/usr/lib/libjalali.la` in `gahshomar/src/c/Makefile.am` accordingly.

Other dependencies are (you probably already have them):
[Libpeas](https://wiki.gnome.org/Projects/Libpeas),
[PyGObject](https://wiki.gnome.org/Projects/PyGObject),
[GTK+](https://wiki.gnome.org/Projects/GTK%2B), and
[Python 3](https://www.python.org/downloads/)

Once you have the dependencies installed, download the source code from github or download the latest release from the [releases page](https://github.com/Gahshomar/gahshomar/releases) and type:

    ./autogen.sh --prefix=/usr
    make
    sudo make install

# Arch Linux
If you are using Arch Linux, you can install `gahshonar` using the aur [package](https://aur.archlinux.org/packages/gahshomar/).