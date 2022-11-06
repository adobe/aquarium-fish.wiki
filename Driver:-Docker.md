# Docker driver

Docker is relatively easy and quick way to run linux environments on any of your machines. It's
better to use Linux hosts (as it meant to be), but could also work well with Mac and Win docker
installations.

## Usage

To use the driver you need:
* Install Docker
* Create the image - [Aquarium Bait](https://github.com/adobe/aquarium-bait) will be the simplest way
* Run the Aquarium Fish node, create Label and send Application to receive the resource you want

NOTE: The images are not pulled from dockerhub, aquarium-fish uses distillated tar archives of the docker images to preserve the images tree.

## Configuration

Describes the driver options in the `drivers` section in the aquarium-fish config file:
```yaml
drivers:
  - name: docker
    cfg:
      docker_path: string  # Absolute path to the `docker` executable binary, located automatically if it's in PATH

      is_remote: bool  # In case the docker client does not use the local node resources

      images_path:    string  # Abs/rel path to the directory where images will be downloaded and located, by default `$CWD/fish_docker_images`
      workspace_path: string  # Abs/rel path to the directory where the disks will be placed, by default `$CWD/fish_docker_workspace`

      download_user:     string  # User used to download the images (from artifact storage), uses HTTP Basic Auth
      download_password: string  # Password for the user
```

## Label definition

Describes the available options of the driver label definition:
```yaml
definition:
  image: string  # Name of the main image in the `images` list to run
  images: map    # Contains the locations of images to use
    <name>: <url>
    ...
  resources:
    cpu:   uint  # Amount of CPUs (threads) required for the environment
    ram:   uint  # Amount of memory (in GB) required for the environment
    disks: map   # The disks to create/use in the VM
      <name>:          # The name of the disk file and label of the filesystem
        label: string  # Optional in case the label should be different from the disk name
        type:  string  # Filesystem type to format the new disk into, available: "dir", "hfs+", "exfat", "fat32"
        size:  uint    # The size of the disk (in GB), "dir" type will not restrict the amount of space for the resource
        reuse: bool    # Will mark this disk to stay after the resource is destroyed, WARN: can't be used by multiple containers for now

    # The modificators to simultaneous execution
    multitenancy: bool  # Tolerate to run along with the others
    cpu_overbook: bool  # Tolerate to CPU overbooking
    mem_overbook: bool  # Tolerate to RAM overbooking
```

## Examples:

* Create Label:
  * [example/create_label-docker-ubuntu2004-python3-ci.sh](../blob/main/example/create_label-docker-ubuntu2004-python3-ci.sh)
* Run application:
  * [example/run_application-docker-ubuntu2004-python3-ci.sh](../blob/main/example/run_application-docker-ubuntu2004-python3-ci.sh)