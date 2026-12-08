# EXPERIMENT 4
## NAME  : Chidroop M J
## REGNO : 212225240029

## ASSET-ORIENTED RISK ASSESSMENT OF STORAGE ASSETS IN AWS 


## Aim

To identify storage assets in *AWS S3*.


## Software / Cloud Services Required

- AWS Account
- Microsoft Azure Account
- Web Browser
- Internet Connection

### Cloud Services Used

| Cloud Platform | Storage Service |
|---|---|
| AWS | Amazon S3 |


## AWS S3 STORAGE ASSESSMENT

## Step 1: Login to AWS

1. Open the AWS Management Console.
2. Sign in using your AWS account.
3. Search for *S3*.
4. Select *Amazon S3*.


## Step 2: Select the S3 Bucket

1. Click *Buckets*.
2. Select the S3 bucket created in the previous experiment.
3. Record:
   - Bucket name
   - AWS Region
   - Number/type of objects

<img width="1417" height="996" alt="image" src="https://github.com/user-attachments/assets/1b1566f8-56f8-496f-92ab-c1c65529250f" />


## Step 3: Check Block Public Access

1. Open the S3 bucket.
2. Select *Permissions*.
3. Locate *Block public access (bucket settings)*.
4. Check *Block all public access*.

### Record

- *ON* → Secure configuration
- *OFF* → Potential public-access risk


<img width="1645" height="751" alt="image" src="https://github.com/user-attachments/assets/e7c2b9d5-3909-42f3-8a02-8ed5fe9f4e90" />


## Step 4: Check Bucket Versioning

1. Select the *Properties* tab.
2. Locate *Bucket Versioning*.
3. Record whether it is:
   - Enabled
   - Disabled

### Security Purpose

Versioning helps recover previous versions of objects after accidental deletion or modification.

<img width="1647" height="853" alt="image" src="https://github.com/user-attachments/assets/b70f1eab-d550-4a8f-af48-279f8bf22b3a" />



## Step 5: Check Default Encryption

1. Stay in the *Properties* tab.
2. Locate *Default encryption*.
3. Record the encryption type.

### Possible Configurations

- SSE-S3
- SSE-KMS
- DSSE-KMS

### Security Purpose

Encryption protects stored data from unauthorized disclosure.

<img width="1325" height="603" alt="image" src="https://github.com/user-attachments/assets/65225549-0848-458d-9b64-35cfba649429" />


## Step 6: Check Bucket Policy

1. Select *Permissions*.
2. Locate *Bucket policy*.
3. Check whether a bucket policy exists.

### Record

- Policy exists
- No policy

> *Note:* A missing bucket policy is not automatically a vulnerability. Access may be controlled through IAM and other AWS security mechanisms.

<img width="1728" height="666" alt="image" src="https://github.com/user-attachments/assets/345ff586-7738-4cab-bc1c-338f72abdae7" />






## Step 7: Check Object Ownership and ACL

1. In *Permissions, locate **Object Ownership*.
2. Record the current configuration.

A common secure configuration is:

*Bucket owner enforced*

This means:

- ACLs are disabled.
- Objects are owned by the bucket owner.
- Access is controlled using policies.

<img width="1702" height="711" alt="image" src="https://github.com/user-attachments/assets/fe4def4e-128b-41b3-9665-4c94c793ec44" />


## Step 8: Check Server Access Logging

1. Go to *Properties*.
2. Locate *Server access logging*.
3. Record whether it is:
   - Enabled
   - Disabled

### Security Purpose

Logging helps investigate suspicious or unauthorized access to the bucket.


<img width="1689" height="690" alt="image" src="https://github.com/user-attachments/assets/75114de4-1bf8-41bf-a312-c7f48767c0c6" />


## Result

AWS S3 security configurations were analyzed and potential risks were identified.
