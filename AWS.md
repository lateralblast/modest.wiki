
AWS Packer Examples
-------------------

Using Packer to create an AWS config:

```
./modest.rb --action create --vm aws --name test-mode-ap-southeast3 --ami test-mode-ap-southeast --type packer --defaults --adminuser centos
```

Building a Packer AWS config:

```
./modest.rb --action build --vm aws --name test-mode-ap-southeast3 --ami test-mode-ap-southeast --type packer --defaults --adminuser centos
```

AWS Ansible Examples
---------------------

Using Ansible to create an AWS config:

```
./modest.rb --action create --vm aws --name test-mode-ap-southeast-4 --type ansible --defaults
```

Building an Ansible AWS config:

```
./modest.rb --action build --vm aws --name test-mode-ap-southeast-4 --type ansible
id=i-01908c329d0ae1e73 image=ami-28cff44b ip=13.54.64.247 dns=ec2-13-54-64-247.ap-southeast-2.compute.amazonaws.com status=running
```

AWS SDK Examples
----------------

AWS SDK functions use version 2 of the Ruby aws-sdk

Start AWS instance:

```
./modest.rb --action start --vm aws --id i-06971ae9b316be975
```

Stop AWS instance:

```
./modest.rb --action stop --vm aws --id i-06971ae9b316be975
```

List AWS instances:

```
./modest.rb --action list --vm aws --type instance
i-06971ae9b316be975 image=ami-f3625a90 ip=13.54.245.155 status=stopping
i-07e14f0bdfbdae8a5 image=ami-f3625a90 ip=13.55.5.173 status=running
```

List AMIs:

```
./modest.rb --action list --vm aws --type ami
test-mode-ap-southeast-2
```

Terminate an instance:

```
./modest.rb --action delete --vm aws --id i-07e14f0bdfbdae8a5
Information:	Terminating Instance ID i-07e14f0bdfbdae8a5
```

Terminate all instances:

```
./modest.rb --action delete --vm aws --type instance --id all
Information:	Terminating Instance ID i-05626f012181ce38a
Information:	Terminating Instance ID i-0a57f581e5103f6ac
Information:	Terminating Instance ID i-069cee5bffedcbfa9
Information:	Terminating Instance ID i-046dc5a8aca15e0ab
Information:	Terminating Instance ID i-029c410507ad51a0e
```

Create an instance from an AMI using it's name:

```
./modest.rb --action create --vm aws --name test-mode-ap-southeast-2
```

Create an AMI from an instance and name it:

```
./modest.rb --action create --vm aws --name test2-mode-ap-southeast-2 --id i-057f5cedb5505df38 --type ami
Information:	Created image ami-a9dde5ca with name 'test2-mode-ap-southeast-2' from instance i-057f5cedb5505df38
```

List snapshots:

```
./modest.rb --action list --vm aws --type snapshot
snap-45f31cba
snap-a6cfb038
snap-be05a62f
```

Connecting to an instance:

```
./modest.rb --action connect --vm aws --id i-0def696bcca9dd07b --keyfile ~/Documents/test.pem --adminuser centos
```

Upload a file to the default AWS S3 bucket:

```
./modest.rb --action upload --type bucket --file ~/Desktop/twocats.jpg
Information:  Uploading: '/Users/spindler/Desktop/twocats.jpg' with key: 'uploads/twocats.jpg' to bucket: 'mode.bucket'
```

Download a file from the default AWS S3 bucket:

```
./modest.rb --action download --type bucket --file ~/Downloads/twocats.jpg
Information:  Downloading: Key 'uploads/twocats.jpg' from bucket: 'mode.bucket' to file: '/Users/spindler/Downloads/twocats.jpg'
```

List AWS S3 buckets:

```
 ./modest.rb --action list --type bucket --vm aws
cf-templates-1e8d798fu47w5-ap-southeast-2 created=2016-12-20 04:34:01 UTC
lb.bucket.1 created=2014-10-07 05:12:41 UTC
mode.bucket created=2016-12-12 23:13:18 UTC
```

List AWS CF stacks:

```
./modest.rb --action list --type stack --vm aws
test-stack id=arn:aws:cloudformation:ap-southeast-2:XXXXXXXXXXXX:stack/test-stack/a1600be0-c66d-11e6-9f53-503f245c6ad9
           id=i-054961d255a451eb5 ip=13.54.250.173 dns=ec2-13-54-250-173.ap-southeast-2.compute.amazonaws.com az=ap-southeast-2a
```

Create AWS CF stack (accept defaults):

```
./modest.rb --action create --type stack --vm aws --name test --file https://s3-us-west-2.amazonaws.com/cloudformation-templates-us-west-2/EC2InstanceWithSecurityGroupSample.template --defaults
Information:  Creating AWS CloudFormation Stack 'test-mode-ap-southeast-2'
```

Get a public URL for a object in an AWS S3 bucket:

```
./modest.rb --action showurl --bucket mode.bucket --type public --key uploads/EC2InstanceWithSecurityGroupSample.template
https://s3-ap-southeast-2.amazonaws.com/mode.bucket/uploads/EC2InstanceWithSecurityGroupSample.template
```

