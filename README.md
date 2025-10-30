# AWS Certified Cloud Practitioner - Practical Projects

A comprehensive Next.js learning platform that covers all topics in the AWS Cloud Practitioner certification through hands-on projects and practical implementation.

## 📚 Exam Domain Overview

This repository covers all four domains of the AWS Cloud Practitioner exam:

- **Domain 1**: Cloud Concepts (24%)
- **Domain 2**: Security and Compliance (30%)
- **Domain 3**: Cloud Technology and Services (34%)
- **Domain 4**: Billing, Pricing, and Support (12%)

---

## 🎯 Domain 1: Cloud Concepts (24%)

### Module 1.1: AWS Cloud Benefits

**Project**: Build a multi-page showcase demonstrating the 6 pillars of AWS Cloud benefits

**Pages to Create**:

- `/cloud-benefits/scalability` - Interactive demo showing horizontal scaling
- `/cloud-benefits/elasticity` - Visual explanation of on-demand resource allocation
- `/cloud-benefits/global-reach` - Map showing AWS global infrastructure
- `/cloud-benefits/resilience` - Demo of fault tolerance and availability
- `/cloud-benefits/agility` - Time-to-market comparison chart
- `/cloud-benefits/pay-as-you-go` - Cost calculator showing usage-based pricing

**Key Implementation**:

- Create a landing page with cards for each benefit
- Use Tailwind animations for interactive elements
- Implement responsive charts showing before/after AWS adoption
- Add real-world case studies as examples

### Module 1.2: AWS Well-Architected Framework

**Project**: Interactive Well-Architected Framework Assessment Tool

**Pages to Create**:

- `/well-architected/operational-excellence` - Checklist and best practices
- `/well-architected/security` - Security pillar explanation and examples
- `/well-architected/reliability` - Reliability patterns and diagrams
- `/well-architected/performance` - Performance optimization strategies
- `/well-architected/cost-optimization` - Cost management strategies
- `/well-architected/sustainability` - Sustainability best practices

**Key Implementation**:

- Create interactive checklists for each pillar
- Build a self-assessment tool with scoring
- Add visual diagrams explaining each principle
- Include AWS service recommendations for each pillar

### Module 1.3: Cloud Adoption Framework

**Project**: Cloud Migration Planning Tool

**Pages to Create**:

- `/migration/6rs` - Visualization of the 6 R's (Rehost, Refactor, etc.)
- `/migration/strategy` - Migration strategy decision tree
- `/migration/cloud-native` - Cloud-native vs. lift-and-shift comparison
- `/migration/caf` - AWS Cloud Adoption Framework overview

**Key Implementation**:

- Create an interactive decision tree for migration strategies
- Build comparison tables (on-premises vs. cloud)
- Add timeline visualizations for migration phases
- Include risk assessment tools

---

## 🔒 Domain 2: Security and Compliance (30%)

### Module 2.1: AWS Shared Responsibility Model

**Project**: Interactive Responsibility Matrix Dashboard

**Pages to Create**:

- `/security/shared-responsibility` - Visual matrix showing AWS vs. customer responsibilities
- `/security/security-pillar` - Security pillar deep dive
- `/security/compliance` - Compliance frameworks explained

**Key Implementation**:

- Create an interactive table showing responsibilities by service
- Build expandable sections for each responsibility
- Add icons and visual indicators for different responsibility types

### Module 2.2: AWS IAM (Identity and Access Management)

**Project**: IAM Policy Builder and Demonstrator

**Pages to Create**:

- `/iam/users-groups-roles` - Visual explanation of IAM entities
- `/iam/policies` - Policy builder interface
- `/iam/access-keys` - Access key management demo
- `/iam/mfa` - Multi-factor authentication setup flow

**Key Implementation**:

- Build a visual IAM policy builder with JSON editor
- Create interactive diagrams showing IAM relationships
- Add policy testing tool with permission checker
- Implement a role simulation demo

### Module 2.3: AWS Security Services

**Project**: Security Services Configurator

**Pages to Create**:

- `/security/shield` - AWS Shield DDoS protection demo
- `/security/waf` - Web Application Firewall configuration
- `/security/kms` - Key Management Service usage examples
- `/security/cloudtrail` - CloudTrail log viewer simulator
- `/security/guardduty` - Threat detection dashboard mockup
- `/security/security-hub` - Centralized security findings aggregator

