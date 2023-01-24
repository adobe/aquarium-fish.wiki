The Aquarium cluster have a hidden gem - it's the internal processes which are executed on the background and hidden from eyes.

Let's check how Jenkins server requesting the Resource from cluster to execute workload on it and destroy afterwards:

[[img/Aquarium-jenkins_build_process.svg|alt=Aquarium - Jenkins build process]]

* **xcode12.2** - is the created label that uses macos1015-xcode122-ci image from [Aquarium Bait](https://github.com/adobe/aquarium-bait) packer specification [packer/macos1015/xcode122/ci.yml](https://github.com/adobe/aquarium-bait/blob/main/specs/vmx/macos1015/xcode122/ci.yml).
* **Application** - request to the cluster to allocate a resource with specifications stored in required label. It also contains additional metadata that can be used by the Resource.
* **Driver** - specified in Label and could implement any way to get the required Resource - for example can be a VM, Docker container, Cloud VM or even the hardware machine itself (to run the UI tests for example).

The election process is a part of the distributed Aquarium Fish system, which provides resilient method to choose the workload executor:

[[img/Aquarium_Fish-distributed_election_process.svg|alt=Aquarium Fish - Distributed election process]]
