# Automated File Backup System using AWS S3, Lambda and SES

## Project Overview

This project implements an automated file backup notification system using Amazon Web Services (AWS).

Whenever a user uploads a file to an Amazon S3 bucket, an AWS Lambda function is automatically triggered. Lambda processes the upload event and Amazon SES sends an email notification confirming successful file storage.

## Architecture Diagram

```mermaid
flowchart TD
    A["User"] -->|"Uploads a file"| B["Amazon S3 Bucket"]
    B -->|"Object Created Event"| C["AWS Lambda Function"]
    C -->|"Send Email Request"| D["Amazon SES"]
    D -->|"Email Notification"| E["User Email Inbox"]

    C -.->|"Execution Logs"| F["Amazon CloudWatch"]

    G["AWS IAM Role"] -.->|"Permissions"| C
    G -.->|"S3 and SES access"| B
    G -.->|"Email sending permission"| D
```

### Architecture Explanation

1. **User:** Uploads a file to the cloud.
2. **Amazon S3:** Stores the uploaded file securely.
3. **S3 Event Notification:** Detects a new file upload and triggers Lambda.
4. **AWS Lambda:** Executes Python code to process the upload event.
5. **Amazon SES:** Sends an email notification.
6. **Amazon CloudWatch:** Stores Lambda execution logs.
7. **AWS IAM:** Provides permissions required for the services.

## AWS Services Used

| Service | Purpose |
|---|---|
| Amazon S3 | Cloud file storage |
| AWS Lambda | Serverless event processing |
| Amazon SES | Email notifications |
| AWS IAM | Access and permissions management |
| Amazon CloudWatch | Monitoring and logging |

## Technologies Used

- AWS Management Console
- Python 3.12
- Boto3
- Amazon Web Services

## Implementation Steps

1. Created an Amazon S3 bucket.
2. Verified an email identity in Amazon SES.
3. Created an IAM execution role.
4. Created a Python Lambda function.
5. Connected S3 event notifications to Lambda.
6. Integrated Lambda with Amazon SES.
7. Uploaded a test file.
8. Monitored Lambda execution using CloudWatch.
9. Verified the email notification.

## Project Screenshots

Screenshots are available in the `screenshots/` folder.

- S3 bucket creation
- Uploaded files in S3
- Lambda function configuration
- Python Lambda code
- CloudWatch execution logs
- Successful email notification

## Security

- S3 bucket configured as private.
- AWS credentials are not published.
- Email addresses are replaced with placeholders in public code.
- IAM permissions are used for service access.

## Learning Outcomes

- Understanding cloud storage using Amazon S3.
- Learning serverless computing with AWS Lambda.
- Understanding event-driven architecture.
- Integrating AWS SES for email notifications.
- Managing permissions using IAM.
- Monitoring applications using CloudWatch.

## Conclusion

The Automated File Backup System demonstrates the integration of multiple AWS services to create an event-driven cloud solution. It reduces manual notification work and provides practical experience with serverless cloud architecture.

**Project Status:** Successfully implemented and tested.

**Cloud Platform:** Amazon Web Services (AWS)
