== Build WebRTC for Raspberry (cross-compile) ==

 * Install Toolchain : 

        sudo git clone https://github.com/raspberrypi/tools.git /opt/rpi-tools
        cd /opt/rpi-tools/arm-bcm2708/gcc-linaro-arm-linux-gnueabihf-raspbian-x64/arm-linux-gnueabihf/libc

        PKGLIST=()
        PKGLIST+=("main/a/alsa-lib/libasound2-dev_1.0.25-4_armhf.deb")
        PKGLIST+=("main/p/pulseaudio/libpulse-dev_2.0-6.1_armhf.deb")
        PKGLIST+=("main/n/nspr/libnspr4_4.9.2-1+deb7u2_armhf.deb")
        PKGLIST+=("main/n/nss/libnss3_3.14.5-1+deb7u4_armhf.deb")
        # because use_udev=0 doesnot remove the dependency
        PKGLIST+=("main/u/udev/libudev-dev_175-7.2_armhf.deb")
        # because use_x11=0 doesnot remove the dependency
        PKGLIST+=("main/libx/libx11/libx11-dev_1.5.0-1+deb7u2_armhf.deb")
        PKGLIST+=("main/x/x11proto-core/x11proto-core-dev_7.0.23-1_all.deb")
        PKGLIST+=("main/x/x11proto-xext/x11proto-xext-dev_7.2.1-1_all.deb")
        PKGLIST+=("main/libx/libxext/libxext-dev_1.3.1-2+deb7u1_armhf.deb")
        PKGLIST+=("main/libx/libx11/libx11-6_1.5.0-1+deb7u2_armhf.deb")
        PKGLIST+=("main/libx/libxext/libxext6_1.3.1-2+deb7u1_armhf.deb")
        PKGLIST+=("main/libx/libxcb/libxcb1_1.8.1-2+deb7u1_armhf.deb")
        PKGLIST+=("main/libx/libxau/libxau6_1.0.7-1_armhf.deb")
        PKGLIST+=("main/libx/libxdmcp/libxdmcp6_1.1.1-1_armhf.deb" )
        	  
        for pkg in ${PKGLIST[@]}
        do
        	echo ===$pkg===
        	wget -q http://mirrordirectortest.raspbian.org/raspbian/pool/${pkg} -O pkg.deb
        	for FILE in $(ar t pkg.deb)
        	do
        		case ${FILE} in
        			data.tar.gz) ar p pkg.deb ${FILE} | tar zx ;;
        			data.tar.xz) ar p pkg.deb ${FILE} | tar Jx ;;
        		esac
        	done
        done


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


