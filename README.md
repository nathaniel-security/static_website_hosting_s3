# S3 Static Website Hosting Lab

## Overview
This lab walks through deploying a static website to Amazon S3 with public web hosting capabilities. You'll learn how to configure S3 buckets for web hosting, set proper permissions, and deploy your static site.

## Prerequisites
- AWS Account with console access
- AWS CLI installed and configured (`aws configure`)
- Basic understanding of HTML/CSS/JavaScript
- Static website files ready for deployment

## Lab Architecture
```
[Static Website Files] → [S3 Bucket] → [Public Internet Access]
                              ↓
                    [Bucket Policy & Static Hosting]
```

## Step-by-Step Setup

### Step 1: Create S3 Bucket
Create a bucket with a globally unique name (bucket names must be DNS-compliant):

```bash
# Create bucket (replace with your unique bucket name)
aws s3 mb s3://your-unique-bucket-name

# Or create in specific region
aws s3 mb s3://your-unique-bucket-name --region us-east-1
```

**Note:** Bucket name must be globally unique across all AWS accounts.

### Step 2: Enable Static Website Hosting
Configure the bucket for static website hosting via AWS Console or CLI:

```bash
# Create website configuration JSON
cat > website.json <<EOF
{
    "IndexDocument": {
        "Suffix": "index.html"
    },
    "ErrorDocument": {
        "Key": "error.html"
    }
}
EOF

# Apply website configuration
aws s3api put-bucket-website --bucket your-unique-bucket-name --website-configuration file://website.json
```

### Step 3: Configure Bucket Policy for Public Access
First, disable "Block all public access" settings:

```bash
aws s3api put-public-access-block \
    --bucket your-unique-bucket-name \
    --public-access-block-configuration \
    "BlockPublicAcls=false,IgnorePublicAcls=false,BlockPublicPolicy=false,RestrictPublicBuckets=false"
```

Create and apply a bucket policy for public read access:

```bash
# Create bucket policy JSON
cat > bucket-policy.json <<EOF
{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Sid": "PublicReadGetObject",
            "Effect": "Allow",
            "Principal": "*",
            "Action": "s3:GetObject",
            "Resource": "arn:aws:s3:::your-unique-bucket-name/*"
        }
    ]
}
EOF

# Apply bucket policy
aws s3api put-bucket-policy --bucket your-unique-bucket-name --policy file://bucket-policy.json
```

### Step 4: Upload Website Files
Deploy your static website files to the S3 bucket:

```bash
# Upload all files from current directory
aws s3 cp . s3://your-unique-bucket-name/ --recursive --exclude "*.git*" --exclude "README.md"

# Or use sync for incremental updates
aws s3 sync . s3://your-unique-bucket-name/ --delete --exclude "*.git*" --exclude "README.md"
```

Upload specific file types with content headers:
```bash
# Upload HTML files
aws s3 cp index.html s3://your-unique-bucket-name/ --content-type "text/html"

# Upload CSS files
aws s3 cp styles.css s3://your-unique-bucket-name/ --content-type "text/css"

# Upload JavaScript files
aws s3 cp script.js s3://your-unique-bucket-name/ --content-type "application/javascript"
```

### Step 5: Access Your Website
Your website will be available at:
```
http://your-unique-bucket-name.s3-website-[region].amazonaws.com
```

Example:
- US East (N. Virginia): `http://your-bucket.s3-website-us-east-1.amazonaws.com`
- US West (Oregon): `http://your-bucket.s3-website-us-west-2.amazonaws.com`

Find your website endpoint:
```bash
aws s3api get-bucket-website --bucket your-unique-bucket-name
```

## Security Considerations

### Important Security Notes
1. **Public Access**: This configuration makes your bucket publicly readable - only use for static websites
2. **Never store sensitive data** in public S3 buckets
3. **Enable logging** to track access:

```bash
# Enable server access logging
aws s3api put-bucket-logging --bucket your-unique-bucket-name \
    --bucket-logging-status file://logging.json
```

