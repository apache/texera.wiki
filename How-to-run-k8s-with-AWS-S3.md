# Tutorial: Change Storage from MinIO to S3

Follow these steps to transition your storage from MinIO to S3.

---

## 1. Create an S3 Bucket
1. Create a bucket in AWS S3.

<img width="2876" height="1529" alt="create-bucket" src="https://github.com/user-attachments/assets/9e51f0d1-1261-48ab-9571-eede57cb4908" />


2. Leave all options as default, but ensure to **uncheck the box: "Block all public access"**.

<img width="2816" height="1076" alt="access-by-public" src="https://github.com/user-attachments/assets/0988dd0f-d735-44e7-afbe-d435bfa9dfbe" />


---

## 2. Create an S3 Policy
1. Create a policy and edit it to the following:

    ```json
    {
        "Version": "2012-10-17",
        "Statement": [
            {
                "Effect": "Allow",
                "Action": [
                    "s3:PutObject",
                    "s3:GetObject",
                    "s3:DeleteObject",
                    "s3:ListBucket",
                    "s3:GetBucketLocation"
                ],
                "Resource": [
                    "arn:aws:s3:::your-bucket-name/*",
                    "arn:aws:s3:::your-bucket-name"
                ]
            }
        ]
    }
    ```
    
    An example S3 policy can be
    
<img width="2864" height="1514" alt="s3-policy" src="https://github.com/user-attachments/assets/9782903a-7259-4959-9f6a-f039cc986a91" />


---

## 3. Create a User
1. Create a new user in AWS.

2. Choose the option: **"Attach Policies Directly"**.

3. In the **Permission Policies** section, check the box of that policy you just created to attach it to the new user.

<img width="2878" height="1528" alt="attach-user-policy" src="https://github.com/user-attachments/assets/c01d1e78-ee27-491b-974b-953e17161fa0" />


---

## 4. Edit the Bucket Policy
1. Navigate to the **Permissions** section of your bucket.
2. Under **Bucket Policy**, edit it to the following:

    ```json
    {
        "Version": "2012-10-17",
        "Statement": [
            {
                "Sid": "AllowPublicRead",
                "Effect": "Allow",
                "Principal": "*",
                "Action": "s3:GetObject",
                "Resource": "arn:aws:s3:::your-bucket-name/*"
            },
            {
                "Sid": "AllowSpecificUserPutObject",
                "Effect": "Allow",
                "Principal": {
                    "AWS": "your-user-arn"
                },
                "Action": [
                    "s3:PutObject",
                    "s3:PutObjectAcl"
                ],
                "Resource": "arn:aws:s3:::your-bucket-name/*"
            }
        ]
    }
    ```
    

    
<img width="2879" height="1540" alt="bucket-policy" src="https://github.com/user-attachments/assets/101b4920-a844-4269-85ba-28d31e711072" />

    *(for user ARN, you can find it by clicking on the user that you created and navigate to "summary" section on the top. ARN is on the top left)*

---

## 5. Edit the CORS Settings
1. Scroll down to the **Cross-Origin Resource Sharing (CORS)** section.
2. Edit it to the following:

    ```json
    [
        {
            "AllowedHeaders": [
                "*"
            ],
            "AllowedMethods": [
                "PUT",
                "GET"
            ],
            "AllowedOrigins": [
                "*"
            ],
            "ExposeHeaders": [
                "x-amz-server-side-encryption",
                "x-amz-request-id",
                "x-amz-id-2",
                "ETag"
            ],
            "MaxAgeSeconds": 3000
        }
    ]
    ```
    

<img width="2879" height="1525" alt="CORS-config" src="https://github.com/user-attachments/assets/202ba5fe-9115-4b33-98f3-a63d94fe17fc" />

---

## 6. Generate Access Keys
1. Generate an **Access Key** and a **Secret Access Key** for the user.

2. Select the option: **"Application running outside AWS"**.


<img width="2877" height="1524" alt="access-key" src="https://github.com/user-attachments/assets/4f16d994-a5ab-4995-bb94-839925c26edc" />

---

## 7. Update the Codebase
1. In your codebase, navigate to:
   **`deployment/k8s/texera-helmchart/values.yaml`**.
2. Locate the section **`lakefsConfig`** under **lakefs** and replace it with:

    ```yaml
    lakefsConfig: |  
      database:
        type: postgres
      blockstore:
        type: s3
        s3:
          endpoint: https://s3.us-east-2.amazonaws.com
          region: us-east-2  # Change to your S3 bucket region
          pre_signed_expiry: 15m
          pre_signed_endpoint: https://s3.us-east-2.amazonaws.com
          credentials:
            access_key_id: AKACCESSKEYSAMPLE  # Replace with your AWS access key
            secret_access_key: SECRETACCESSKEYSAMPLE  # Replace with your AWS secret access key
    ```

<img width="2019" height="1151" alt="lakefs-policy" src="https://github.com/user-attachments/assets/1a27a470-7f7e-4a2a-acf8-d47d0a5ee345" />


3. Scroll down to the **`texeraEnvVars`** section and add the following environment variables:

    ```yaml
    - name: STORAGE_S3_ENDPOINT
      value: "https://texera-user6.s3.us-east-2.amazonaws.com"  # change it into https://your-bucket-name.s3.AWS-region-code-you-use.amazonaws.com
    - name: STORAGE_S3_AUTH_USERNAME
      value: "AKACCESSKEYSAMPLE"  # Replace with your AWS Access Key
    - name: STORAGE_S3_AUTH_PASSWORD
      value: "SECRETACCESSKEYSAMPLE"  # Replace with your AWS Secret Access Key
    - name: AWS_REGION
      value: "us-east-2"  # Change to your S3 bucket region
    - name: STORAGE_S3_REGION
      value: "us-east-2"  # Change to your S3 bucket region
    - name: STORAGE_S3_BUCKET_NAME
      value: "texera-user6"  # Replace with your S3 bucket name
    - name: STORAGE_LAKEFS_BLOCK_STORAGE_BUCKET_NAME
      value: "texera-user6"  # Replace with your S3 bucket name
    ```
    
<img width="1864" height="1151" alt="texera-env-config" src="https://github.com/user-attachments/assets/bbede892-77ac-43a4-993e-8c242a3c0126" />


---

## 8. You're Done!
Your storage has now been successfully switched from MinIO to S3.