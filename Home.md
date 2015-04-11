== Build WebRTC for Raspberry ==

    export GYP_CROSSCOMPILE=1
    export GYP_DEFINES="target_arch=arm arm_float_abi=hard clang=0 arm_neon=1"
    export GYP_GENERATOR_OUTPUT='arm'
    export JAVA_HOME=/usr/lib/jvm/java-8-openjdk-amd64/

    fetch webrtc
    src/chromium/src/build/install-build-deps.sh --arm
    src/chromium/src/chrome/installer/linux/sysroot_scripts/install-debian.wheezy.sysroot.py --arch=arm
    gclient runhook
    ninja -C src/$GYP_GENERATOR_OUTPUT/out/Release


