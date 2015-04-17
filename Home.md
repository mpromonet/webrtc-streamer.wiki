== Build WebRTC for Raspberry ==

    export GYP_DEFINES="target_arch=arm arm_float_abi=hard clang=0 include_tests=0 sysroot=/"
    export GYP_GENERATOR_OUTPUT='arm'
    export JAVA_HOME=/usr/lib/jvm/java-8-openjdk-amd64/

    fetch webrtc
    src/chromium/src/build/install-build-deps.sh --arm
    gclient runhook
    #ln -s / src/chrome/installer/linux/debian_wheezy_arm-sysroot
    ninja -C src/$GYP_GENERATOR_OUTPUT/out/Release


