Ready-to-use packages for Wine Staging are available for a variety
of different Linux distributions directly for download. Just follow the
instructions below to install it (and all required dependencies).
If your distribution is not listed below, feel free to add a feature request -
if the demand is high enough we might consider packaging it for additional
distributions. Alternatively, you can compile Wine Staging as described on our
Packaging [[site|Packaging#compiling-wine-staging]].

**Remark:** For historical reasons and to allow testing of Staging and
non-Staging Wine versions in parallel the packages will be installed
to `/opt/wine-staging/` unless stated otherwise. If you want to use
Wine Staging as your main wine version without having to type the full
path each time, it is recommended to install a `wine-staging-compat`
package which will provide compatibility symlinks. Currently such compatibility
packages are available for Ubuntu/Debian and ArchLinux.

Distributions
=============
* Linux
  * [Arch Linux](#-arch-linux)
  * Debian
    * [Jessie/Stretch/Sid](#-debian-jessiestretchsid)
    * [Wheezy](#-debian-wheezy)
  * [Fedora](#-fedora)
  * Gentoo
    * [Portage](#-gentoo-portage)
    * [Layman](#-gentoo-layman)
  * [Linux Mint](#-ubuntulinux-mint)
  * [Mageia 4/5](#-mageia-45)
  * [OpenSUSE](#-opensuse)
  * [Ubuntu](#-ubuntulinux-mint)
* [Mac OS X](#mac-os-x)


[[images/distros/arch.png]] Arch Linux
--------------------------------------
Arch Linux provides Wine Staging in the official multilib repositories. You can install the package using:
```
$ sudo pacman -Syu wine-staging
```
Unlike our previously self created wine-staging package, the official package installs all files under `/usr` and therefore conflicts with other wine versions. If you upgrade from our packages, you might run into package conflicts or wonder why there are no files under /opt/wine-staging any more. If you want to keep Wine Staging under `/opt`, you need to switch to our new `wine-staging-opt` package as described below.

As a first step you have to import the key for our repository, and set the
trust level to trusted:
```
$ sudo pacman-key -r E49CC0415DC2D5CA
$ sudo pacman-key --lsign-key E49CC0415DC2D5CA
```

Afterwards you have to add the following lines to `/etc/pacman.conf`:
```
[pipelight]
Server = https://repos.wine-staging.com/arch/$arch
```

Now you can install Wine Staging directly using `pacman`:
```
$ sudo pacman -Syu wine-staging-opt
```

For more information about how to use Wine Staging please refer to our [[Usage]] Wiki page.


[[images/distros/debian.png]] Debian Jessie/Stretch/Sid
-----------------------------------------------
*(Instructions for Debian Wheezy can be found below)*

In order to install i386 packages on a 64-bit system, you have to run the
following command as a first step:
```
$ sudo dpkg --add-architecture i386
```

Afterwards import the key for our repository:
```
$ wget https://repos.wine-staging.com/Release.key
$ sudo apt-key add Release.key
```

And add our repository at the end of your `/etc/apt/sources.list` file:
```
# For Debian Jessie add the following line:
deb https://repos.wine-staging.com/debian/ jessie main

# For Debian Stretch this one:
deb https://repos.wine-staging.com/debian/ stretch main

# And for Debian Sid this one:
deb https://repos.wine-staging.com/debian/ sid main
```

Afterwards update the package cache and install it:
```
$ sudo apt-get update
$ sudo apt-get install wine-staging
```

If you want to avoid typing the full path each time you can additionally
install the `wine-staging-compat` package which provides compatibility symlinks:
```
$ sudo apt-get install wine-staging-compat
```

For more information about how to use Wine Staging please refer to our [[Usage]] Wiki page.


[[images/distros/debian.png]] Debian Wheezy
-------------------------------------------
In order to install i386 packages on a 64-bit system, you have to run the
following command as a first step:
```
$ sudo dpkg --add-architecture i386
```

Afterwards import the key for our repository:
```
$ wget http://download.opensuse.org/repositories/home:/DarkPlayer:/Pipelight/Debian_7.0/Release.key
$ sudo apt-key add Release.key
```

And add our repository at the end of your `/etc/apt/sources.list` file:
```
# For Debian Wheezy add the following line:
deb http://download.opensuse.org/repositories/home:/DarkPlayer:/Pipelight/Debian_7.0/ ./
```

Afterwards update the package cache and install it:
```
$ sudo apt-get update
$ sudo apt-get install wine-staging
```

If you want to avoid typing the full path each time you can additionally
install the `wine-staging-compat` package which provides compatibility symlinks:
```
$ sudo apt-get install wine-staging-compat
```

For more information about how to use Wine Staging please refer to our [[Usage]] Wiki page.


[[images/distros/fedora.png]] Fedora
------------------------------------
**Note:** At the moment Fedora ships Wine Staging as the default version. There
should be no need to use this packages, except support is removed again in the
future, or the version provided by Fedora is not new enough. Check with
`wine --version` and `wine --patches` to find out if your version has any patches
applied or not. When the version already ends with ` (Staging)` there is no need
to do anything and you can use Wine Staging out of the box.

The version provided in our own Fedora repository will install to `/usr/bin/wine`
and replaces the regular Wine version. It is not possible to have both our version
and the one officially provided by Fedora installed at the same time.

As a first step you have to add the repository - this step depends on the
Fedora version you're using.

| Fedora version  | Patch component |
| --------------- | --------------- |
| Fedora 18       | `/Fedora_18/`   |
| Fedora 19       | `/Fedora_19/`   |
| Fedora 20       | `/Fedora_20/`   |

The following commandline is an example for Fedora 19, for a different version
just replace the path component according to the table above:
```
$ sudo wget http://download.opensuse.org/repositories/home:/DarkPlayer:/Pipelight/Fedora_19/home:DarkPlayer:Pipelight.repo -O /etc/yum.repos.d/pipelight.repo
```

Afterwards run the following command to install the package:
```
$ sudo yum install wine-staging
```

For more information about how to use Wine Staging please refer to our [[Usage]] Wiki page.


[[images/distros/gentoo.png]] Gentoo (Portage)
----------------------------------------------
In current versions of Wine all Staging features can be easily enabled by selecting
the "staging" USE flag and (re)compiling the Wine version. Please note that the USE
flag was renamed some time ago, in older Wine versions a similar functionality is
available with the "pipelight" USE flag.

```
# echo "app-emulation/wine staging" >> /etc/portage/package.use
# emerge -av app-emulation/wine
```

For more information about how to use Wine Staging please refer to our [[Usage]] Wiki page.

[[images/distros/gentoo.png]] Gentoo (Layman)
---------------------------------------------
Wine is also available via the wine-overlay `https://github.com/NP-Hardass/wine-overlay`
which is managed by a gentoo user, NP-Hardass. The ebuilds available in this
overlay feature a number of bugfixes and improved dependency handling. This
overlay also provides bleeding edge wine support, including a fully functional
live ebuild. Any bugs regarding the ebuild should be filed on the [wine-overlay
Github issue tracker](https://github.com/NP-Hardass/wine-overlay/issues).

These instructions assume that you have a functional layman setup.  If you do
not have layman setup, see [Gentoo Wiki: Layman](http://wiki.gentoo.org/wiki/Layman)

Once you have layman working, you want to fetch and add `wine-overlay`.
```
# layman -o https://raw.githubusercontent.com/NP-Hardass/wine-overlay/master/overlay.xml -f -a wine-overlay
```
The ebuilds in `wine-overlay` have several USE flags of note:
* `staging` enables Wine Staging
* `pipelight` enables Pipelight support
* `s3tc` enables S3 Texture Compression
* `pulseaudio` enables PulseAudio support

Once you've chosen your USE flags, let's tell Portage, and emerge.  For example:
```
# echo "app-emulation/wine staging pipelight" >> /etc/portage/package.use
# emerge -av app-emulation/wine::wine-overlay
```

For more information about how to use Wine Staging please refer to our [[Usage]] Wiki page.

[[images/distros/mageia.png]] Mageia 4/5
----------------------------------------
As a first step please add the key for our repository
```
# wget https://repos.wine-staging.com/Release.key
# rpm --import Release.key
```

If you're using a 32-bit version of Mageia just add the repository
for 32-bit packages:
```
# If you are using 32-bit Mageia 4
$ sudo urpmi.addmedia "Wine Staging 32-bit" https://repos.wine-staging.com/mageia/4/i586/

# If you are using 32-bit Mageia 5
$ sudo urpmi.addmedia "Wine Staging 32-bit" https://repos.wine-staging.com/mageia/5/i586/
```

For a 64-bit version of Mageia you'll need both the 32-bit and the
64-bit repository:
```
# If you are using 64-bit Mageia 4
$ sudo urpmi.addmedia "Wine Staging 32-bit" https://repos.wine-staging.com/mageia/4/i586/
$ sudo urpmi.addmedia "Wine Staging 64-bit" https://repos.wine-staging.com/mageia/4/x86_64/

# If you are using 64-bit Mageia 5
$ sudo urpmi.addmedia "Wine Staging 32-bit" https://repos.wine-staging.com/mageia/4/i586/
$ sudo urpmi.addmedia "Wine Staging 64-bit" https://repos.wine-staging.com/mageia/4/x86_64/
```

Afterwards run the following commands to install the package:
```
$ sudo urpmi.update -a
$ sudo urpmi wine-staging
```

There is currently no compatibility symlinks package available yet for Mageia, so make sure
to type always the full path `/opt/wine-staging/bin/wine` in order to run Wine Staging.
For more information about how to use Wine Staging please refer to our [[Usage]] Wiki page.

[[images/distros/opensuse.png]] OpenSUSE
----------------------------------------
All the following steps have to be executed as root user. As a first step
you have to add the repository - this step depends on the openSUSE version
you're using.

| openSUSE version    | Path component          |
| ------------------- | ----------------------- |
| openSUSE 12.2       | `/openSUSE_12.2/`       |
| openSUSE 12.3       | `/openSUSE_12.3/`       |
| openSUSE 13.1       | `/openSUSE_13.1/`       |
| openSUSE 13.2       | `/openSUSE_13.2/`       |
| openSUSE Factory    | `/openSUSE_Factory/`    |
| openSUSE Tumbleweed | `/openSUSE_Tumbleweed/` |

The following commandline is an example for openSUSE 13.1, for a different
version just replace the path component according to the table above:
```
# zypper ar --refresh http://download.opensuse.org/repositories/home:/DarkPlayer:/Pipelight/openSUSE_13.1/home:DarkPlayer:Pipelight.repo
```

Afterwards just run the following commands to install it:
```
# zypper ref
# zypper install wine-staging
```

There is currently no compatibility symlinks package available yet for openSUSE, so make sure
to type always the full path `/opt/wine-staging/bin/wine` in order to run Wine Staging.
For more information about how to use Wine Staging please refer to our [[Usage]] Wiki page.


[[images/distros/ubuntu.png]] Ubuntu/Linux Mint
-----------------------------------------------
Please run the following commands from a terminal, one line after each other.
```
$ sudo add-apt-repository ppa:pipelight/stable
$ sudo apt-get update
$ sudo apt-get install --install-recommends wine-staging
```

If you want to avoid typing the full path each time you can additionally
install the `wine-staging-compat` package which provides compatibility symlinks:
```
$ sudo apt-get install wine-staging-compat
```

Mac OS X
-----------------------------------------------
Starting with Wine Staging 1.7.46 we provide prebuilt packages for Mac OS X 10.8+. Those packages should be considered as beta version for now. They contain only the Wine files including the native `winemac` driver (+ dependencies), but no graphical tools for Wine prefix management. For now it is necessary to manually download and install the new package on each new release. We might implement an auto updater in the future. 

In order to use the package, you first need to install [XQuartz](http://xquartz.macosforge.org/landing/) 2.7.7 or higher. This is necessary because various binaries are linked against libraries from the XQuartz package. 

To install Wine Staging simply grab the latest `.pkg` from our [repository](https://repos.wine-staging.com/macosx/i686/) and run the installer. The files will be placed under `/opt/wine-staging`. You may want to run `/opt/wine-staging/bin/wine --check-libs` after the installation to make sure that all necessary dependencies can be found (except libnetapi and libodbc which are not essential).

For more information about how to use Wine Staging please refer to our [[Usage]] Wiki page.