**Key Implementation**:

- Create configuration wizards for each service
- Build simulated dashboards showing security events
- Add interactive security posture checker
- Include before/after security posture comparisons

### Module 2.4: Compliance and Governance

**Project**: Compliance Checklist and Resources Manager

**Pages to Create**:

- `/compliance/artifact` - AWS Artifact resource browser
- `/compliance/frameworks` - SOC, HIPAA, PCI DSS overview
- `/compliance/auditing` - Audit trail visualization
- `/compliance/controls` - Security controls implementation guide

**Key Implementation**:

- Create a compliance framework selector
- Build interactive checklists for each framework
- Add compliance score calculator
- Include downloadable compliance reports template

---

## 💻 Domain 3: Cloud Technology and Services (34%)

### Module 3.1: Compute Services

**Project**: EC2 Instance Launcher and Lambda Function Builder

**Pages to Create**:

- `/compute/ec2` - EC2 instance comparison and selector
- `/compute/lambda` - Serverless function configurator
- `/compute/elastic-beanstalk` - PaaS deployment demonstrator
- `/compute/ecs` - Container orchestration overview
- `/compute/batch` - Batch processing scheduler

**Key Implementation**:

- Build an EC2 instance type selector with filter options
- Create a Lambda function template generator
- Add an interactive pricing calculator for compute services
- Implement a serverless vs. EC2 decision helper

### Module 3.2: Storage Services

**Project**: S3 Bucket Manager and Storage Tier Optimizer

**Pages to Create**:

- `/storage/s3` - S3 bucket configurator with storage classes
- `/storage/ebs` - EBS volume type selector
- `/storage/efs` - Elastic File System use cases
- `/storage/glacier` - Cold storage archive strategy
- `/storage/storage-gateway` - Hybrid storage solutions

**Key Implementation**:

- Create S3 storage class decision maker based on access patterns
- Build a data lifecycle policy editor
- Add storage cost optimizer tool
- Implement transfer acceleration comparison

### Module 3.3: Database Services

**Project**: Database Selection Tool and RDS Configuration Wizard

**Pages to Create**:

- `/databases/rds` - Relational database setup wizard
- `/databases/dynamodb` - NoSQL database designer
- `/databases/redshift` - Data warehousing overview
- `/databases/documentdb` - MongoDB-compatible service
- `/databases/database-comparison` - Database selection helper

**Key Implementation**:

- Build a database selection wizard with use case matching
- Create RDS instance configuration tool
- Add database migration strategy planner
- Implement read replica architecture visualizer

### Module 3.4: Networking Services

**Project**: VPC Designer and Network Topology Builder

**Pages to Create**:

- `/networking/vpc` - VPC wizard with CIDR calculator
- `/networking/subnets` - Subnet configuration tool
- `/networking/security-groups` - Security group rule builder
- `/networking/route53` - DNS configuration simulator
- `/networking/direct-connect` - Hybrid connectivity planner
- `/networking/cloudfront` - CDN performance demonstrator

**Key Implementation**:

- Create an interactive VPC topology diagram builder
- Build CIDR block calculator and validator
- Add network security configuration checker
- Implement latency-based routing demo

---

## 💰 Domain 4: Billing, Pricing, and Support (12%)

### Module 4.1: AWS Pricing Models

**Project**: Cost Estimator and Pricing Model Comparison Tool

**Pages to Create**:

- `/pricing/on-demand` - On-demand pricing calculator
- `/pricing/reserved` - Reserved instance savings calculator
- `/pricing/spot` - Spot instance bidding simulator
- `/pricing/savings-plans` - Savings Plans optimizer
- `/pricing/comparison` - Side-by-side pricing comparison

**Key Implementation**:

- Build an interactive pricing calculator with service selection
- Create a reserved instance recommendation engine
- Add spot instance interruption estimator
- Implement savings potential analyzer

### Module 4.2: AWS Cost Management Tools

**Project**: Cost Dashboard and Budget Manager

**Pages to Create**:

- `/cost/explorer` - Cost Explorer data visualizer
- `/cost/budgets` - Budget creation and alert configurator
- `/cost/rightsizing` - Resource rightsizing recommendations
- `/cost/credits` - AWS credits tracker
- `/cost/reports` - Custom cost report builder

