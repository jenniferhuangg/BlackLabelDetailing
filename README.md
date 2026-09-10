# Black Label Detailing

A full-stack car detailing booking platform built to manage customer appointments, payments, employee availability, and business operations.

Customers can browse detailing services, view available appointment times, book services, and complete payments online. Administrators can manage bookings, worker availability, services, pricing, and payments through a dedicated dashboard.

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
- Configure business hours
- View payments and revenue
- Handle cancellations and refunds
- Mark jobs as completed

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
