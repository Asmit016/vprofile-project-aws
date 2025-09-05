# VProfile AWS Deployment Project

This project demonstrates **DevOps skills** by deploying a multi-tier Java application (VProfile) on **AWS** using:

- EC2 (MySQL, Memcached, RabbitMQ, Tomcat)
- VPC, Security Groups
- Load Balancer + Auto Scaling
- S3 for artifact storage
- ACM + Route53 for HTTPS with custom domain
- Git, Maven, Bash, and AWS CLI

## Architecture
- MySQL → `db01.vprofile.in`
- RabbitMQ → `rmq01.vprofile.in`
- Memcached → `mc01.vprofile.in`
- Tomcat → Auto Scaling Group + ALB + HTTPS

## Deployment Flow
1. Build WAR with Maven  
2. Store artifact in S3  
3. Deploy to Tomcat servers via Auto Scaling  
4. Access app via HTTPS:  
   👉 https://vprofileapp.asmitinfo.xyz/

## Skills Shown
✅ AWS (EC2, S3, ELB, Auto Scaling, ACM, Route53)  
✅ CI/CD basics with Maven & AWS CLI  
✅ Linux server automation with Bash  
✅ Git & GitHub for version control  

---

💡 This repo contains setup scripts, architecture notes, and deployment instructions.
