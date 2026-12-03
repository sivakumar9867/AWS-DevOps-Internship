# Mini Project 1 – AWS VPC Peering

**Internship:** AWS & DevOps Internship  
**Project:** Mini Project 1  
**Project date:** 18 November 2026  
**AWS Region:** Asia Pacific (Mumbai) – `ap-south-1`

## Project overview

This project demonstrates private IPv4 connectivity between two Amazon Virtual Private Clouds (VPCs) using VPC Peering. VPC A contains a public bastion host and a private application instance. VPC B contains a second private application instance. The bastion provides the administration entry point, while route tables and security groups control access between the networks.

## Architecture and network design

![AWS VPC peering topology showing the bastion host, private application instances, and peering connection](evidence/01-architecture.png)

| Component | Configuration |
|---|---|
| VPC A | `ewb-vpc-a` – `10.10.0.0/16` |
| VPC B | `ewb-vpc-b` – `10.20.0.0/16` |
| Public subnet | `ewb-a-public` – `10.10.1.0/24` |
| Private subnet A | `ewb-a-private` – `10.10.2.0/24` |
| Private subnet B | `ewb-b-private` – `10.20.1.0/24` |
| Peering connection | `ewb-a-b-peer` |
| Compute | One public bastion and two private EC2 instances |

The VPC CIDR ranges are non-overlapping. VPC A has an internet gateway for the public subnet. VPC B has no internet gateway.

### Traffic paths

- **Administration:** SSH from the operator's laptop to the public bastion in VPC A, then from the bastion to the private application instances.
- **Private application traffic:** App-A and App-B communicate over the VPC peering connection using routes in both VPCs.
- **Isolation:** The application instances have no public IPv4 addresses; VPC B has no internet gateway.

## Implementation

1. Created two VPCs with non-overlapping IPv4 CIDR ranges.
2. Created one public subnet and two private subnets.
3. Attached an internet gateway to VPC A and configured route-table associations.
4. Configured security groups to restrict SSH and ICMP inbound access to the designated hosts.
5. Launched three Amazon Linux 2023 EC2 instances: one public bastion and two private application instances.
6. Established SSH administration through the bastion host.
7. Created and accepted the VPC peering connection.
8. Added the required forward and return routes to the route tables.
9. Tested private connectivity in both directions, captured a connectivity interruption, and verified recovery.
10. Removed the lab resources after testing and evidence collection.

## Validation results

- The VPC peering connection reached **Active** state.
- App-A (`10.10.2.10`) reached App-B (`10.20.1.10`): 4 packets received, 0% packet loss.
- App-B reached App-A: 4 packets received, 0% packet loss.
- SSH access to both private application instances was demonstrated through the bastion.
- The report records a controlled connectivity interruption (100% packet loss) followed by recovery (0% packet loss).
- Cleanup evidence records termination and removal of the lab resources.

## Evidence and project report

The [implementation report](EWB_VPC_Peering.pdf) includes the architecture, configuration, verification results, viva preparation, resource inventory, cleanup, and 40 numbered evidence figures. The [evidence folder](evidence/) contains the original screenshots.

| Area | Selected evidence |
|---|---|
| Architecture | [VPC peering topology](evidence/01-architecture.png) |
| VPC and subnet setup | [VPC A CIDR](evidence/01-vpc-a-cidr.png) · [VPC B CIDR](evidence/02-vpc-b-cidr.png) · [Public subnet](evidence/03-public-subnet-a.png) · [Private subnets](evidence/04-private-subnet-a.png), [VPC B private subnet](evidence/05-private-subnet-b.png) |
| Peering and routing | [Peering connection details](evidence/10-ewb-a-b-peer-details.png) · [VPC A private routes](evidence/08-ewb-rt-a-private-routes.png) · [VPC B private routes](evidence/09-ewb-rt-b-private-routes.png) |
| Bastion and connectivity | [Bastion SSH](evidence/18-bastion-ssh-success.png) · [App-A to App-B](evidence/21-app-a-to-app-b-ping-success.png) · [App-B to App-A](evidence/22-app-b-to-app-a-ping-success.png) · [Recovery](evidence/24-connectivity-recovery.png) |
| Cleanup | [EC2 termination](evidence/25-ec2-instances-termination-verification.png) · [Peering deletion](evidence/28-vpc-peering-connection-deletion.png) · [VPC deletion](evidence/32-vpc-deletion-verification.png) |

## Learning outcomes

- VPC CIDR planning and subnet design
- Public and private subnet routing
- VPC peering and non-transitive connectivity
- Forward and return route configuration
- Security group source restrictions
- Bastion-host administration of private EC2 instances
- Private connectivity verification and troubleshooting
- AWS lab cleanup

## Related links

- [Published project update](https://lnkd.in/p/gMusnbMH)
- [LinkedIn post copy](../LinkedIn_Posts/Mini_Project_1_Post.md)
