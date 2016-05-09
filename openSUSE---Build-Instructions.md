# Installing Dependencies

     sudo zypper in gcc-c++ libqt5-qttools-devel libqt5-qtbase-devel libqt5-qtsvg-devel libQt5WebKitWidgets-devel libechonest-qt5-devel


# Compiling Tomahawk

     git clone git://github.com/tomahawk-player/tomahawk.git
     mkdir tomahawk/build && cd tomahawk/build
     cmake ..
     make
     ./tomahawk