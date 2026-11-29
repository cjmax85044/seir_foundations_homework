## Notes for VPC Lab

I created the VPC according to the homework notes.

I created three new EC2s using the script based on seir_ec2_userdata.sh.

The way I assigned the different AZ's is based and the information in the EC2. In the Launch wizard for the new EC2s I edited the Networking section and changed the VPC and IP which I captured in screenshot called choose_vpc_subnet.jpg. So each time I choose a different IP range among the Public options. This will be dependent on which VPC chosen. And I also chose to enable automatic IP assignment in this section.