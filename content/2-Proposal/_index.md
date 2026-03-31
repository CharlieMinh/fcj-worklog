---
title: "Proposal"
date: 2026-03-24
weight: 2
chapter: false
pre: " <b> 2. </b> "
---

# Proposal: A Smart Platform for EV Charging

### 1. The Big Picture

I am proposing a modern, all-in-one software platform to streamline how we manage our electric vehicle (EV) charging stations. This system will handle everything from the moment a driver books a spot to the final payment, making the entire process digital and efficient.

It’s designed for everyone involved:
- **Drivers** get an easy-to-use app to find stations, book times, and pay.
- **Our Staff** get powerful tools to manage operations smoothly.
- **Administrators** get a full overview to monitor and control the entire network.

This platform connects our user-facing app with a robust backend system, all running on reliable cloud technology. By integrating with trusted services like VNPay for payments and AWS for infrastructure, we can deliver a seamless, professional experience that sets us apart.

---

### 2. The Challenge We Face

As more people switch to EVs, managing our charging stations with manual or outdated systems is becoming a major bottleneck. 

Current challenges include:
- Drivers can't easily see which charging spots are free.
- The booking and payment process is often clunky and slow.
- It's hard to enforce rules, like when a car overstays its welcome.
- Our internal systems don't talk to each other, creating data silos and inefficiency.
- The user experience is inconsistent, leading to frustration for both drivers and our staff.

Without a unified platform, we risk losing customers to competitors and struggling with high operational costs.

---

#### The Solution: A Unified Digital Platform

My proposal is to build a single, smart platform that solves these problems by connecting everything and everyone.

This platform will provide:
- **For Drivers**: A simple, modern web app for booking, managing charging sessions, and paying securely.
- **For Operations**: A centralized dashboard for our staff to monitor station status, manage bookings, and handle any issues in real-time.
- **For the Business**: A scalable system that automates billing, tracks revenue, and provides valuable data for future growth.

Key features include:
- Real-time station availability and booking.
- Automated invoicing and digital payments with VNPay.
- A loyalty system to reward repeat customers.
- Smart alerts for our team to manage the network effectively.

---

#### The Payoff: Why This Matters

Investing in this platform will deliver significant returns:
- **Happier Customers**: A smooth, predictable experience will keep drivers coming back.
- **Increased Revenue**: Optimized scheduling means more cars can be charged per day.
- **Lower Costs**: Automating tasks reduces the need for manual intervention and administrative overhead.
- **Future-Ready**: A modern, scalable architecture allows us to easily add more stations and features as we grow.
- **Better Decisions**: Centralized data gives us the insights we need to run the business more effectively.

---

### 3. How It Works: The Architecture

The system is built with a modern, multi-layered architecture to ensure it is reliable, secure, and easy to maintain.

- **Frontend**: A user-friendly web application that drivers and staff interact with.
- **Backend**: The "brain" of the operation, handling all business logic, payments, and data.
- **Cloud Infrastructure**: Hosted on Amazon Web Services (AWS) for world-class reliability and scalability.

This clear separation ensures that we can update the user interface without disrupting backend operations, and vice-versa, making the entire system more robust and adaptable for the future.

The platform follows a **full-stack layered architecture** with clear separation between frontend, backend, and data layers.

End users access the frontend via CloudFront, which serves static assets from Amazon S3. The frontend communicates with backend APIs through a centralized Axios client with JWT authentication. API requests are routed via Nginx to the Spring Boot backend. Data is stored in Amazon RDS for SQL Server.

![EV Charging System Architecture](/images/2-Proposal/aws-ev-architecture.png)

| Component | Service / Technology |
| --------------------- | -------------------------- |
| Frontend Framework | React (Vite) |
| Frontend Hosting | Amazon S3 |
| CDN Delivery | Amazon CloudFront |
| State Management | Redux (Auth) + Local State |
| API Communication | Axios + Interceptors |
| Map Integration | AWS Map |
| Reverse Proxy | Nginx |
| Backend Framework | Spring Boot 3.5.6 |
| Programming Language | Java 17 |
| API Layer | REST Controllers |
| Business Layer | Service Interfaces |
| Persistence Layer | JPA + Hibernate |
| Database | Amazon RDS for SQL Server |
| Authentication | JWT + OAuth2 |
| Payment Gateway | VNPay |
| Email Notification | SMTP + Thymeleaf |
| Background Jobs | Scheduler + Async |

---

#### Frontend Architecture

The frontend is structured using a **role-based and domain-oriented approach**:

