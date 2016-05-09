# Installing Dependencies

     sudo zypper in git-core cmake gcc-c++ libqt5-qttools-devel libqt5-qtbase-devel libqt5-qtsvg-devel libQt5WebKitWidgets-devel libechonest-qt5-devel boost-devel liblastfm-qt5-devel qtkeychain-qt5-devel quazip-qt5-devel attica-qt5-devel libqca-qt5-devel libgnutls-devel sparsehash-devel libtag-devel lucene++-devel libopenssl-devel websocketpp-devel vlc-devel

# Optional Dependencies
     sudo zypper in libjreen-qt5-devel telepathy-qt5-devel


# Compiling Tomahawk

     git clone git://github.com/tomahawk-player/tomahawk.git
     mkdir tomahawk/build && cd tomahawk/build
     cmake ..
     make
     ./tomahawk