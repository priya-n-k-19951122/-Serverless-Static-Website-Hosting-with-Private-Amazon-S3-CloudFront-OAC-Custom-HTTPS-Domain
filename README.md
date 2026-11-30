# Serverless Static Website Hosting with Private Amazon S3, CloudFront OAC & Custom HTTPS Domain

This repository documents a serverless, zero-public-access static portfolio website architecture built on **Amazon Web Services (AWS)** using **Amazon S3**, **Amazon CloudFront Origin Access Control (OAC)**, **AWS Certificate Manager (ACM)**, and custom domain DNS routing (`https://dpdns.org`).

---

## Live Endpoint & Architecture Overview

* **Live Custom HTTPS URL:** [`https://dpdns.org`](https://dpdns.org)
* **Security Model:** Zero-public-access S3 origin (`Block all public access: ON`) accessible exclusively via CloudFront OAC signed requests (`s3:GetObject`).
* **Encryption:** End-to-end TLS 1.2/1.3 HTTPS enforced at CloudFront edge locations via a DNS-validated ACM wildcard certificate (`*.priyank.dpdns.org`).

![Private S3 + CloudFront OAC + Custom HTTPS Architecture](images/s3-cloudfront-oac-architecture-flow.gif)

---

## AWS Resource & Configuration Inventory

| Component | Configuration & Resource Details |
| :--- | :--- |
| **Custom Domain & DNS** | `www.priyank.dpdns.org` (`CNAME` → `d1yu6rr5l0owfd.cloudfront.net.` via DigitalPlat DNS) |
| **SSL/TLS Certificate** | AWS Certificate Manager (`us-east-1`) — `priyank.dpdns.org` & `*.priyank.dpdns.org` (`6af2b3dd-6469-4c4a-a53e-601f256399d1`, DNS Validated, `Issued`) |
| **CloudFront Distribution** | `priyank-s3-cloudfront` (`E2DVJPC0W90WCB` / `d1yu6rr5l0owfd.cloudfront.net`) — `Redirect HTTP to HTTPS`, `CachingOptimized`, Auto Gzip/Brotli Compression |
| **Default Root Object** | `index.html` |
| **Origin Access Control** | CloudFront OAC (`Sign requests`) paired with `PolicyForCloudFrontPrivateContent` |
| **Storage Origin** | Private Amazon S3 Bucket `priyank-dpdns-static-site-2026` (`ap-southeast-2`, `Block all public access: ON`) |
| **Application File** | `index.html` (Responsive HTML5/CSS3 dark-mode serverless portfolio card) |

---

## Repository Structure

```text
aws-s3-cloudfront-oac-https-portfolio/
├── index.html                                    # Responsive HTML5/CSS3 portfolio page hosted on S3
├── images/
│   ├── s3-cloudfront-oac-architecture-flow.gif   # Animated step-by-step architecture walkthrough
│   └── live-https-portfolio.png                  # Screenshot of live https://dpdns.org
└── README.md                                     # Complete deployment, security & troubleshooting guide
```

---

## Step-by-Step Deployment Guide

### Step 1: Create a Private Amazon S3 Bucket & Upload `index.html`
1. Open **Amazon S3** (`ap-southeast-2`) and create bucket **`priyank-dpdns-static-site-2026`**.
2. Keep **`Block all public access`** strictly **ON** (do *not* enable S3 static website hosting or public ACLs).
3. Upload **`index.html`** to the root of the bucket.

### Step 2: Issue Free SSL/TLS Certificate in AWS ACM (`us-east-1`)
1. Switch to **US East (N. Virginia) `us-east-1`** in **AWS Certificate Manager (ACM)**.
2. Request a public certificate for **`priyank.dpdns.org`** and **`*.priyank.dpdns.org`** using **DNS validation**.
3. Publish the validation `CNAME` record in DigitalPlat DNS and wait until ACM status turns **`Issued`**.

### Step 3: Create CloudFront Distribution with Origin Access Control (OAC)
1. Open **CloudFront** → **Create distribution** (`priyank-s3-cloudfront` / `E2DVJPC0W90WCB`).
2. **Origin Settings:**
   * **Origin domain:** Select `://amazonaws.com`.
   * **Origin access:** Select **Origin access control settings (recommended)** and sign requests.
3. **Cache & Viewer Behavior:**
   * Set **Viewer protocol policy** to **`Redirect HTTP to HTTPS`** and **Cache policy** to **`CachingOptimized`**.
4. **Custom Domain, SSL & Default Root Object:**
   * Set **Default root object** to **`index.html`**.
   * Under **Alternate domain names (CNAME)**, add **`www.priyank.dpdns.org`** and attach the issued **`priyank.dpdns.org`** ACM certificate.
5. **Apply S3 Bucket Policy (`PolicyForCloudFrontPrivateContent`):**
   * Verify the S3 bucket policy permits `s3:GetObject` strictly from `://amazonaws.com` scoped to distribution ARN `arn:aws:cloudfront::405241583239:distribution/E2DVJPC0W90WCB`.

### Step 4: Configure DNS Routing & Validate Security
1. In **DigitalPlat DNS**, point **`www`** (`CNAME`) to **`d1yu6rr5l0owfd.cloudfront.net.`** (with trailing period).
2. Open **`https://dpdns.org`** to verify encrypted HTTPS delivery.
3. Test the direct S3 object URL (`https://://amazonaws.com/index.html`) to confirm S3 returns **`403 AccessDenied`**, proving zero direct bucket exposure.

---

## Key Troubleshooting Lessons

* **Resolving `ERR_SSL_VERSION_OR_CIPHER_MISMATCH`:** Ensure the exact subdomain (`www.priyank.dpdns.org`) is explicitly bound under CloudFront **Alternate domain names (CNAME)** alongside the matching `*.priyank.dpdns.org` ACM certificate.
* **Resolving `AccessDenied` on Root URL (`/`):** Because a private S3 REST API endpoint does not automatically serve directory index documents like S3 website endpoints do, **Default root object** in CloudFront must be set to **`index.html`**.
* **DNS FQDN Trailing Period:** Always append a trailing dot (`d1yu6rr5l0owfd.cloudfront.net.`) in DNS editors that auto-append the root zone so external CNAME targets resolve cleanly.
