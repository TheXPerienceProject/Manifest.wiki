### Download all required files for build ###

# download all required files
      $ sudo apt-get install git-core gnupg flex bison libgoogle-perftools-dev libtcmalloc-minimal4 libgoogle-perftools4 \ 
      build-essential zip curl zlib1g-dev gcc-multilib g++-multilib libc6-dev-i386 \
      lib32ncurses5-dev x11proto-core-dev libx11-dev lib32z-dev ccache \
      libgl1-mesa-dev libxml2-utils xsltproc unzip \
      curl flex git  libesd0-dev liblz4-tool libncurses5-dev \
      libsdl1.2-dev libwxgtk3.0-dev libxml2 \
      schedtool squashfs-tools xsltproc zip zlib1g-dev lib32readline6-dev \
      g++-multilib gcc-multilib lib32ncurses5-dev lib32z1-dev openjdk-11-jdk
  
# In ubuntu 18.04 these files can't be found
      maven pngcrush libesd0-dev liblz4-tool libwxgtk3.0-dev lzop schedtool

# maybe in some servers you need bc so do
      $ sudo aptitude install bc