### Cost Optimization
- Enable S3 Intelligent-Tiering for automatic cost optimization
- Set lifecycle policies for old content
- Use CloudFront CDN for better performance and reduced S3 costs

```bash
# Example lifecycle policy for old logs
aws s3api put-bucket-lifecycle-configuration \
    --bucket your-unique-bucket-name \
    --lifecycle-configuration file://lifecycle.json
```

## Advanced Configuration

### Custom Domain (Optional)
To use a custom domain, you'll need:
1. Route 53 hosted zone
2. S3 bucket named exactly as your domain
3. CloudFront distribution (for HTTPS)

### Enable CORS (if needed)
```bash
cat > cors.json <<EOF
{
    "CORSRules": [
        {
            "AllowedOrigins": ["*"],
            "AllowedMethods": ["GET", "HEAD"],
            "AllowedHeaders": ["*"],
            "MaxAgeSeconds": 3000
        }
    ]
}
EOF

aws s3api put-bucket-cors --bucket your-unique-bucket-name --cors-configuration file://cors.json
```

## Monitoring & Maintenance

### Check Bucket Status
```bash
# List all objects
aws s3 ls s3://your-unique-bucket-name/ --recursive

# Get bucket size
aws s3 ls s3://your-unique-bucket-name/ --recursive --summarize | grep "Total Size"

# Check website configuration
aws s3api get-bucket-website --bucket your-unique-bucket-name
```

### Update Content
```bash
# Update single file
aws s3 cp index.html s3://your-unique-bucket-name/ --cache-control max-age=3600

# Sync changes only
aws s3 sync . s3://your-unique-bucket-name/ --delete --exclude "*.git*"
```

## Cleanup
To avoid charges, clean up resources when done:

```bash
# Delete all objects
aws s3 rm s3://your-unique-bucket-name/ --recursive

# Delete bucket
aws s3 rb s3://your-unique-bucket-name

# Or force delete (removes all objects and bucket)
aws s3 rb s3://your-unique-bucket-name --force
```

## Troubleshooting

### Common Issues

1. **403 Forbidden Error**
   - Check bucket policy is correctly applied
   - Ensure public access block is disabled
   - Verify object permissions

2. **404 Not Found**
   - Confirm index.html exists in bucket root
   - Check file names are case-sensitive
   - Verify website hosting is enabled

3. **Slow Loading**
   - Consider enabling CloudFront CDN
   - Optimize images and assets
   - Enable compression

### Debug Commands
```bash
# Check bucket ACL
aws s3api get-bucket-acl --bucket your-unique-bucket-name

# Check object ACL
aws s3api get-object-acl --bucket your-unique-bucket-name --key index.html

# Get bucket policy
aws s3api get-bucket-policy --bucket your-unique-bucket-name
```

## Best Practices

1. **Version Control**: Enable versioning for rollback capability
   ```bash
   aws s3api put-bucket-versioning --bucket your-unique-bucket-name \
       --versioning-configuration Status=Enabled
   ```

2. **Backup**: Keep local copies of all website files

3. **Monitoring**: Enable CloudWatch metrics and alarms

4. **Security**: Regularly audit bucket policies and access logs

5. **Performance**: Use CloudFront for global distribution

## Additional Resources

- [AWS S3 Static Website Hosting Documentation](https://docs.aws.amazon.com/AmazonS3/latest/userguide/WebsiteHosting.html)
- [S3 Pricing](https://aws.amazon.com/s3/pricing/)
- [AWS CLI S3 Commands](https://docs.aws.amazon.com/cli/latest/reference/s3/)
- [S3 Best Practices](https://docs.aws.amazon.com/AmazonS3/latest/userguide/security-best-practices.html)

## Lab Complete!
You've successfully deployed a static website to S3. Your site is now accessible globally with high availability and durability.

---
*Created for Nathaniel's Security & Research Lab*