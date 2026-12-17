# AWS VPC: Understand Virtual Private Cloud

**Module:** AWS VPC – Virtual Private Cloud  
**Date Completed:** December 2026  
**Author:** Manjiri Sonawane — [GitHub Profile](https://github.com/manjiri-sonawane)

---

## What This Project Does

In this learning module, I explored AWS VPC and understood how networking works inside AWS.
I learned how a VPC provides an isolated network environment for AWS resources and explored its main networking components.

## Architecture / How It Works

                 AWS Cloud
                     |
                    VPC
                     |
              ┌──────┴──────┐
              |             |
          Public Subnet  Private Subnet
              |             |
          EC2 Instance  Private Resources
              |
       Internet Gateway
              |
           Internet
           
## Services & Tools Used

- **AWS:** Amazon VPC, Amazon EC2
- **Networking:** Subnets, Route Tables, Internet Gateway
- **Security:** Security Groups, Network ACLs
- **Other:** AWS Management Console

## Steps to Reproduce

1. Sign in to the AWS Management Console.
2. Search for VPC and open the Amazon VPC service.
3. Explore the VPC dashboard.
4. Understand the purpose of a VPC and CIDR block.
5. Explore public and private subnets.
6. Understand how route tables manage network traffic.
7. Explore the Internet Gateway.
8. Understand Security Groups and Network ACLs.
9. Explore how EC2 instances connect to a VPC.

**Hands-on practice:** Document the VPC and networking components actually created or configured during the session.

## Screenshot / Proof of Work

<img width="1438" height="756" alt="Screenshot 2026-12-17 at 6 21 20 PM" src="https://github.com/user-attachments/assets/8d75d71c-2ca8-476d-9b6f-43afe8c4f768" />
<img width="1440" height="682" alt="Screenshot 2026-12-17 at 6 20 26 PM" src="https://github.com/user-attachments/assets/88777e1d-54f0-4594-9ded-4ea37a6453e8" />
<img width="810" height="313" alt="Screenshot 2026-12-17 at 6 18 32 PM" src="https://github.com/user-attachments/assets/c710f8b1-4ae6-441b-9e29-23208f11f298" />


## What I Learned

- Understood what AWS VPC is and why it is used.
- Learned how VPC provides an isolated network environment.
- Understood the difference between public and private subnets.
- Learned the purpose of route tables and Internet Gateways.
- Explored Security Groups and Network ACLs.
- Understood how AWS resources communicate within a VPC.

## Common Mistakes to Avoid

- Choose the correct CIDR block when creating a VPC.
- Avoid overlapping CIDR ranges when planning networks.
- Configure route tables carefully.
- Allow only required traffic through security rules.
- Check resources before deleting a VPC or its networking components.

---

*Built as part of my AWS and DevOps learning journey at [ClouderWay Academy](https://clouderway.com).*
