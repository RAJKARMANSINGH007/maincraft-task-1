
# Cloud & DevOps Portfolio - Task 1

## Author

Rajkarman Singh

## Internship

Maincrafts Technology - Cloud Computing & DevOps

## Project Overview

This project demonstrates the development and deployment
of a responsive static portfolio website using AWS cloud
services.

The website is hosted on Amazon S3, with CloudFront CDN
and HTTPS planned as the final deployment stage.

## Technologies Used

- HTML5
- CSS3
- Google Fonts
- FontAwesome
- Git
- GitHub
- Amazon S3
- Amazon CloudFront (Pending)

## Website Features

- Responsive navigation bar
- Hero section with CTA button
- About Me section
- Technical skills
- Three project cards
- Contact section
- Social media links
- Mobile responsive design

## Project Architecture

### Current Architecture

User Browser --> Amazon S3 --> Static Website Files

### Planned Final Architecture

User Browser --> HTTPS --> CloudFront --> HTTP --> Amazon S3

## AWS Configuration

- Region: Asia Pacific (Mumbai)
- Region Code: ap-south-1
- Bucket Name: rajkarman-portfolio-007
- Bucket Type: General Purpose
- Static Website Hosting: Enabled
- Index Document: index.html
- Object Ownership: ACLs Disabled
- Encryption: SSE-S3

## Deployment Steps

1. Created the portfolio using HTML and CSS.
2. Tested the website locally using Live Server.
3. Initialized a Git repository.
4. Committed and pushed the source code to GitHub.
5. Created an Amazon S3 bucket.
6. Uploaded the website files.
7. Enabled static website hosting.
8. Configured bucket-level public access settings.
9. Added a read-only S3 bucket policy.
10. Tested the S3 website endpoint.

## Live Website

- S3 Website: [Open Portfolio](http://rajkarman-portfolio-007.s3-website.ap-south-1.amazonaws.com)

- CloudFront HTTPS URL: Pending

## GitHub Repository

https://github.com/RAJKARMANSINGH007/maincraft-task-1

## Security Configuration

- Public read-only access using s3:GetObject.
- No public upload or delete permissions granted.
- ACLs disabled.
- Server-side encryption enabled.
- HTTPS delivery through CloudFront is pending.

## Current Deployment Status

Amazon S3 static website hosting is complete.

CloudFront distribution creation is currently blocked
by an AWS account verification requirement.

An AWS Support case has been submitted.

CloudFront deployment and HTTPS verification will be
completed after the account restriction is removed.

## Learning Outcomes

- Cloud computing fundamentals
- AWS object storage
- S3 buckets and objects
- IAM permissions and bucket policies
- Static website hosting
- Git version control
- GitHub repository management
- Responsive web development
- CDN and caching fundamentals
- AWS troubleshooting

## Future Improvements

- Complete CloudFront deployment
- Enable HTTPS redirection
- Configure a private S3 origin using OAC
- Implement CI/CD using GitHub Actions
- Automate deployment using AWS CLI
- Explore Infrastructure as Code using Terraform
