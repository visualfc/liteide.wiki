# LiteIDE FAQ

## Qt Version
* 4.7.4
* 4.8.4
* 5.0.1 or high

## Install QtSDK
<http://qt-project.org/>

## Build and deploy

### MacOS X
    cd liteide/build
    export QTSDK=$HOME/Qt5.0.2/5.0.2/clang_64
    ./build_osx.sh
    ./deploy_osx_qt5.sh

### Windows
    cd liteide/build
    set QTDIR=C:\Qt\4.7.4
    set MINGWDIR=C:\Qt\qtcreator-2.4.1\mingw
    build_mingw.cmd
    deploy_qt4_webkit.cmd    

### Linux
    cd liteide/build
    set QTDIR=$HOME/QtSDK/474/gcc
    ./build_linux.sh
    ./deploy_linux_qt4.sh