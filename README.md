# Coming Soon: instructions for building lindroid in the lineageOS-24.0 tree

# Original content follows
# Lineage buildscripts
========================

First I recommend checking the official LineageOS wiki instructions for building for hiphi here to see what are the dependencies and how to install them
https://wiki.lineageos.org/devices/hiphi/build

Also please note that repopick.sh isn't always updated. Please check LineageOS Gerrit in case there is changes to repopick topics.

Starting from zero:
---------
    # cd into your ROM's folder (IE, from scratch I would mkdir -p ~/android/lineage-24.0 && cd ~/android/lineage-24.0)
    repo init -u https://github.com/LineageOS/android.git -b lineage-24.0 --git-lfs
    mkdir -p .repo/local_manifests
    curl https://raw.githubusercontent.com/motorola-sm8450-devs/local_manifests/lineage-24.0/motorola-common.xml > .repo/local_manifests/motorola-common.xml
    curl https://raw.githubusercontent.com/motorola-sm8450-devs/local_manifests/lineage-24.0/motorola-sm8475.xml > .repo/local_manifests/motorola-sm8475.xml
    repo sync

If you've already synced Lineage-Sources:
----------
    # cd into your ROM's folder
    mkdir -p .repo/local_manifests
    curl https://raw.githubusercontent.com/motorola-sm8450-devs/local_manifests/lineage-24.0/motorola-common.xml > .repo/local_manifests/motorola-common.xml
    curl https://raw.githubusercontent.com/motorola-sm8450-devs/local_manifests/lineage-24.0/motorola-sm8475.xml > .repo/local_manifests/motorola-sm8475.xml

Building
----------
    . /build/envsetup.sh
    lunch lineage_hiphi-cp2a-userdebug (or -user or -eng, and cp2a may change with maturity of the lineageOS repo)
    m bacon

RAM hogging tips: use zram. add swap on an SSD if you must. sudo apt purge fwupd systemd-oomd
fwupd interferes with fastboot and systemd-oomd does not respect traditional OOM limters and regularly nukes your build terminal without getting close to exceeding available "memory" 
android 17 seems to be able to gobble over 70GB "memory" at peak graphing and packaging.
