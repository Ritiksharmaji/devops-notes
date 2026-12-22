# VPC and networking

GeeksforGeeks AWS tutorial — section 10. Notes are in my own words.

This section covers the network that everything else in AWS runs in. You build a VPC with public and private subnets, protect it, connect it to others, and reach private servers without opening them to the internet. Then you put servers behind Auto Scaling, a load balancer and a domain name, and learn to write all of it as code with CloudFormation. The labs are CLI commands that were checked for correct syntax, but not run in a real account; most of them are billable, so use the clean up at the end of each topic.

## Topics

- [x] What is a VPC, and CIDR basics → [`01-what-is-a-vpc.md`](01-what-is-a-vpc.md)
- [x] Creating a custom VPC → [`02-create-a-custom-vpc.md`](02-create-a-custom-vpc.md)
- [x] VPC networking components: ENI, Elastic IP, endpoints, flow logs → [`03-vpc-components.md`](03-vpc-components.md)
- [x] Security in a VPC, security group vs network ACL → [`04-security-in-a-vpc.md`](04-security-in-a-vpc.md)
- [x] VPC peering and Transit Gateway → [`05-vpc-peering-and-transit-gateway.md`](05-vpc-peering-and-transit-gateway.md)
- [x] Bastion hosts and reaching a private EC2 instance → [`06-bastion-and-private-access.md`](06-bastion-and-private-access.md)
- [x] Scaling EC2: how Auto Scaling works → [`07-ec2-auto-scaling.md`](07-ec2-auto-scaling.md)
- [x] Creating an Auto Scaling group → [`08-create-an-auto-scaling-group.md`](08-create-an-auto-scaling-group.md)
- [x] Amazon Lightsail → [`09-lightsail.md`](09-lightsail.md)
- [x] AWS CloudFormation → [`10-cloudformation.md`](10-cloudformation.md)
- [x] DNS basics → [`11-dns-basics.md`](11-dns-basics.md)
- [x] Amazon Route 53 → [`12-route-53.md`](12-route-53.md)
- [x] Load balancers: ALB, NLB, GWLB → [`13-load-balancers.md`](13-load-balancers.md)
- [x] Creating an Application Load Balancer with HTTPS → [`14-create-an-alb.md`](14-create-an-alb.md)

**Quick view / revision:** [`notes.md`](notes.md) — the whole section on one page, with practice questions.
