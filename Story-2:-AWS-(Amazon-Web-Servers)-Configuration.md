**Requirements:**
      Configure AWS resources for the deployment of the website using the combination of bash scripts and resources such as EC2 Instances, S3 
      Buckets, Elastic IP Address and IAM Role.

**Acceptance Criteria:**

Priority:
1. To host the WordPress application I need to setup an EC2 Instance on a Ubuntu server and attach a key pair to securely authenticate and connect to the EC2 Instance. Also, attach a security group allowing HTTP (port 80), HTTPS (port 443) and SSH (port 22) access. ✅
2. Assign an Elastic IP Address for a public IP address that points to my domain. ✅
3. Set up an S3 Bucket and configure IAM roles to allow the EC2 Instance to access the bucket which will store the database credentials. ✅
4. Generate a CloudFormation YAML file to automatically deploy all of the Infrastructure listed above.  

Optional:
1. Set up Amazon Inspector for improving security and compliance of my application. Amazon Inspector automatically assess vulnerabilities and potential threats. Set this up on the EC2 Instance.
2. Set up Amazon CloudWatch for monitoring and observing the application. CloudWatch provides insights for AWS resources and collects logs and events to monitor performance and troubleshoot issues.