List EC2 security groups:

```
./modest.rb --action list --type securitygroup
default desc="default VPC security group"
        rule=-1,, range=
launch-wizard-2 desc="launch-wizard-2 created 2016-12-09T13:59:26.466+11:00"
                rule=tcp,22,22 range=0.0.0.0/0
launch-wizard-3 desc="launch-wizard-3 created 2016-12-14T13:38:53.665+11:00"
                rule=tcp,22,22 range=0.0.0.0/0
launch-wizard-4 desc="launch-wizard-4 created 2016-12-15T09:52:36.575+11:00"
                rule=tcp,22,22 range=0.0.0.0/0
packer 5851b6f8-b526-ecda-d624-1b6fbd70288b desc="Temporary group for Packer"
                                            rule=tcp,22,22 range=0.0.0.0/0
test desc="test"
     rule=tcp,22,22 range=0.0.0.0/0
     rule=icmp,-1,-1 range=0.0.0.0/0
test-mode-ap-southeast-2 desc="Test Security Group"
                         rule=tcp,22,22 range=0.0.0.0/0
                         rule=icmp,-1,-1 range=0.0.0.0/0
workshop desc="Workshop"
```

Delete an EC2 security group:

```
./modest.rb --action delete --type securitygroup --group test2
```

Create an EC2 security group:

```
./modest.rb --action create --type securitygroup --group test2
```

Add an IP rule to an EC2 security group:

```
./modest.rb --action create --type iprule --group workshop --dir ingress --proto tcp --ports 22
Information:  Adding ingress rule to security group sg-4fa74528 (Protocol: tcp From: 22 To: 22 CIDR: 0.0.0.0/0)
```

Delete an IP rule from an EC2 security group:

```
./modest.rb --action delete --type iprule --group workshop --dir ingress --proto tcp --ports 22
Information:  Deleting ingress rule to security group sg-4fa74528 (Protocol: tcp From: 22 To: 22 CIDR: 0.0.0.0/0)
```


Detailed Packer AWS Examples
----------------------------

Creating a Packer AWS config:

```
./modest.rb --action create --vm aws --name test-mode-ap-southeast3 --ami test-mode-ap-southeast --type packer --verbose --defaults --adminuser centos
Information:	Setting target to vmware
Information:	Setting format to VMDK
Setting:	AWS AMI Name to test-mode-ap-southeast3
Information:	Setting admin user to centos
Information:	Runing in verbose mode
Information:	Setting clone name to
Information:	Answering yes to all questions (accepting defaults)
Information:	Setting console mode to text
Information:	Setting service name to _
Information:	Setting OS name to
Information:	Setting install service to _
Warning:	No MAC Address given
Information:	Generating MAC Address
Information:	Home directory /Users/spindler
Information:	Setting work directory to /Users/spindler/.mode
Information:	Setting temporary directory to /Users/spindler/.mode
Determining:	Default host IP
Executing:	sudo sh -c 'ifconfig en0 |grep inet |grep -v inet6'
Information:	Setting VM type to aws
Information:	Setting model to vmware
Information:	Found AWS AMI ID ami-f3625a90 for test-mode-ap-southeast
Information:	Processing value for name
Information:	Setting parameter name to aws
Information:	Processing value for access_key
Information:	Processing value for secret_key
Information:	Processing value for type
Information:	Setting parameter type to amazon-ebs
Information:	Processing value for region
Information:	Setting parameter region to ap-southeast-2
Information:	Processing value for ssh_username
Information:	Setting parameter ssh_username to centos
Information:	Processing value for ami_name
Information:	Setting parameter ami_name to test-mode-ap-southeast3
Information:	Processing value for user_data_file
Information:	Setting parameter user_data_file to /export/clients/packer/aws/test-mode-ap-southeast3/userdata.yaml
Information:	Processing value for source_ami
Information:	Setting parameter source_ami to ami-f3625a90
Information:	Processing value for instance_type
Information:	Setting parameter instance_type to t2.micro

Information:	Contents of file /export/clients/packer/aws/test-mode-ap-southeast3/userdata.yaml

#cloud-config
write-files:
- path: /etc/sudoers.d/99-requiretty
  permissions: 440
  content: |
    Defaults !requiretty

Removing:	File /export/clients/packer/aws/test-mode-ap-southeast3/test-mode-ap-southeast3.json
Executing:	rm /export/clients/packer/aws/test-mode-ap-southeast3/test-mode-ap-southeast3.json

Information:	Contents of file /export/clients/packer/aws/test-mode-ap-southeast3/test-mode-ap-southeast3.json

{
  "builders": [
    {
      "name": "aws",
      "type": "amazon-ebs",
      "access_key": "",
      "secret_key": "",
      "source_ami": "ami-f3625a90",
      "region": "ap-southeast-2",
      "instance_type": "t2.micro",
      "ssh_username": "centos",
      "ami_name": "test-mode-ap-southeast3",
      "user_data_file": "/export/clients/packer/aws/test-mode-ap-southeast3/userdata.yaml"
    }
  ]
}
```

