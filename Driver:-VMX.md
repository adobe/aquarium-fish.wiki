# VMX driver

The driver was created to run virtual machines using VMware Fusion/Workstation solution. The killer
feature of it - that it allows the unified way to create VM image and run it on any kind of OS you
have and maintain the unified images library across all your local resources (lin/win/mac).

## Usage

To use the driver you need:
* Install VMware Fusion or Workstation
* Make sure it have the license configured and can run VM
* Create the image - [Aquarium Bait](https://github.com/adobe/aquarium-bait) will be the simplest way
* Run the Aquarium Fish node, create Label and send Application to receive the resource you want

## Configuration

Describes the driver options in the `drivers` section in the aquarium-fish config file:
```yaml
drivers:
  - name: vmx
    cfg:
      vmrun_path:        string  # Absolute path to the `vmrun` executable binary, located automatically if it's in PATH
      vdiskmanager_path: string  # Absolute path to the `vmware-vdiskmanager` exec binary, located automatically from vmrun_path

      images_path:    string  # Abs/rel path to the directory where images will be downloaded and located, by default `$CWD/fish_vmx_images`
      workspace_path: string  # Abs/rel path to the directory where the VM's and disks will be placed, by default `$CWD/fish_vmx_workspace`

      download_user:     string  # User used to download the images (from artifact storage), uses HTTP Basic Auth
      download_password: string  # Password for the user

      log_monitor: bool  # Enables monitoring of the vmware.log of VM and reset it on halt (needed if VM's are not behaving good on boot)
```

## Label definition

Describes the available options of the driver label definition:
```yaml
definition:
  image: string  # Name of the main image in the `images` list to run
  images: map    # Contains the locations of images to use
    <name>: <url>
    ...
  requirements:
    cpu:   uint  # Amount of CPUs (threads) required for the environment
    ram:   uint  # Amount of memory (in GB) required for the environment
    disks: map   # The disks to create/use in the VM
      <name>:          # The name of the disk file and label of the filesystem
        label: string  # Optional in case the label should be different from the disk name
        type:  string  # Filesystem type to format the new disk into, available: "hfs+", "exfat", "fat32"
        size:  uint    # The size of the disk (in GB)
        reuse: bool    # Will mark this disk to stay after the resource is destroyed, WARN: can't be used by multiple VMs for now
```

## Examples:

* Create Label:
  * [example/create_label-vmx-macos1015-xcode122-ci.sh](../blob/main/example/create_label-vmx-macos1015-xcode122-ci.sh)
  * [example/create_label-vmx-winserver2019-vs2019-ci.sh](../blob/main/example/create_label-vmx-winserver2019-vs2019-ci.sh)
* Run application:
  * [example/run_application-vmx-macos1015-xcode122-ci.sh](../blob/main/example/run_application-vmx-macos1015-xcode122-ci.sh)
  * [example/run_application-vmx-winserver2019-vs2019-ci.sh](../blob/main/example/run_application-vmx-winserver2019-vs2019-ci.sh)