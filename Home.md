== Build WebRTC for Raspberry (cross-compile) ==

 * Install Toolchain : 

        sudo git clone https://github.com/raspberrypi/tools.git /opt/rpi-tools
        cd /opt/rpi-tools/arm-bcm2708/gcc-linaro-arm-linux-gnueabihf-raspbian-x64/arm-linux-gnueabihf/libc
        wget http://mirrordirectortest.raspbian.org/raspbian/pool/main/a/alsa-lib/libasound2-dev_1.0.25-4_armhf.deb
        ar p libasound2-dev_1.0.25-4_armhf.deb data.tar.gz | tar zx
        wget http://ftp.debian.org/debian/pool/main/p/pulseaudio/libpulse-dev_2.0-6.1_armhf.deb
        wget http://ftp.debian.org/debian/pool/main/n/nspr/libnspr4_4.9.2-1+deb7u2_armhf.deb
        wget http://security.debian.org/debian-security/pool/updates/main/n/nss/libnss3_3.14.5-1+deb7u4_armhf.deb
-------
        wget http://mirrordirector.raspbian.org/raspbian/pool/main/libx/libx11/libx11-dev_1.5.0-1+deb7u2_armhf.deb
        wget http://ftp.us.debian.org/debian/pool/main/x/x11proto-core/x11proto-core-dev_7.0.23-1_all.deb
        wget http://ftp.debian.org/debian/pool/main/libx/libxext/libxext-dev_1.3.1-2+deb7u1_armhf.deb
        wget http://ftp.debian.org/debian/pool/main/x/x11proto-xext/x11proto-xext-dev_7.2.1-1_all.deb
        wget http://security.debian.org/debian-security/pool/updates/main/libx/libx11/libx11-6_1.5.0-1+deb7u2_armhf.deb
        wget http://ftp.ca.debian.org/debian/pool/main/libx/libxcb/libxcb1_1.8.1-2+deb7u1_armhf.deb
        wget http://ftp.ca.debian.org/debian/pool/main/libx/libxau/libxau6_1.0.7-1_armhf.deb
        wget http://ftp.ca.debian.org/debian/pool/main/libx/libxdmcp/libxdmcp6_1.1.1-1_armhf.deb

 * Build : 

        cd
        mkdir webrtc
        cd webrtc
        export GYP_DEFINES="target_arch=arm arm_float_abi=hard clang=0 include_tests=0 use_x11=0 use_system_expat=0 os_bsd=1 use_udev=0 sysroot="
        export GYP_GENERATOR_OUTPUT='arm'
        export JAVA_HOME=/usr/lib/jvm/java-8-openjdk-amd64/

        fetch webrtc
        src/chromium/src/build/install-build-deps.sh --arm
        gclient runhook
        ninja -C src/$GYP_GENERATOR_OUTPUT/out/Release

== Build WebRTC for Raspberry (native) ==

    sudo apt-get install gsutil
    export GYP_DEFINES="clang=0" 
    export DEPOT_TOOLS_UPDATE=0
    fetch --no-history webrtc


