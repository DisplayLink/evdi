# evdi kernel module
When installing DisplayLink software using the provided installer or via distro-provided scripts some required configuration is written. When working with the module manually that configuration will not be created automatically.
This is are various settings fixing issues with compositors (XServer, Gnome/Wayland) likely to cause failure of evdi to discover external DisplayLink devices and lead to much confusion.

See the shell script `dkms_install.sh` and its `evdi_add_mod_options()` function for the steps required.

In summary:

  1. Configure module options such as `initial_device_count`
  2. Auto-load the module

## Module options

The module defaults to `initial_device_count=0`. The installer sets the count
to `4` when it creates `/etc/modprobe.d/evdi.conf`. It leaves an existing file
unchanged. The optional `softdep` line depends on the system.

```
options evdi initial_device_count=4
softdep evdi pre: drm_kms_helper i915
```

Some X servers enumerate GPUs only at startup and can crash if a GPU is added
later. Preallocating four virtual DRM devices works around this. The `softdep`
line asks modprobe to load the primary GPU driver before EVDI.

If EVDI loads in the initramfs, the boot splash can see these devices before
any monitor is attached. A connector can have an empty EDID until a client
supplies monitor data and the connector is probed. Check the current setting
in `/sys/module/evdi/parameters/initial_device_count` and the options included
in the initramfs. Setting the count to `0` still allows devices to be created
on demand but removes the X server workaround.

## Auto-loading the module
The  `dkms_install.sh` adds the auto-load config in `/etc/modules-load.d/` when it exists. For hosts without systemd the convention for loading modules at start-up is via an entry in `/etc/modules`. `modules-load.d` usually has a symbolic link to this file.

Adding `evdi` to `/etc/modules` enables system to load the driver on boot time.

## Usage
Evdi driver is a kernel space driver that adds virtual displays to Linux. It is primarily used by proprietary user-space DisplayLink [driver](https://www.synaptics.com/products/displaylink-graphics/downloads/ubuntu) which provides DisplayLink [device](https://www.synaptics.com/products/displaylink-graphics/displaylink-products) enumeration and control.

Alternatively `pyevdi` bindings are provided for other applications or one can manually add outputs with:
```
# echo 1 > /sys/devices/evdi/add
```
and confirm with:
```
$ cat /sys/devices/evdi/count
```
and when in an Xorg session:
```
$ xrandr --listproviders
Providers: number : 2
Provider 0: id: 0x43 cap: 0x9, Source Output, Sink Offload crtcs: 3 outputs: 2 associated providers: 5 name:modesetting
Provider 1: id: 0x789 cap: 0x2, Sink Output crtcs: 1 outputs: 1 associated providers: 1 name:modesetting
```
Here `Provider 1` is the new output and if things work correctly a new output should appear:
```
$ xrandr --query
...
DVI-I-1-1 disconnected (normal left inverted right x axis y axis)
```
Once a monitor is detected the resolutions will be reported and GUI tools that manage displays should update to show the newly connected display.
