# Infrastructure Challenge

Simple static website hosted on AWS S3.

## What This Does

- Creates an S3 bucket with a unique name
- Hosts a static HTML page
- Makes it publicly accessible via HTTP

## How to Deploy

1. **Install prerequisites:**
   - AWS CLI (configured with `aws configure`)
   - Terraform

2. **Deploy:**
```bash
   terraform init
   terraform apply
```

3. **Access your site:**
   - Copy the URL from the Terraform output
   - Open it in your browser

## Architecture
```
User → S3 Bucket -> index.html
```

**Why S3?**
- Simple and cheap 
- Automatically scales
- No server management needed

## What I Would Add With More Time

1. **CloudFront (CDN)** - Add HTTPS and faster global access
2. **Custom Domain** - Use Route53 for a real domain name
3. **CI/CD** - Automatic deployment from GitHub
4. **Monitoring** - CloudWatch alerts for errors
5. **TLS Certs** - USE AWS Certificate Manager (ACM) for further security. 

## Alternative Approaches I Considered

### EC2 + Nginx
- **Pros:** Full control, can run dynamic code
- **Cons:** Need to manage servers, patch OS, costs more (~$10/month)
- **Why not:** Overkill for a static site

### AWS Amplify
- **Pros:** Easy, modern, quick to apply 
- **Cons:** Hides infrastructure details, and has less granular level configuration
- **Why not:** Less learning about AWS services and less involved

## Production Requirements

For a real production site used by multiple dev teams:

### 1. **Security**
- HTTPS (CloudFront + ACM certificate)
- Encrypt S3 bucket at rest
- WAF to block attacks
- IAM roles with minimal permissions

### 2. **Reliability**
- Multi-region S3 replication
- CloudFront for automatic failover
- S3 versioning to rollback mistakes
- Highly Available (HA)

### 3. **Monitoring**
- CloudWatch alarms for errors
- Access logs
- Cost alerts

### 4. **CI/CD Pipeline**
- GitHub Actions to deploy on merge
- Automated tests
- Separate dev/staging/prod environments

### 5. **Team Workflow**
- Terraform remote state (shared S3 bucket)
- Branch protection rules
- Code reviews required

### 6. **Documentation**
- Architecture diagrams
- Runbook for deployments
- Troubleshooting guide