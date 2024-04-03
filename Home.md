Welcome to the shakey-table wiki! Currently being used for note keeping.

# List of required Debian packages
The following Debian packages are required for this program to build and run on a rpi5:
* `linux-libc-dev`
* `libi2c-dev`

Non-repo installs required:
* `libgpiod` v2 is required. However, the version on the Debian Bookworm repo as of 03.03.2024 is v1.6.3 (despite the package name being `libgpiod2`). This must be installed from source. `git clone git://git.kernel.org/pub/scm/libs/libgpiod/libgpiod.git` ([repo link](https://git.kernel.org/pub/scm/libs/libgpiod/libgpiod.git/)) and follow the `README` instructions. The advised options to pass to the `autogen.sh` script are `--enable-tools=yes` (probably not necessary unless you want the command line tools) and `--enable-bindings-cxx` (since this is a C++ program). Note that to build with C++ bindings, the `autoconf-archive` package is required (this can be easily `apt install`'d from the Debian repos). You may also need to install `libtool`.
* As of the latest kernel on 2024-04-03 (6.6.21-v8-16k+) on the Pi 5, this patch is required for PWM to work through the sysfs interface: [https://github.com/raspberrypi/linux/pull/6026](https://github.com/raspberrypi/linux/pull/6026). Install using `sudo rpi-update pulls/6026`. See [https://forums.raspberrypi.com/viewtopic.php?t=359251](https://forums.raspberrypi.com/viewtopic.php?t=359251), particularly the [post by neuralassembly](https://forums.raspberrypi.com/viewtopic.php?p=2202349#p2202349) and onwards.