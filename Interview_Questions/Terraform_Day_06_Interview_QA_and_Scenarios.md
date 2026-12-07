# Terraform Day 06 -- Interview Questions, Answers and Scenarios

## Coverage

Private networking, NAT Gateway, Elastic IP, route tables, private EC2,
Security Group references, application/database tiers and multi-AZ AWS
architecture.

Answers are written in an interview-friendly style. Describe honestly
what you have practised versus what you have deployed in production.

------------------------------------------------------------------------

# Part 1 -- Technical interview questions and answers

## 1. What is a private subnet?

A private subnet is a subnet whose associated route table does not have
a direct route to an Internet Gateway. Instances in it are not directly
reachable from the internet through an IGW route. They may use a NAT
Gateway for outbound internet access.

## 2. What is the difference between a public and private subnet?

A public subnet has an associated route table with a route to an
Internet Gateway. A private subnet has no direct route to an IGW.
Public-facing resources are commonly placed in public subnets, while
application and database resources are commonly placed in private
subnets.

## 3. What is NAT?

NAT stands for Network Address Translation. It translates network
addresses so private resources can communicate with external
destinations without making those resources directly reachable through
unsolicited inbound internet connections.

## 4. What is a NAT Gateway?

A NAT Gateway is an AWS-managed service that allows instances in private
subnets to initiate connections to external destinations, such as the
internet. A public NAT Gateway is deployed in a public subnet and uses
an Elastic IP.

## 5. Where should we create a public NAT Gateway?

In a public subnet. The subnet needs a route to an Internet Gateway, and
the NAT Gateway must have an Elastic IP allocation.

## 6. Why does a public NAT Gateway need an Elastic IP?

The Elastic IP provides the public IPv4 address used by the NAT Gateway
for outbound communication with the internet.

## 7. Can a private EC2 instance access the internet?

Yes. If its subnet's route table sends internet-bound traffic to a NAT
Gateway, and the NAT Gateway's public subnet has a route to an IGW, the
instance can initiate outbound connections. It does not need its own
public IP for this path.

## 8. Can the internet directly initiate a connection to a private EC2 instance through NAT Gateway?

No. A NAT Gateway allows private instances to initiate outbound
connections and return traffic for those connections. It does not
provide unsolicited inbound internet access to private instances.

## 9. What is the difference between an Internet Gateway and a NAT Gateway?

An Internet Gateway provides internet connectivity for appropriately
addressed resources in a VPC when routing and security settings permit
it. A NAT Gateway allows private resources to initiate outbound
connections to external destinations without exposing them to
unsolicited inbound internet connections.

## 10. What is an Elastic IP?

An Elastic IP is a static public IPv4 address allocated to an AWS
account. It can be associated with supported AWS resources, including a
public NAT Gateway.

## 11. Why use separate public and private route tables?

They direct traffic differently. A public route table commonly sends
`0.0.0.0/0` to an IGW. A private route table commonly sends `0.0.0.0/0`
to a NAT Gateway when private instances need outbound internet access.

## 12. Can multiple private subnets use one NAT Gateway?

Yes. Multiple private subnets can route through one NAT Gateway. For
production resilience, a common design uses one NAT Gateway per AZ and
routes each AZ's private subnet through its local NAT Gateway.

## 13. What happens if a single NAT Gateway fails?

Private subnets that depend on it may lose outbound connectivity through
it. If private subnets in multiple AZs use one NAT Gateway, they share
that dependency. A NAT Gateway per AZ can reduce this cross-AZ
dependency.

## 14. What is multi-AZ deployment?

It means distributing resources across multiple Availability Zones in an
AWS Region to improve resilience and availability.

## 15. Does deploying resources in two AZs guarantee high availability?

No. Multi-AZ placement is one part of high availability. The
application, load balancing, health checks, data tier, capacity and
failover behavior must also be designed and tested.

## 16. What is a three-tier architecture?

It separates an application into presentation/web,
application/business-logic and data/database tiers.

## 17. How do you allow an application server to connect to a database securely?

Create separate Security Groups for the application and database. In the
database Security Group, allow the database port only from the
application Security Group. Do not expose the database port to the
internet.

## 18. Can a Security Group use another Security Group as the source?

Yes. A Security Group rule can reference another Security Group. This is
useful for controlling tier-to-tier communication without broad CIDR
ranges.

## 19. Does a Security Group reference create network connectivity by itself?

No. It controls allowed traffic at the network interface. The resources
also need a valid routing path, and the application must listen on the
correct port.

## 20. Can resources in private subnets communicate with each other?

Yes. Resources in the same VPC can communicate over private IP addresses
when routing, Security Groups and Network ACLs permit traffic.

## 21. How can an administrator connect to a private EC2 instance?

Common methods include AWS Systems Manager Session Manager, VPN/private
network connectivity, or a hardened bastion host. Session Manager can
avoid exposing SSH to the internet when the required IAM permissions,
agent and network connectivity are configured.

## 22. What is `map_public_ip_on_launch`?

It controls whether eligible instances launched in a subnet are
automatically assigned a public IPv4 address. It does not independently
make a subnet public; routing determines whether the subnet has a route
to an IGW.

