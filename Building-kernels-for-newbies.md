We need a Ubuntu pc or a vm ubuntu installed
Host: Ubuntu 20.04.2.0 LTS
Phone: Xiaomi Redmi Note 5 ai
Toolchain used: http://psndna88.ddns.net/snapdragon_llvm_clang_v12.0.2.tar.xz (extract and youoll get a 2 folder one is for arm 32 and other is arm64 clang)

Setup Build Environment My environment for build
sudo apt update && sudo apt full-upgrade -y && sudo apt install -y install git ccache automake flex lzop bison \ gperf build-essential zip curl zlib1g-dev zlib1g-dev:i386 \ g++-multilib python-networkx libxml2-utils bzip2 libbz2-dev \ libbz2-1.0 libghc-bzlib-dev squashfs-tools pngcrush \ schedtool dpkg-dev liblz4-tool make optipng maven libssl-dev \ pwgen libswitch-perl policycoreutils minicom libxml-sax-base-perl \ libxml-simple-perl bc libc6-dev-i386 lib32ncurses5-dev \ x11proto-core-dev libx11-dev lib32z-dev libgl1-mesa-dev xsltproc unzip gcc-arm-linux-gnueabihf gcc-aarch64-linux-gnu

Next , let us compile kernel

For our Redmi note 5 ai

git clone --depth=1 https://github.com/psndna88/AGNi_pureMIUI.git kernel ( kernel if folders name on home/your username/)
cd kernel (or open terminal inside the kernel folder via right click option)
copy the extracted toolchain on the compiler folder (create one ) inside the kernel folder (your forked kernel)
then copy this on your terminal
(toolchain = arm32)
export CROSS_COMPILE_ARM32=${PWD}/compiler/toolchain/bin/arm-linux-androideabi-
(toolchain = arm 64)
export CROSS_COMPILE=${PWD}/compiler/toolchain64/bin/aarch64-linux-android-   
CC=clang ( were using clang )
export ARCH=arm64 
export CLANG_TRIPLE=aarch64-linux-gnu
export COMPILEDIR=/out/
//start building the kerenl for your deivces
sh build_kernel.sh 
