# AWS driver

AWS is the first cloud driver you can use with Aquarium Fish - now in addition to your local
resources you can borrow the resources from outside. It needs some additional preparation to
integrate those instances to your infrastructure to work similarly as the local envs, but sometimes
it worth it.

## Usage

To use the driver you need:
* Create the image - you can use regular AMI's provided by AWS, Aquarium Bait will support in [adobe/aquarium-bait#3](https://github.com/adobe/aquarium-bait/issues/3)
* Put the AWS driver configuration & credentials into the Fish config
* Run the Aquarium Fish node, create Label and send Application to receive the resource you want

## Configuration

Describes the driver options in the `drivers` section in the aquarium-fish config file:
```yaml
drivers:
  - name: aws
    cfg:
      region:     string  # The AWS EC2 region to use
      key_id:     string  # IAM role credential key id
      secret_key: string  # IAM role credential secret key

      account_ids: []string  # Trusted account IDs to filter vpc, subnet, sg, images, snapshots... Default is the same as creds account
      instance_tags: map     # Instance tags to use when this node provision them (to identify the node for example)
```

### Account configuration:

The account user should have access to EC2::Full and KMS::ListAliases. EC2 could be reduced down to a number of permissions but for that it's better to check the used requests in aws driver sources or use AWS IAM Access Advisor to remove unused permissions:
```
EC2::CreateImage            # Needed only to create images by Aquarium Bait
EC2::CreateKeyPair          # Needed only to create images by Aquarium Bait
EC2::CreateSnapshots
EC2::CreateTags
EC2::DeleteKeyPair          # Needed only to create images by Aquarium Bait
EC2::DescribeImages
EC2::DescribeInstances
EC2::DescribeRegions        # Needed only to create images by Aquarium Bait
EC2::DescribeSecurityGroups
EC2::DescribeSnapshots
EC2::DescribeSubnets
EC2::DescribeVolumes
EC2::DescribeVpcs
EC2::GetPasswordData        # Needed only to create images by Aquarium Bait
EC2::RunInstances
EC2::StopInstances          # Needed only to create images by Aquarium Bait
EC2::TerminateInstances
KMS::ListAliases
```

## Label definition

Describes the available options of the driver label definition:
```yaml
definition:
  image:          string  # EC2 AMI ID/Name (not a tag) you want to use as image for the instance
  instance_type:  string  # EC2 instance type, [AWS Instance Types](https://aws.amazon.com/ec2/instance-types/)
  security_group: string  # EC2 VPC Security group ID/Name (not a tag) to attach to the instance
  tags:           map     # EC2 Tags to add during instance creation
  encrypt_key:    string  # KMS Key ID or Alias in format "alias/<name>" for newly created disks

  userdata_format: string  # Empty if not needed or "json", "env", "ps1" to store the metadata in instance userdata field
  userdata_prefix: string  # Could be used with "env" or "ps1" format to add some prefix to each flattened key of the metadata

  requirements:
    cpu:     uint    # Amount of CPUs (threads), not used and defined in `instance_type`
    ram:     uint    # Amount of memory (in GB), not used and defined in `instance_type`
    network: string  # Empty, VPC ID, Subnet ID or Tag:Value of vpc/subnet, if empty - will use default VPC, if VPC - will use the underused subnet of it

    disks:   map     # Disks to create/use in the VM
      <path>:        # Path of the disk device, [AWS User Guide](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/device_naming.html)
        type:  string  # Disk type and additional data in format "<type>[:iops[:throughput]]", "gp3" by default
        label: string  # Additional tags in format "<tag_key>:<tag_value>,..." - empty by default
        size:  uint    # Size of the new disk (in GB), raw disk will be created
        clone: string  # Disk Snapshot ID/Tag:Value to use as a source disk
```
*NOTICE*: You can use names or tags where it's possible only if the owner is the same as the project for security reasons.

## Examples:

* Create Label:
  * [example/create_label-aws-ubuntu2004.sh](../blob/main/example/create_label-aws-ubuntu2004.sh)
* Run application:
  * [example/run_application-aws-ubuntu2004.sh](../blob/main/example/run_application-aws-ubuntu2004.sh)