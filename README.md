## Jenkins CI/CD Pipeline

### Steps:
1. Jenkins installed on Ubuntu VM
2. Pipeline configured using Jenkinsfile
3. Stages:
   - Build (pip install)
   - Test (pytest)
   - Deploy (Flask app run)

### Trigger:
- GitHub webhook triggers pipeline on push

### Notifications:
- Email alerts on success/failure


## GitHub Actions CI/CD

### Workflow:
- Triggered on push to main & staging
- Release tag triggers production deployment

### Jobs:
1. Install Dependencies
2. Run Tests
3. Deploy to Staging
4. Deploy to Production

### Secrets:
- Stored in GitHub Secrets for security

