# CLOUD-STORAGE-CREATION-S3-AND-LAUNCHING-AN-EC2-INSTANCE-IN-AWS-
# NAME : Hudaifa Mahzumia T
# REGISTER NUMBER : 212224040119
# Aim:
To create a Simple Storage Service (S3) in AWS and to launch an EC2 instance in AWS.

# Procedure
a) Steps to Create a first S3 Bucket:

Step 1: Sign in to the AWS Management Console Go to https://console.aws.amazon.com/s3.
Step 2: Open the S3 Service In the console, type S3 in the search bar and select S3 to open the service dashboard. 
Step 3: Create Bucket Click the Create bucket button. 
Step 4: Configure Bucket Settings

• Bucket name: Choose a globally unique name. • AWS Region: Select the region where you want to store your data.

Step 5: Object Ownership Choose between: ▪ ACLs disabled (recommended) – Bucket owner has full control. ▪ ACLs enabled – Control access via access control lists.

Step 6: Block Public Access Settings By default, all public access is blocked. Leave it as-is unless you need public access.
Step 7: Bucket Versioning (optional) Choose whether to enable versioning for objects in the bucket.
Step 8: Encryption (optional) Select encryption options (SSE-S3, SSE-KMS, or none).
Step 9: Advanced Settings (optional) Add tags, configure logging, etc. Step 10: Create the Bucket Click Create bucket at the bottom of the page.

b) i. Steps to launch an EC2 Instance

Go to the EC2 Dashboard in AWS Console.

Click on “Launch Instance”.

Choose an Amazon Machine Image (AMI) (e.g., Amazon Linux).

Select an instance type (e.g., t2.micro for Free Tier).

Create or choose a key pair for SSH access.

Configure network settings (use default VPC/subnet).

Configure storage (default root volume is fine).

Review the settings and click “Launch Instance”.

Wait for the instance to enter the running state.

c) Step 3: Connect to Your Instance

• Linux: Use SSH command with your .pem key. • Windows: Use RDP with decrypted admin password.

d) Steps to Clean Up (Terminate the Instance)

Go to EC2 Instances.
Select your instance → Instance State → Terminate.
# Snap Shots:
# Snap Shot 1: Simple Storage Service (S3):
<img width="1918" height="1198" alt="Screenshot 2026-12-02 085034" src="https://github.com/user-attachments/assets/60f36a9b-ee01-416f-b126-3818abcc750d" />

<img width="1913" height="1187" alt="Screenshot 2026-12-02 085646" src="https://github.com/user-attachments/assets/325c1f4b-0a9f-468e-b013-55c78e7633d9" />
<img width="1915" height="1198" alt="Screenshot 2026-12-02 085705" src="https://github.com/user-attachments/assets/cfe37386-1635-4da9-b12f-fe7dfc466228" />


# Snap Shot 2: EC2 (Elastic Compute Cloud) – Instance
<img width="1918" height="1198" alt="Screenshot 2026-12-02 090744" src="https://github.com/user-attachments/assets/bc407bc4-4e59-4bc8-8af9-7197c9416246" />
<img width="1905" height="1187" alt="Screenshot 2026-12-02 090806" src="https://github.com/user-attachments/assets/6918e947-e24d-42e8-a446-e8e5f0a1aa45" />
<img width="1918" height="1197" alt="Screenshot 2026-12-02 091104" src="https://github.com/user-attachments/assets/a6ad8424-c494-4aeb-8962-356ec46c8ef9" />

# Snap Shot 3:  Stopping EC2 (Elastic Compute Cloud) – Instance

<img width="1877" height="1181" alt="Screenshot 2026-12-02 091139" src="https://github.com/user-attachments/assets/06868e9c-b46d-4c74-81f6-38c4128f3e85" />


# Result:
Thus, a Simple Storage Service (S3) and EC2 (Elastic Compute Cloud) - instance has been successfully created and launched in AWS