## 23. What is `associate_public_ip_address` in an EC2 resource?

It controls whether a public IPv4 address is requested for the EC2
instance's primary network interface at launch, subject to AWS
configuration. A public address alone does not guarantee internet
connectivity.

## 24. Why should databases normally be placed in private subnets?

A database generally does not need direct inbound internet access.
Private subnets and Security Group restrictions reduce its exposure.

## 25. What is the difference between one NAT Gateway per VPC and one NAT Gateway per AZ?

A single NAT Gateway can serve multiple private subnets but creates a
shared dependency and may introduce cross-AZ traffic. One NAT Gateway
per AZ can improve AZ-level resilience and reduce cross-AZ routing, but
costs more.

------------------------------------------------------------------------

# Part 2 -- Scenario-based interview questions and answers

## Scenario 1: A private EC2 instance cannot download software updates. How do you troubleshoot?

**Answer:** 1. Confirm the NAT Gateway is available. 2. Confirm it is in
a public subnet. 3. Confirm it has an Elastic IP. 4. Confirm the public
subnet route table sends `0.0.0.0/0` to the IGW. 5. Confirm the private
subnet is associated with the intended private route table. 6. Confirm
the private route table sends `0.0.0.0/0` to the NAT Gateway. 7. Check
Security Group egress and Network ACL rules. 8. Check DNS and
operating-system configuration.

I would inspect the complete outbound path rather than broadly opening
network rules.

## Scenario 2: The NAT Gateway is available, but the private EC2 instance still cannot access the internet. What could be wrong?

**Answer:** The private subnet may not be associated with the correct
route table, or its default route may point to the wrong target. The NAT
Gateway's public subnet may lack a route to the IGW. I would also verify
the Elastic IP, egress rules, Network ACLs and DNS configuration.

## Scenario 3: Your database is accessible from the internet. How would you fix it?

**Answer:** I would check whether the database is configured for public
accessibility, inspect its subnet route tables and review its Security
Group inbound rules. I would place it in private subnets and allow the
database port only from the application-tier Security Group.

## Scenario 4: Your application EC2 instance is private. How can administrators connect to it?

**Answer:** I would prefer AWS Systems Manager Session Manager when the
required IAM role, SSM agent and network connectivity are available.
Other options include VPN/private connectivity or a hardened bastion
host. I would avoid opening SSH to the entire internet.

## Scenario 5: Your application is deployed in two AZs. One AZ fails. What happens?

**Answer:** If healthy redundant targets exist in the other AZ, a load
balancer can send traffic to them. The remaining AZ must have enough
capacity, and the data tier must also be resilient. Two-AZ deployment
alone does not automatically make the whole application highly
available.

## Scenario 6: The NAT Gateway in AZ-A fails. What happens to private instances in AZ-B?

**Answer:** It depends on their route table. If the AZ-B private subnet
routes through the NAT Gateway in AZ-A, its outbound internet
connectivity may be affected. A common resilient design creates a NAT
Gateway in each AZ and routes each private subnet through its local NAT
Gateway.

## Scenario 7: How would you restrict database access to only the application tier?

**Answer:** I would configure the database Security Group with an
inbound rule whose source is the application Security Group ID. For
example, allow TCP 3306 from the application Security Group for MySQL. I
would not allow database access from `0.0.0.0/0`.

## Scenario 8: A private EC2 instance has no public IP. Can it download packages from the internet?

**Answer:** Yes. Its subnet can route internet-bound traffic to a NAT
Gateway in a public subnet. The NAT Gateway uses its Elastic IP and the
public subnet's route to the IGW. The private instance can initiate
outbound connections without a public IP.

## Scenario 9: Your private EC2 instance can reach an IP address but cannot resolve domain names. What do you investigate?

**Answer:** I would investigate DNS resolution: VPC DNS support and
hostnames, the instance's resolver configuration, DHCP options and any
custom DNS settings. I would also confirm that the instance can reach
its configured DNS resolver. Internet routing alone does not guarantee
correct DNS configuration.

## Scenario 10: Your application server cannot connect to the database, even though the database Security Group references the application Security Group. What do you check?

**Answer:** 1. Correct database endpoint and port. 2. Database is
running and listening on that port. 3. A valid network route exists
between resources. 4. Database Security Group references the correct
application Security Group. 5. Application Security Group egress permits
the connection. 6. Network ACLs and host firewalls permit traffic. 7.
Database credentials and application configuration are correct.

A Security Group reference alone does not guarantee the service is
working.

## Scenario 11: Your organization wants to reduce NAT Gateway costs. What options would you investigate?

**Answer:** I would review traffic patterns and current AWS pricing. I
would consider VPC endpoints for supported AWS services so traffic to
those services does not need to traverse NAT. I would also review
whether every private subnet needs general internet access. I would not
remove required redundancy or security controls without understanding
the impact.

## Scenario 12: You have two private subnets in different AZs. Should both use one NAT Gateway?

