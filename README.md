# etherlab-ethercat Debian packages

IgH EtherCAT Master kernel modules (DKMS), userspace library, development files,
and utilities packaged for Debian and Ubuntu (amd64 and arm64).

The configuration files and build commands are based on
[etherlab-ethercat-tools](https://aur.archlinux.org/packages/etherlab-ethercat-tools)
and [etherlab-ether-dkms](https://aur.archlinux.org/packages/etherlab-ethercat-dkms)
on Arch User Repository (AUR).

## Packages

This repository produces eight Debian packages from upstream IgH EtherCAT
releases:

| Package | Description |
|---------|-------------|
| `librtipc1` | RtIPC runtime library (`librtipc.so`) |
| `librtipc-dev` | RtIPC headers and development files |
| `libethercat1` | Userspace runtime library (`libethercat.so`) |
| `libethercat-dev` | Headers and development files (`ecrt.h`, pkg-config, CMake) |
| `libfakeethercat1` | FakeEtherCAT runtime library (`libfakeethercat.so`) |
| `libfakeethercat-dev` | FakeEtherCAT headers and development files |
| `ethercat` | CLI tools, configuration, systemd unit, udev rules |
| `ethercat-dkms` | Kernel module sources built on the target via DKMS |

Packages are independently installable. For a full EtherCAT master stack, install
`ethercat-dkms` and `ethercat` (plus runtime/dev as needed):

```bash
sudo apt install ./build/ethercat-dkms_*.deb ./build/ethercat_*.deb
```

Only `ethercat-dkms` requires the `dkms` package. Runtime and development
packages do not depend on DKMS.

## Build

### Dependencies

```bash
sudo apt update
sudo apt install -y devscripts debhelper dh-dkms dkms build-essential \
  autoconf automake libtool pkg-config fakeroot wget cmake g++ \
  zlib1g-dev libyaml-dev
```

For cross-building arm64 packages on an amd64 host:

```bash
sudo apt install -y crossbuild-essential-arm64
```

### Build all packages

```bash
git clone https://github.com/a1aw/etherlab-ethercat.git
cd etherlab-ethercat
make all
```

Native build on the host architecture (amd64 or arm64):

```bash
make clean && make all
```

Cross-build for arm64:

```bash
make clean && make all ARCH=arm64
```

Output `.deb` files are written to `build/`:

```bash
ls build/*.deb
# ethercat_1.6.8-3_amd64.deb
# ethercat-dkms_1.6.8-3_all.deb
# libethercat-dev_1.6.8-3_amd64.deb
# libethercat1_1.6.8-3_amd64.deb
# libfakeethercat-dev_1.6.8-3_amd64.deb
# libfakeethercat1_1.6.8-3_amd64.deb
# librtipc-dev_1.6.8-3_amd64.deb
# librtipc1_1.6.8-3_amd64.deb
```

Version bumps: edit `debian/changelog`, not the Makefile.

## Install

Full stack (kernel modules + tools):

```bash
sudo apt install ./build/ethercat-dkms_*.deb ./build/ethercat_*.deb
```

Development / CI (compile and link applications, no DKMS):

```bash
sudo apt install --no-install-recommends ./build/libethercat-dev_*.deb
gcc app.c $(pkg-config --cflags --libs libethercat) -o app
```

Use `--no-install-recommends` to avoid pulling in `ethercat-dkms` via
`ethercat Recommends: ethercat-dkms`.

Dry-run / simulation (no hardware master; requires [RtIPC](https://gitlab.com/etherlab.org/rtipc)):

```bash
export MY_LIB_LOCATION=/tmp/fake_lib64
mkdir -p "$MY_LIB_LOCATION"
ln -s /usr/lib/$(dpkg-architecture -qDEB_HOST_MULTIARCH)/libfakeethercat.so.1 \
  "$MY_LIB_LOCATION/libethercat.so.1"
export LD_LIBRARY_PATH="$MY_LIB_LOCATION"
export FAKE_EC_HOMEDIR=/tmp/FakeEtherCAT
mkdir -p "$FAKE_EC_HOMEDIR"
./my_application
```

See upstream [FakeEtherCAT documentation](https://docs.etherlab.org/ethercat/1.6/doxygen/libfakeethercat.html).
RtIPC is built directly from a pinned source archive verified by checksum; no
EtherLab OBS repository is required.

## License

Packaging files are licensed under the MIT License. Upstream IgH EtherCAT is
licensed under GPL-2.0 (kernel) and LGPL-2.1 (userspace). See `debian/copyright`.
