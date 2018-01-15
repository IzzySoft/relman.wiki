This page describes the [Installation](#installation) and [Configuration](#configuration) of relman.

### Installation
#### Installation methods
Depending on your system, there are several installation methods available. First and preferred over all others is the installation from the provided packages: In the IzzySoft [Apt Repository](https://apt.izzysoft.de/), you will find both RPM and Debian packages. They should be generic and not dependent on a specific Linux distribution - i.e. the RPM packages should install fine not only in RedHat, but also on SuSE and other distributions using the RedHat packaging system, and the Debian packages should be fine for any distribution using Debian packages (in fact, they are tested only with Ubuntu).

If you cannot use any of those packages, the next alternative is to use `make install`. As a last resort, you can try a manual install by copy the sources to the right place. Details follow:

#### Installation from packages
This is the most easy and also most convenient way. Best is to include the IzzySoft [Apt Repository](https://apt.izzysoft.de/) directly in your packaging system - which should work for APT (Debian) and YUM (RPM). Details on how to do this can be found on the [Repository Site](http://apt.izzysoft.de/). One of the big advantages will be that all dependencies should be resolved automatically, and you will never need to check for updates manually - they will be monitored by your packaging system then, and updates are installed when available. First-time installation then is as easy as entering `yum install relman` for RPMs, or `apt-get install relman` for the Debian package. Similarly a clean uninstallation can be handled, if necessary, using `yum remove relman` resp. `apt-get remove relman` (or even `apt-get remove --purge relman` to also remove the configuration files).

If you cannot include the repository into your packaging system, you still can download the RPM/Debian package from there and install it manually, e.g. by issuing the command `rpm -ivh relman*.rpm` resp. `dpkg -i relman*.deb`. This will however require you to also download and install the packages relman depends on - i.e. [debbuild](http://www.deepnet.cx/debbuild/). Updates then can be handled the same way. A clean uninstallation can be handled by those tools as well then: `rpm -e relman` resp. `dpkg -r relman` or `dpkg --purge relman`.

#### Installation using make
A first precondition is to have `debbuild` and `pkgmake` installed. Past installations showed that not all versions of the `debbuild` script seem to work with [pkgmake](https://github.com/pkgmake). You will find debbuild at http://www.deepnet.cx/debbuild/ (or in the SVN repository at https://secure.deepnet.cx/svn/debbuild/) - and `pkgmake` at the same place you found relman.

As soon as those preconditions are met, download and unpack the `.tar.gz` archive. After changing into the directory where you unpacked the tarball, you should find a file named `Makefile` there. In that directory, issue the command `make install` (which will install pkgmake into the `/usr/local` hierarchy) or `make DESTDIR=/usr install` (to install directly below `/usr`). Similarly, uninstallation can be done replacing "install" by "uninstall".

#### Manual installation
Only if none of the above methods work for you, you should do a manual installation. The crux with this is, that later on a uninstallation also has to be done manually - and you may forget some things then. However, here's what you need to do for a manual installation - after you solved the dependencies (i.e. installed `debbuild` and `pkgmake`) correctly:

Simply unpack the `.tar.gz` archive to where you want the application to be. Optionally copy the `version` file into the `/etc/relman`, and the `relman.conf` also there or to the `$HOME/.relman` directory and, also optionally, create yourself an alias to the `relman` executable, since it probably will not be in your `$PATH`.

This is the most simple way, and uninstallation is as easy as removing the installation directory. However, the man pages won't be found if you call `man relman`, and some other simple things maybe missing. So this method may be suited for a "first try" only.

### Variant 2
Basically you will do what `make install` would have done for you, after unpacking the `.tar.gz` archive:

 * copy the `relman` file to `/usr/local/bin` (or any other directory contained in your `$PATH`)
 * copy the `version` file to `/etc/relman/`
 * copy the `relman.conf` file and (optionally) the `*.dr` file(s) to either `/etc/relman/` or `$HOME/.relman`
 * copy the manpage files (`man/*` to the corresponding manpage directories (`/usr/man/man?/` or `/usr/local/man/man?/`, replace the question mark by the number the manfile carries)

This is a complete installation, so all things should work as intended - so this variant should be preferred over the first one (but not over the package or "make" installation!).
