[[NAT Instance]]
A customized, pre-configured EC2 instance within a private subnet. This instance can reach the public internet from the private subnet to update. Gets more granular than the NAT Gateway with options like Port Forwarding
- Responsible for managing:
	- Security groups
	- operating system
	- Manual updates of software patches
- Bastion Host Capability
- Not highly available:
	- If the instance goes down, the private subnet loses internet connection.
	- Pair with an Auto Scaling Group across multiple AZs to make it more available.
	- Add scripts to user data make in more self sufficient