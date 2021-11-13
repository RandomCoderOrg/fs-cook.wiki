## INTRODUCTION
fs-cooks uses debootstrap to pull core Linux packages, all implementations are developer-friendly and mostly kinda [udroid](https://github.com/RandomCoderOrg/ubuntu-on-android) centric (for now)

### filestructure
<hr>

#### Top-Level (1)
the top-level contains some example build scripts which are lightweight to build and beginning of directories
```
.
├── build-hirsute-raw.sh -> cook.sh
├── build-impish-raw.sh
├── cook.sh
├── core
├── out
├── plugins
├── README.md
└── setup.sh
```
here:
- **core**: contains binaries and different sources that used in the build process
- **out**: All the filesystem and tarball packages are created here
- **plugins**: contains scripts that combine core sources to make tarball building easy
<hr>

**important files/folders to notice**
###### `~/core/defaults`
defaults folder contains some heavy templates to build DE ready tarballs like mate,xfce4,kde
###### `~/plugins/envsetup`
contains functions that can be used for cmd line building and integrating in scripts
- useful functions in `envsetup`:

<kbd>do_mount()</kbd>: mounts the rootfs directories in recursive after checking is directories already mounted
> takes one argument: location of rootfs directorie

```bash
do_mount "/path/to/fs"
```

<kbd>do_debootstrap()</kbd> bootstraps linux to a directories of specified arch
```bash
do_debootstrap "out/udroid-test" "arm64"
```

###### TODO