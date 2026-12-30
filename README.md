# Scalable Static Website with AWS S3, Cloudflare & GitHub Actions

Automated static website deployment on **AWS S3** using **GitHub Actions CI/CD**, with **Cloudflare CDN**, edge caching, and **HTTPS/SSL** integration steps.

---

## Project Deliverables Checklist

| Deliverable | Status | Details |
| :--- | :--- | :--- |
| **Static HTML/CSS Website** | Completed | Modern responsive `index.html` hosted in this repository |
| **GitHub Actions CI/CD Workflow** | Completed | `.github/workflows/deploy-s3.yml` (runs on every push to `main`) |
| **AWS S3 Static Hosting** | Completed | Bucket: `s3-cloudflare-static-site` with public read policy |
| **Bucket Versioning** | Configurable | Enable under **S3 → Properties → Bucket Versioning** |
| **Cloudflare + S3 Integration** | Documented | DNS CNAME, Proxied CDN, Flexible SSL/TLS, and cache settings below |
| **Screenshots** | Included | Live website & GitHub Actions passing workflow screenshots |
| **Deployment Report** | Ready | 1–2 page PDF summary prepared from this documentation |
| **Live Website Link (HTTPS)** | Completed | [Live Site (GitHub Pages HTTPS)](https://dishalahoti16.github.io/s3-cloudflare-static-site/) |

---

## Live Links

* **HTTPS (GitHub Pages):** https://dishalahoti16.github.io/s3-cloudflare-static-site/
* **AWS S3 Static Hosting (HTTP):** http://s3-cloudflare-static-site.s3-website.ap-south-1.amazonaws.com

---

## Architecture Diagram

```mermaid
flowchart LR
    A[Developer] -->|git push to main| B[GitHub Repository]
    B -->|Triggers Workflow| C[GitHub Actions Runner]
    C -->|aws s3 sync| D[(AWS S3 Bucket<br/>s3-cloudflare-static-site)]
    D -->|HTTP Origin| E[Cloudflare Edge<br/>CDN + Cache + SSL/HTTPS]
    E -->|HTTPS| F[End Users / Browser]
```

---

## CI/CD Workflow Diagram

```mermaid
sequenceDiagram
    participant Dev as Developer (EC2 / Local)
    participant GH as GitHub Repo (main)
    participant GA as GitHub Actions
    participant IAM as AWS IAM Credentials
    participant S3 as AWS S3 Bucket

    Dev->>GH: git push origin main
    GH->>GA: Trigger deploy-s3.yml
    GA->>GA: Checkout code (actions/checkout@v4)
    GA->>IAM: Configure AWS credentials via GitHub Secrets
    IAM-->>GA: Authenticated
    GA->>S3: aws s3 sync . s3://s3-cloudflare-static-site --delete
    S3-->>GA: Upload complete
```

---

## Repository Structure

```text
s3-cloudflare-static-site/
├── .github/
│   └── workflows/
│       └── deploy-s3.yml       # Automated S3 deployment workflow
├── screenshots/
│   ├── github-actions.png      # Passing CI/CD run screenshot
│   └── live-site.png           # Live static website screenshot
├── index.html                  # Main static website file
└── README.md                   # Project documentation
```

---

## Setup & Deployment Steps

### 1. AWS S3 Bucket Configuration
* **Bucket Name:** `s3-cloudflare-static-site`
* **Region:** `ap-south-1` (Mumbai)
* **Static Website Hosting:** Enabled (`Index document: index.html`)
* **Block Public Access:** Disabled (for public website serving)
* **Bucket Versioning:** Enable under **Properties → Bucket Versioning**

**Bucket Policy (Public Read Access):**
```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "PublicReadGetObject",
      "Effect": "Allow",
      "Principal": "*",
      "Action": "s3:GetObject",
      "Resource": "arn:aws:s3:::s3-cloudflare-static-site/*"
    }
  ]
}
```

### 2. IAM User & GitHub Secrets
Create an IAM user (`github-actions-s3-deployer`) with `AmazonS3FullAccess` (or a least-privilege policy scoped to `s3-cloudflare-static-site`), generate an Access Key, and add these secrets in **GitHub → Settings → Secrets and variables → Actions**:

* `AWS_ACCESS_KEY_ID`
* `AWS_SECRET_ACCESS_KEY`
* `AWS_REGION` (`ap-south-1`)
* `S3_BUCKET_NAME` (`s3-cloudflare-static-site`)

### 3. GitHub Actions Workflow (`.github/workflows/deploy-s3.yml`)
```yaml
name: Deploy Static Website to AWS S3

on:
  push:
    branches:
      - main

jobs:
  deploy:
    runs-on: ubuntu-latest

    steps:
      - name: Checkout code
        uses: actions/checkout@v4

      - name: Configure AWS Credentials
        uses: aws-actions/configure-aws-credentials@v4
        with:
          aws-access-key-id: ${{ secrets.AWS_ACCESS_KEY_ID }}
          aws-secret-access-key: ${{ secrets.AWS_SECRET_ACCESS_KEY }}
          aws-region: ${{ secrets.AWS_REGION }}

      - name: Sync files to S3 bucket
        run: |
          aws s3 sync . s3://${{ secrets.S3_BUCKET_NAME }} \
            --exclude ".git/*" \
            --exclude ".github/*" \
            --exclude "README.md" \
            --delete
```

---

## Cloudflare + S3 Integration Steps (CDN, HTTPS & Caching)

To serve the S3 static website over **HTTPS** with a custom domain and global caching via Cloudflare:

1. **Bucket Naming:** Ensure the S3 bucket name matches your custom domain (e.g., `www.yourdomain.com`).
2. **Add Site to Cloudflare:** Sign in to [Cloudflare](https://dash.cloudflare.com), add your custom domain on the **Free** plan, and update your domain registrar's nameservers.
3. **Configure DNS Record:**
   * **Type:** `CNAME`
   * **Name:** `@` (or `www`)
   * **Target:** `s3-cloudflare-static-site.s3-website.ap-south-1.amazonaws.com` (without `http://`)
   * **Proxy status:** `Proxied` (orange cloud ON)
4. **Enable SSL/TLS (HTTPS):**
   * Go to **SSL/TLS → Overview** and set encryption mode to **Flexible** (since S3 static website endpoints serve HTTP, Cloudflare terminates HTTPS at the edge).
5. **Configure Caching:**
   * Go to **Caching → Configuration** → set **Caching Level** to `Standard` and choose a **Browser Cache TTL** (e.g., `4 hours` or `1 day`).

---

## Screenshots

### GitHub Actions Workflow (Passing in ~9s)
<img width="1578" height="371" alt="Screenshot 2026-12-30 095700 - Copy" src="https://github.com/user-attachments/assets/833e8d1e-a7e5-46a5-80c5-29a9f7bec18f" />



### Live Static Website on AWS S3
<img width="1907" height="871" alt="Screenshot 2026-12-30 094511" src="https://github.com/user-attachments/assets/c34513b7-7b8a-42d9-b100-64ef28289381" />


---

## Author

* **Name:** Disha Lahoti
* **GitHub:** [@dishalahoti16](https://github.com/dishalahoti16)
* **Repository:** [s3-cloudflare-static-site](https://github.com/dishalahoti16/s3-cloudflare-static-site)