**Key Implementation**:

- Create interactive charts for cost visualization
- Build budget alert configuration wizard
- Add cost anomaly detection simulator
- Implement cost allocation tags manager

### Module 4.3: AWS Support Plans

**Project**: Support Plan Comparison and Service Health Dashboard

**Pages to Create**:

- `/support/plans` - Support plan comparison table
- `/support/service-health` - AWS Service Health dashboard mockup
- `/support/support-center` - Support ticket simulator
- `/support/documentation` - Quick reference guide library

**Key Implementation**:

- Build an interactive support plan selector
- Create a support case priority calculator
- Add service health status checker
- Implement quick documentation search

---

## 🚀 Getting Started

### Prerequisites

- Node.js 18+ and npm/yarn
- AWS Account (Free Tier eligible)
- Basic knowledge of Next.js and Tailwind CSS

### Installation

```bash
# Navigate to the project directory
cd aws-cp-learning

# Install dependencies
npm install

# Run the development server
npm run dev
```

Open [http://localhost:3000](http://localhost:3000) to view the application.

> **Note**: The project structure is located in the `aws-cp-learning` subdirectory.

### Project Structure

```
/
├── app/                          # Next.js app directory
│   ├── (topics)/                 # Topic-based routing
│   │   ├── cloud-benefits/       # Domain 1: Cloud Benefits
│   │   ├── well-architected/     # Domain 1: Well-Architected Framework
│   │   ├── security/             # Domain 2: Security
│   │   ├── iam/                  # Domain 2: IAM
│   │   ├── compute/              # Domain 3: Compute
│   │   ├── storage/              # Domain 3: Storage
│   │   ├── databases/            # Domain 3: Databases
│   │   ├── networking/           # Domain 3: Networking
│   │   ├── pricing/              # Domain 4: Pricing
│   │   ├── cost/                 # Domain 4: Cost Management
│   │   └── support/              # Domain 4: Support
│   ├── layout.tsx                # Root layout
│   └── page.tsx                  # Homepage
├── components/                   # Reusable components
│   ├── calculators/              # Calculator components
│   ├── charts/                   # Visualization components
│   ├── wizards/                  # Configuration wizards
│   └── ui/                       # Basic UI components
├── lib/                          # Utilities and AWS SDK integration
│   ├── aws/                      # AWS service wrappers
│   └── utils/                    # Helper functions
└── public/                       # Static assets

```

## 📖 Learning Path

1. **Start with Domain 1** - Build foundational understanding of cloud concepts
2. **Move to Domain 2** - Learn security and compliance fundamentals
3. **Explore Domain 3** - Get hands-on with AWS services
4. **Finish with Domain 4** - Master billing and support

Each module includes:

- Learning objectives
- Key concepts explained
- Hands-on exercises
- Quiz questions
- Real-world scenarios

## 🧪 Features

- **Interactive Learning** - Hands-on projects for each topic
- **Visual Components** - Charts, diagrams, and interactive tools
- **Real AWS Integration** - Connect to actual AWS services
- **Responsive Design** - Mobile-first approach with Tailwind CSS
- **Progress Tracking** - Track your learning across modules

## 🎓 Exam Tips

- Complete all hands-on projects to reinforce concepts
- Take notes in each module's dedicated section
- Review the summary cards at the end of each domain
- Practice with the built-in quiz questions
- Use the AWS console alongside the learning materials

## 📝 Notes

- All AWS operations use the Free Tier when possible
- Mock data is used where real AWS integration isn't required
- Focus on understanding concepts before implementation
- Each module can be completed independently

## 🤝 Contributing

Contributions are welcome! Please read our contributing guidelines first.

## 📄 License

This project is for educational purposes only.

---

## 🔗 Additional Resources

- [AWS Certified Cloud Practitioner Exam Guide](https://d1.awsstatic.com/training-and-certification/docs-cloud-practitioner/AWS_Certified_Cloud_Practitioner_Exam_Guide_v2.1.pdf)
- [AWS Training and Certification](https://aws.amazon.com/training/)
- [AWS Documentation](https://docs.aws.amazon.com/)
- [AWS Well-Architected Framework](https://aws.amazon.com/architecture/well-architected/)

Happy Learning! 🚀
# AWS-Cloud-Practitioner-Learnings
