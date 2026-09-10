# Black Label Detailing

Black Label Detailing is a full-stack car detailing booking and business management platform built to simplify appointment scheduling, payments, worker availability, and day-to-day operations.

The platform allows customers to browse detailing services, view available appointment times, book services, and complete payments online. Administrators can manage bookings, employees, availability, pricing, payments, and business settings through a dedicated dashboard.

A future expansion will introduce a **marketplace for smaller car detailing businesses**, allowing independent companies to manage their own services, bookings, workers, and customers through the same platform.

## Features

### Customer

- Browse detailing services, pricing, and estimated duration
- View real-time appointment availability
- Enter customer and vehicle information
- Book detailing appointments
- Pay deposits or full amounts through Stripe
- Receive booking confirmations and reminders
- Cancel or reschedule appointments

### Admin

- View and manage bookings
- Assign worker availability
- Block unavailable time slots
- Manage services, pricing, and duration
- Configure business hours and scheduling buffers
- View payment history and revenue
- Handle cancellations and refunds
- Mark detailing jobs as completed

## Upcoming Marketplace

The platform is being expanded into a marketplace designed for smaller automotive detailing businesses.

Planned marketplace features include:

- Business-specific storefronts
- Independent service and pricing management
- Worker and availability management
- Customer booking and payment processing
- Business dashboards and analytics
- Multi-business account support
- Centralized marketplace discovery
- Business onboarding and account management

This will allow smaller detailing companies to access booking, payment, scheduling, and operational tools without needing to build their own software infrastructure.

## Tech Stack

### Frontend

- Next.js
- React
- TypeScript
- Tailwind CSS
- React Hook Form
- Zod

### Backend

- AWS Lambda
- Amazon API Gateway
- Node.js
- TypeScript
- Prisma ORM

### Database

- Amazon RDS
- PostgreSQL

### AWS Services

- S3
- CloudFront
- Lambda
- API Gateway
- RDS
- Cognito
- SQS
- EventBridge
- Secrets Manager
- CloudWatch

### Other Technologies

- Stripe
- Terraform
- GitHub Actions
- Amazon SES
- Twilio

## Architecture

```text
Next.js Frontend
       |
       v
S3 + CloudFront
       |
       v
   API Gateway
       |
       v
     Lambda
   /    |    \
  v     v     v
 RDS  Stripe  SQS
                |
                v
              Lambda

EventBridge
    |
    v
Scheduled Lambda Jobs
````

## Core Engineering

### Double-Booking Prevention

Booking requests use PostgreSQL transactions, constraints, and concurrency controls to prevent multiple customers from reserving the same appointment slot.

### Payment Idempotency

Stripe idempotency keys are used to prevent duplicate charges when payment requests are retried.

### Booking and Payment Consistency

The platform is designed to handle partial failures where a payment succeeds but the booking operation fails, reducing inconsistencies between payment and appointment records.

### Payment Reconciliation

Scheduled background jobs compare Stripe transactions with internal booking records to detect missed webhooks or inconsistent payment states.

### Asynchronous Processing

SQS and EventBridge support background workflows such as:

* Booking confirmation emails
* SMS notifications
* Appointment reminders
* Customer review requests
* Payment reconciliation

## Infrastructure

AWS infrastructure is managed using Terraform, allowing resources to be version-controlled and deployed consistently.

```text
terraform/
├── main.tf
├── variables.tf
├── outputs.tf
├── lambda.tf
├── api_gateway.tf
├── rds.tf
├── s3.tf
├── cloudfront.tf
├── sqs.tf
├── cognito.tf
└── iam.tf
```

## CI/CD

GitHub Actions is used for continuous integration and deployment.

```text
Pull Request
     |
     v
   Lint
     |
     v
 Typecheck
     |
     v
   Tests
     |
     v
   Build
     |
     v
Terraform / AWS Deployment
```

AWS authentication uses GitHub OIDC and IAM roles rather than long-lived AWS access keys.

## Security

* AWS IAM least-privilege permissions
* GitHub OIDC authentication
* AWS Secrets Manager for credentials and API keys
* Cognito authentication for protected admin functionality
* Stripe webhook signature verification
* Server-side input validation

## Privacy and Source Code

This project is being developed for a real business, so the full source code is kept private to protect proprietary business logic, infrastructure configurations, authentication details, and other sensitive implementation information.

This repository is intended to showcase the platform’s architecture, features, technologies, and engineering decisions without exposing private production code.

## Future Improvements

* Marketplace for independent detailing businesses

```

One small improvement I made is wording the privacy section as **“not publicly available”** rather than saying the code “cannot be shared,” which sounds more professional and avoids implying a legal restriction unless one actually exists.
```
