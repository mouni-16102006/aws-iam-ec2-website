# AWS IAM & EC2: Deploying a Static Website

Module 02 project for the Codomax Digital Solutions internship. A basic HTML website is hosted on an Amazon EC2 instance running Apache, with access controlled through IAM and a Security Group.

**Live website:** `http://<YOUR-EC2-PUBLIC-IP>` (add after deployment)
**Author:** Mounisha P, B.Tech AI & Data Science, VSB Engineering College

## Objectives covered

1. IAM users, groups, roles, policies and permissions
2. AWS security basics and the principle of least privilege
3. Launching and configuring an EC2 instance
4. Configuring a Security Group and connecting to EC2
5. Installing a web server and deploying an HTML website

## Architecture

```
Browser --HTTP (80)--> Security Group --> EC2 (Amazon Linux + Apache) --> /var/www/html/index.html
You     --SSH (22)---> Security Group (your IP only)
```

## IAM concepts (short notes)

| Concept | Meaning |
| --- | --- |
| User | A person or app with long-term credentials |
| Group | A collection of users sharing the same permissions |
| Role | Temporary permissions assumed by a service or user (e.g. EC2 reading S3) |
| Policy | A JSON document that allows or denies actions on resources |
| Least privilege | Grant only the permissions needed for the task, nothing more |

Good practice followed: enabled MFA on the root account, did daily work with an IAM user (not root), and attached only the required policies.

## Deployment steps

### 1. IAM setup
1. Open IAM > Users > Create user (for example `internship-user`), tick console access.
2. Create a group (for example `cloud-interns`), attach only the policies needed (for example `AmazonEC2FullAccess` for this lab).
3. Add the user to the group, enable MFA, and sign in as this user.

### 2. Launch the EC2 instance
1. EC2 > Launch instance. Name: `module2-web-server`.
2. AMI: Amazon Linux 2023. Instance type: `t2.micro` or `t3.micro` (Free Tier eligible).
3. Key pair: create a new one (`.pem`) and keep it safe.
4. Network settings > Create security group with these inbound rules:

| Type | Port | Source |
| --- | --- | --- |
| SSH | 22 | My IP |
| HTTP | 80 | 0.0.0.0/0 |

5. Launch.

### 3. Connect to the instance
Use EC2 Instance Connect (Connect button in the console), or SSH:

```bash
chmod 400 your-key.pem
ssh -i your-key.pem ec2-user@<EC2-PUBLIC-IP>
```

### 4. Install Apache and deploy the page

```bash
sudo dnf update -y
sudo dnf install -y httpd git
sudo systemctl start httpd
sudo systemctl enable httpd

git clone https://github.com/mouni-16102006/<YOUR-REPO-NAME>.git
sudo cp <YOUR-REPO-NAME>/index.html /var/www/html/index.html
```

### 5. Test
Open `http://<EC2-PUBLIC-IP>` in a browser. Your page should load.

## Screenshots

Add your own screenshots to a `screenshots/` folder and link them here:

- IAM user and group
- EC2 instance running
- Security Group inbound rules
- Website in the browser

## Troubleshooting

- Page does not load: check the Security Group allows HTTP (port 80) from anywhere and that you used `http://`, not `https://`.
- Connection timed out on SSH: your IP may have changed, so update the SSH rule's source to My IP.
- Apache not running: `sudo systemctl status httpd`.

## Clean up (avoid charges)

Terminate the EC2 instance when finished, and release any Elastic IP you created.

## What I learned

Security is a shared responsibility: AWS secures the infrastructure, while I control IAM permissions and Security Group rules. Opening only the ports you need, and granting least privilege, are the foundations of a safe cloud setup.
