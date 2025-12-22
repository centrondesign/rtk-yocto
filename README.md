# rtk-yocto
Build Yocto image for Realtek SoC for Centron Design boards

# Yocto requirement
Reference https://docs.yoctoproject.org/5.0.14/ref-manual/system-requirements.html

# Install repo
	mkdir -p ~/.bin
	PATH="${HOME}/.bin:${PATH}"
	curl https://storage.googleapis.com/git-repo-downloads/repo > ~/.bin/repo
	chmod a+rx ~/.bin/repo

# Use repo to checkout source
	repo init -u https://github.com/centrondesign/rtk-yocto.git -b main
	repo sync

# Build
	cd rtk-yocto
	TEMPLATECONF=meta-rtk/conf/templates/default source oe-init-build-env ../build

meta-rtk/conf/templates/default/local.conf.sample set MACHINE ??= "ct1832", change it to "ct1833" for CT1833 board in build/conf/local.conf before build image

	bitbake core-image-weston
