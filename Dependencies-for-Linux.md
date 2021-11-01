### Download all required files for build ###

# Ubuntu required packages

## download all required files
      $ sudo apt-get install git gnupg flex bison libgoogle-perftools-dev libtcmalloc-minimal4 \
      libgoogle-perftools4 build-essential zip curl gcc-multilib g++-multilib \
      libc6-dev-i386 lib32ncurses5-dev libncursesw5-dev x11proto-core-dev libx11-dev lib32z1-dev \
      libgl1-mesa-dev libxml2-utils xsltproc unzip curl flex git libncurses5-dev libsdl1.2-dev \
      libxml2 squashfs-tools xsltproc zip zlib1g-dev lib32readline-dev g++-multilib gcc-multilib \
      lib32ncurses5-dev lib32z1-dev openjdk-11-jdk openjdk-8-jdk ccache bc gperf imagemagick liblz4-tool \
      libssl-dev libwxgtk3.0-dev lzop pngcrush rsync schedtool python
  

## For Ubuntu versions older than 16.04 (xenial), substitute:
    libwxgtk3.0-dev → libwxgtk2.8-dev

## For ubuntu 20.04 LTS
    libwxgtk3.0-dev → libwxgtk3.0-gtk3-dev

## For Ubuntu versions like 19.04
    sudo apt install libtinfo5 libncurses5

## To fix GnuTLS recv error
    gnutls-bin

# ArchLinux required packages

    sudo pacman -Sy base-devel multilib-devel gcc repo git gnupg gperf sdl wxgtk2 squashfs-tools curl ncurses zlib schedtool perl-switch zip unzip \
    libxslt bc rsync ccache lib32-zlib lib32-ncurses lib32-readline lzop pngcrush imagemagick libxml2 lz4 wxgtk3 mesa libx11 libxslt fontconfig \
    lib32-zlib


# To install ncurses
    gpg --keyserver keyserver.ubuntu.com --recv-keys 702353E0F7E48EDB
    yay -S ncurses5-compat-libs