- **Pages layer**: divided by roles (driver, staff, admin)
- **Components layer**: reusable UI + business components
- **API layer**: domain-based API modules with shared Axios instance
- **Layouts**: separate shells for public users and internal users
- **Routing**: protected routes with role-based access control

Current architecture follows a **layered page-based approach**, with business logic still partially embedded in pages.

Future direction:

- Transition to **feature-based modules**
- Introduce **React Query for server state**
- Standardize API layer and response handling
- Apply lazy loading and code splitting

---

#### Backend Architecture

The backend follows a standard layered architecture:

- Controller → Service → Repository
- Domain modules:
  - Authentication
  - Booking
  - Charging Session
  - Payment
  - Loyalty
  - Compliance
  - Notification

---

### 4. Technical Implementation

#### Workflow Engine Approach

The system uses a **rule-based workflow engine** instead of AI:

- Slot must be available before booking
- Max consecutive slot rules enforced
- Booking confirmation generates QR
- Charging session tracked and billed automatically
- Payment validated via VNPay
- Violations grouped and escalated

Frontend complements this by:

- Managing booking flow and validation UI
- Simulating charging progress (SOC) during session
- Handling multi-step workflows (booking → charging → payment)

---

#### Technical Requirements

- **Frontend**: React + Vite, Axios, JWT, role-based routing
- **Backend**: Spring Boot, REST API, security
- **Database**: Amazon RDS SQL Server
- **Cloud**: AWS S3, CloudFront, EC2, Map
- **Payment**: VNPay
- **Notification**: SMTP
- **State Management**: Redux (auth) + future React Query

---

### 5. Timeline & Milestones

- **Week 7-8**: Core backend + frontend structure setup
- **Week 8**: Booking + session workflows
- **Week 9**: Payment + notification + map integration
- **Week 10**: Loyalty + compliance + admin features
- **Week 11**: Testing + optimization
- **Week 12**: Deployment + go-live

---

### 6. Budget Estimation

The infrastructure cost is estimated based on the proposed AWS architecture, including **Amazon S3, CloudFront, EC2, RDS (SQL Server), Route 53, Amazon SES, and AWS Map (Location Service)**.

The pricing follows a **pay-as-you-go model**, allowing the system to scale with usage. The following estimation reflects a **Minimum Viable Product (MVP)** deployment.

#### Assumptions

- Single AWS region
- One EC2 instance running continuously (730 hours/month)
- One RDS SQL Server instance (Single-AZ)
- Moderate traffic usage
- ~10,000 emails/month
- AWS Map usage within free tier
- No auto-scaling or load balancer included

#### Estimated Monthly Cost

| Service | Configuration | Cost (USD/month) |
|--------|--------------|------------------|
| EC2 | t3.small | ~15.18 |
| RDS SQL Server | db.t3.small | ~26.28 |
| CloudFront | Free tier | 0.00 |
| Route 53 | Hosted zone | ~0.50 |
| Amazon SES | 10,000 emails | ~1.00 |
| AWS Map | Free tier | 0.00 |
| **Total (MVP)** |  | **~42.96 USD/month** |

#### Optional Upgrade

| Service | Upgrade | Additional Cost |
|--------|--------|----------------|
| CloudFront | Pro plan | +15.00 USD |

**Total with upgrade:** ~57.96 USD/month

#### Variable Costs

Additional costs may vary depending on usage:

- Amazon S3 storage
- RDS storage and backup
- Data transfer (CloudFront / EC2)
- Domain registration
- VNPay transaction fees

#### Summary

The system can operate at a low initial cost of approximately:

- **~43 USD/month (MVP)**
- **~58 USD/month (enhanced configuration)**

This cost-efficient setup supports early deployment while allowing scalability for future growth.

---

### 7. Risk Assessment

#### Additional Frontend Risks

- Over-reliance on localStorage/sessionStorage
- Inconsistent API usage across modules
- Large bundle size and performance issues
- Polling overload on backend
- Navigation inconsistency

#### Mitigation

- Introduce React Query
- Standardize API layer
- Implement lazy loading
- Reduce polling frequency
- Improve state management strategy

---

### 8. Expected Outcomes

#### Technical Improvements

- Full-stack integration between frontend and backend
- Improved system performance and UX
- Reduced coupling and better modularization
- More reliable and scalable architecture

#### Long-term Value

- Ready for microservices evolution
- Support mobile apps and external integrations
- Enable analytics and optimization
- Strong foundation for EV ecosystem expansion