== Build WebRTC for Raspberry (cross-compile) ==

    export GYP_DEFINES="target_arch=arm arm_float_abi=hard clang=0 include_tests=0 use_x11=0 use_system_expat=0 sysroot="
    export GYP_GENERATOR_OUTPUT='arm'
    export JAVA_HOME=/usr/lib/jvm/java-8-openjdk-amd64/

    fetch webrtc
    src/chromium/src/build/install-build-deps.sh --arm
    cd .../
    wget http://...libasound2-dev_1.0.25-4_armhf.deb
    ar p /var/cache/apt/archives/libasound2-dev_1.0.25-4_armhf.deb data.tar.gz | tar zx
    gclient runhook
    ninja -C src/$GYP_GENERATOR_OUTPUT/out/Release

== Build WebRTC for Raspberry (native) ==

    sudo apt-get install gsutil
    export GYP_DEFINES="clang=0" 
    export DEPOT_TOOLS_UPDATE=0
    fetch --no-history webrtc


