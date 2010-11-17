## Building a Windows binary on OpenSuse 11.3

Add the following repositories so you can install the mingw32 cross compiler toolchain and a few other required dependencies:
```text
sudo zypper ar http://download.opensuse.org/repositories/home:/pansenmann:/tomahawk/openSUSE_11.3/home:pansenmann:tomahawk.repo
sudo zypper ar http://download.opensuse.org/repositories/windows:/mingw:/win32/openSUSE_11.3/windows:mingw:win32.repo
sudo zypper ar http://download.opensuse.org/repositories/CrossToolchain:/mingw/openSUSE_11.3/CrossToolchain:mingw.repo
sudo zypper ar http://download.opensuse.org/repositories/KDE:/Qt/openSUSE_11.3/KDE:Qt.repo
sudo zypper ar http://download.opensuse.org/repositories/openSUSE:/11.3:/Contrib/standard/openSUSE:11.3:Contrib.repo
```

Update your system afterwards:
```text
sudo zypper dup
```

Install the required packages:
```text
sudo zypper install cmake libqt4-devel cross-mingw-w32api mingw32-filesystem mingw32-cross-gcc mingw32-cross-gcc-c++ mingw32-cross-pkg-config mingw32-libqt4-devel mingw32-taglib-devel mingw32-libgloox-devel mingw32-libechonest-devel mingw32-liblastfm-devel mingw32-libqjson-devel mingw32-boost-devel mingw32-libvorbis-devel mingw32-libgloox mingw32-taglib mingw32-libechonest mingw32-libqjson mingw32-libvorbis mingw32-liblastfm mingw32-cross-binutils kdewin-png2ico 
```
