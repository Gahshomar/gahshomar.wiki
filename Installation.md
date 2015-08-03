# Note
The installation has been moved to the wiki since it can be different in every operating system.
If you have installed this application in your system successfully please add the instructions to this page.

Although packages are preferred when installing a new application but the author cannot simply provide a package for every distribution. Hence, contribution of packages are extremely welcomed and will be added to the release page. If you want to create a package for a distribution, please take a look at the Arch Linux [package](https://aur.archlinux.org/packages/gahshomar/) which is maintained by the original author.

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
If you are using Arch Linux, you can install `Gahshonar` using the aur [package](https://aur.archlinux.org/packages/gahshomar/).

# Ubuntu (14.04 and above)
Please use the ppa available at: [launchpad](https://launchpad.net/~183-amir/+archive/ubuntu/gahshomar)

    sudo apt-add-repository ppa:183-amir/gahshomar
    sudo apt-get update
    sudo apt-get install gahshomar

# RPM-based distros
Check out the releases page and see if there are some `.rpm` files attached.