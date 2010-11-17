h3. Building a Windows binary on OpenSuse 11.3

Add the following repositories so you can install the mingw32 cross compiler toolchain and a few other required dependencies.

```text
sudo zypper ar http://download.opensuse.org/repositories/home:/pansenmann:/tomahawk/openSUSE_11.3/home:pansenmann:tomahawk.repo
sudo zypper ar http://download.opensuse.org/repositories/windows:/mingw:/win32/openSUSE_11.3/windows:mingw:win32.repo
sudo zypper ar http://download.opensuse.org/repositories/CrossToolchain:/mingw/openSUSE_11.3/CrossToolchain:mingw.repo
sudo zypper ar http://download.opensuse.org/repositories/KDE:/Qt/openSUSE_11.3/KDE:Qt.repo
sudo zypper ar http://download.opensuse.org/repositories/openSUSE:/11.3:/Contrib/standard/openSUSE:11.3:Contrib.repo
```

