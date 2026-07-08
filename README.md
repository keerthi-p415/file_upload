# Basic Static Dashboard Website Hosting using AWS S3

## Project Overview

This project demonstrates how to host a Basic static HTML dashboard website using Amazon S3 Static Website Hosting.

Instead of using a traditional web server (Apache or Nginx), the dashboard is deployed directly to an Amazon S3 bucket, making it globally accessible over the internet.

---

## Technologies Used

- HTML5
- CSS3
- JavaScript
- Amazon S3

---

## Project Architecture

```
Local Dashboard Files
        │
        ▼
Amazon S3 Bucket
        │
        ▼
Static Website Hosting
        │
        ▼
Public Website URL
```

---

# Implementation Steps

## Step 1: Create an Amazon S3 Bucket

1. Sign in to the AWS Management Console.
2. Open the Amazon S3 service.
3. Click **Create Bucket**.
4. Enter a unique bucket name.
5. Select the bucket type as **General Purpose**.
6. Keep **Object Ownership** as **ACLs Disabled (Recommended)**.
7. Uncheck **Block all Public Access** to allow public website access.
8. Disable Bucket Versioning (optional for this project).
9. Keep the default encryption as **Amazon S3 Managed Keys (SSE-S3)**.
10. Click **Create Bucket**.

---

## Step 2: Upload Website Files

1. Open the created bucket.
2. Go to the **Objects** tab.
3. Click **Upload**.
4. Upload all project files.

Example:

- index.html
- style.css
- script.js
- images/

Click **Upload**.

---

## Step 3: Configure Bucket Policy

Go to

Bucket → Permissions → Bucket Policy → Edit

Paste the following policy.

Replace **YOUR_BUCKET_NAME** with your bucket name.

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "PublicReadForWebsite",
      "Effect": "Allow",
      "Principal": "*",
      "Action": "s3:GetObject",
      "Resource": "arn:aws:s3:::YOUR_BUCKET_NAME/*"
    }
  ]
}
```

Click **Save Changes**.

---

## Step 4: Enable Static Website Hosting

1. Open the bucket.
2. Go to **Properties**.
3. Scroll to **Static Website Hosting**.
4. Click **Edit**.
5. Enable Static Website Hosting.
6. Hosting Type → Host a Static Website.
7. Index Document

```
index.html
```

8. Error Document

```
index.html
```

9. Save Changes.

---

## Step 5: Access the Website

After enabling Static Website Hosting,

Amazon S3 generates a Website Endpoint URL.

Example:

```
http://YOUR_BUCKET_NAME.s3-website-ap-south-1.amazonaws.com
```

Open this URL in your browser.

The dashboard will be displayed successfully.

---

# Features

- Static Website Hosting using Amazon S3
- No Web Server Required
- Fast Deployment
- Low Cost
- High Availability
- Easy to Maintain

---

# Folder Structure

```
dashboard/
│── index.html
│── style.css
│── script.js
│── images/
└── README.md
```

---

# Screenshots

## Dashboard

![Dashboard](screenshots/dashboard.png)

## Amazon S3 Bucket

![Amazon S3 Bucket](screenshots/bucket.png)

## Static Website Hosting

![Static Website Hosting](screenshots/static.png)

## Website Running from Amazon S3

![Website Running from Amazon S3](screenshots/web.png)

# Author

Keerthi
