### Requirements
Automate the build and deployment process of the WordPress website using Bash Scripts and AWS services such as EC2 Instances, S3 Bucket and Elastic IP Address to streamline the infrastructure provisioning and deployment process. For efficiency and consistency include a CI/CD Pipeline to automatically push changes to the application.

### Acceptance Criteria

Priority:
1. Create a Git repository to store the infrastructure and deployment scripts for the WordPress website. ✅

2. Write bash scripts to automate the build of the WordPress Website. The components have been listed below:
* Clone git repository and include exit codes for testing purposes. ✅
* Install and configure the LEMP stack which includes Linux (operating system), Nginx (web server), MariaDB (Database) and PHP (programming language). ✅
* Install WordPress and create a MariaDB database. ✅
* Set up the configuration files specifically the wp-config.php and the nginx.conf file with the database credentials. ✅
* Generate a SSL/TLS certificate for the domain. ✅

3. Set up GitHub Actions as the CI/CD Pipeline to automatically push changes to the application. ✅