Build Packer AWS config into AMI and instance:

```
./modest.rb --action build --vm aws --name test-mode-ap-southeast3 --ami test-mode-ap-southeast --type packer --verbose --defaults --adminuser centos
Information:	Setting target to vmware
Information:	Setting format to VMDK
Setting:	AWS AMI Name to test-mode-ap-southeast3
Information:	Setting admin user to centos
Information:	Runing in verbose mode
Information:	Setting clone name to
Information:	Answering yes to all questions (accepting defaults)
Information:	Setting console mode to text
Information:	Setting service name to _
Information:	Setting OS name to
Information:	Setting install service to _
Information:	Home directory /Users/spindler
Information:	Setting work directory to /Users/spindler/.mode
Information:	Setting temporary directory to /Users/spindler/.mode
Determining:	Default host IP
Executing:	sudo sh -c 'ifconfig en0 |grep inet |grep -v inet6'
Information:	Setting VM type to aws
Information:	Setting model to vmware
Information:	Making sure no existing Packer processes are running for test-mode-ap-southeast3
Information:	Building Packer Image /export/clients/packer/aws/test-mode-ap-southeast3/test-mode-ap-southeast3.json
Executing:	packer build /export/clients/packer/aws/test-mode-ap-southeast3/test-mode-ap-southeast3.json
Output:		aws output will be in this color.
Output:
Output:		==> aws: Prevalidating AMI Name...
Output:		    aws: Found Image ID: ami-f3625a90
Output:		==> aws: Creating temporary keypair: packer_58509626-0521-437a-97a3-63774127c720
Output:		==> aws: Creating temporary security group for this instance...
Output:		==> aws: Authorizing access to port 22 the temporary security group...
Output:		==> aws: Launching a source AWS instance...
Output:		    aws: Instance ID: i-0b0ed8f48a62f1001
Output:		==> aws: Waiting for instance (i-0b0ed8f48a62f1001) to become ready...
Output:		==> aws: Waiting for SSH to become available...
Output:		==> aws: Connected to SSH!
Output:		==> aws: Stopping the source instance...
Output:		==> aws: Waiting for the instance to stop...
Output:		==> aws: Creating the AMI: test-mode-ap-southeast3
Output:		    aws: AMI: ami-949da5f7
Output:		==> aws: Waiting for AMI to become ready...
Output:		==> aws: Terminating the source AWS instance...
Output:		==> aws: Cleaning up any extra volumes...
Output:		==> aws: Destroying volume (vol-03c1e404d3868c464)...
Output:		==> aws: Deleting temporary security group...
Output:		==> aws: Deleting temporary keypair...
Output:		Build 'aws' finished.
Output:
Output:		==> Builds finished. The artifacts of successful builds are:
Output:		--> aws: AMIs were created:
Output:
Output:		ap-southeast-2: ami-949da5f7
```

Connecting to an AWS instance:

```
./modest.rb --action connect --vm aws --id i-03e76f8477a46c33f --keyfile ~/Documents/test.pem --adminuser centos
The authenticity of host '13.55.40.19 (13.55.40.19)' can't be established.
ECDSA key fingerprint is SHA256:Mi9+W4Jlhjjfeaoq4MWc036C/TujglL92crZjfnKZlk.
Are you sure you want to continue connecting (yes/no)? yes
Warning: Permanently added '13.55.40.19' (ECDSA) to the list of known hosts.
[centos@ip-172-31-37-171 ~]$
```

Create a AWS CloudFormation Stack from a template in a bucket:

```
./modest.rb --action create --type stack --bucket mode.bucket --object uploads/EC2InstanceWithSecurityGroupSample.template --name test
Warning:  No Key Name given
Information:  Setting Key Name to test
Information:  Setting Key file to /Users/spindler/.ssh/aws/test-mode-ap-southeast-2.pem
Stack Name? [ test-mode-ap-southeast-2 ]
Instance Type? [ t2.micro ]
Key Name? [ test-mode-ap-southeast-2 ]
SSH Location? [ 0.0.0.0/0 ]
Template Location? [ https://s3-ap-southeast-2.amazonaws.com/mode.bucket/uploads/EC2InstanceWithSecurityGroupSample.template?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Credential=XXXXXXXXXXXXXXXXXXX%2F20161222%2Fap-southeast-2%2Fs3%2Faws4_request&X-Amz-Date=20161222T012112Z&X-Amz-Expires=900&X-Amz-SignedHeaders=host&X-Amz-Signature=eb82e2ab2e71ddf3ec4779ca9421c426508a15f1c475c7dd8ef74d2b18747e97 ]
Security Groups? [ -mode-ap-southeast-2 ]
Information:  Creating AWS CloudFormation Stack 'test-mode-ap-southeast-2'
Information:  Stack created with ID: arn:aws:cloudformation:ap-southeast-2:XXXXXXXXXXXX:stack/test-mode-ap-southeast-2/f31e77f0-c7e4-11e6-a303-5081eaa90811
```