**Answer:** They can, but it creates a shared dependency and may
introduce cross-AZ traffic. For production resilience, I would evaluate
one NAT Gateway per AZ and route each private subnet through its local
NAT Gateway. The design should balance availability, data transfer and
hourly costs.

## Scenario 13: A developer says the subnet is public because `map_public_ip_on_launch = true`. Is that correct?

**Answer:** No. That setting requests automatic public IPv4 assignment
for eligible instances. A subnet is considered public based on its
associated route table having a route to an IGW. Public addressing and
security rules are also required for direct IPv4 internet communication.

## Scenario 14: You need to deploy an application across two AZs. What components would you use?

**Answer:** I would create public and private subnets across at least
two AZs. An Application Load Balancer would span the public subnets and
send traffic to healthy application targets in private subnets. I would
configure appropriate Security Groups, health checks, capacity and a
resilient data tier.

## Scenario 15: A private subnet has a default route to NAT Gateway, but an administrator can still SSH into an instance from the internet. Is that expected?

**Answer:** Not through the NAT Gateway route. A NAT Gateway does not
allow unsolicited inbound connections from the internet to private
instances. I would investigate whether the instance has a public IP,
another network path, VPN or bastion route, or unexpected
routing/security configuration.

------------------------------------------------------------------------

# Part 3 -- Practical Terraform coding questions

## Coding 1: Create an Elastic IP

``` hcl
resource "aws_eip" "nat" {
  domain = "vpc"

  tags = {
    Name = "nat-eip"
  }
}
```

## Coding 2: Create a public NAT Gateway

``` hcl
resource "aws_nat_gateway" "nat" {
  allocation_id = aws_eip.nat.id
  subnet_id     = aws_subnet.public.id

  tags = {
    Name = "nat-gateway"
  }
}
```

The referenced subnet must be public and have a route to an IGW.

## Coding 3: Create a private route table and NAT route

``` hcl
resource "aws_route_table" "private" {
  vpc_id = aws_vpc.main.id

  tags = {
    Name = "private-route-table"
  }
}

resource "aws_route" "private_nat" {
  route_table_id         = aws_route_table.private.id
  destination_cidr_block = "0.0.0.0/0"
  nat_gateway_id         = aws_nat_gateway.nat.id
}
```

## Coding 4: Associate a private subnet

``` hcl
resource "aws_route_table_association" "private_a" {
  subnet_id      = aws_subnet.private_a.id
  route_table_id = aws_route_table.private.id
}
```

## Coding 5: Launch EC2 in a private subnet

``` hcl
resource "aws_instance" "app" {
  ami                         = var.ami_id
  instance_type               = "t3.micro"
  subnet_id                   = aws_subnet.private_a.id
  vpc_security_group_ids      = [aws_security_group.app_sg.id]
  associate_public_ip_address = false

  tags = {
    Name = "private-app"
  }
}
```

## Coding 6: Allow MySQL only from the application Security Group

``` hcl
resource "aws_security_group" "db_sg" {
  name   = "db-sg"
  vpc_id = aws_vpc.main.id

  ingress {
    from_port       = 3306
    to_port         = 3306
    protocol        = "tcp"
    security_groups = [aws_security_group.app_sg.id]
  }
}
```

This is an illustrative rule. Add the required egress policy and other
configuration for the environment.

------------------------------------------------------------------------

# Part 4 -- Quick revision table

  -----------------------------------------------------------------------
  Topic                               Key point
  ----------------------------------- -----------------------------------
  Private subnet                      No direct route to an IGW

  NAT                                 Network Address Translation

  NAT Gateway                         Allows private instances to
                                      initiate outbound connections

  NAT placement                       Public subnet

  Elastic IP                          Static public IPv4 used by public
                                      NAT Gateway

  Public route table                  Default route to IGW

  Private route table                 Default route to NAT Gateway, if
                                      outbound internet is needed

  Private EC2                         Usually no public IP

  Security Group reference            Allows traffic from resources
                                      associated with another SG

  Database tier                       Allow database port from
                                      application tier only

  Multi-AZ                            Distributes resources across AZs
                                      for resilience

  Session Manager                     Managed way to access instances
                                      without exposing SSH publicly
  -----------------------------------------------------------------------

------------------------------------------------------------------------

# Part 5 -- Day 06 interview checklist

-   [ ] Explain public and private subnets.
-   [ ] Explain NAT Gateway and Elastic IP.
-   [ ] Explain the route from a private EC2 instance to the internet.
-   [ ] Explain IGW vs NAT Gateway.
-   [ ] Explain public vs private route tables.
-   [ ] Explain Security Group-to-Security Group rules.
-   [ ] Explain how an application connects to a database securely.
-   [ ] Explain how to access a private EC2 instance.
-   [ ] Explain multi-AZ architecture and its limitations.
-   [ ] Troubleshoot NAT and private-subnet connectivity.
-   [ ] Write NAT Gateway and private route table Terraform code from
    memory.

## Interview speaking tip

For scenario questions: 1. State the likely cause or architecture. 2.
Explain the checks you would perform. 3. Identify the AWS resources and
Terraform configuration involved. 4. Mention security, availability and
cost implications.
