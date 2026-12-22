# Revana: proposed AWS architecture

Revana runs on AWS so large records from several agencies can be linked quickly, each authority's data stays isolated in its agreed region, and every lead traces back to its source.

## Request flow

1. Agency extracts
2. Amazon S3
3. AWS Glue
4. SageMaker AI
5. Amazon Neptune
6. DynamoDB
7. Officer review
8. Bedrock summary

## Services

### Amazon SageMaker AI

**Role:** Train and host linking and scoring models

Trains entity-resolution models on officer-confirmed links and gradient-boosted scorers on audit outcomes, evaluating each new version before it scores live records.

### Amazon S3

**Role:** Store source extracts and evidence

Holds register, utility, property, CAC and bank-feed extracts with encryption at rest, versioning and per-authority prefixes so evidence is never altered or mixed.

### AWS Glue

**Role:** Standardise records from every agency

Cleans names, addresses and identifiers into one schema before linking, with data-quality checks on every load.

### Amazon Neptune

**Role:** Hold the entity graph

Stores links between businesses, people, premises and accounts so officers can follow how a lead was connected.

### Amazon DynamoDB

**Role:** Keep leads, decisions and audit events

Stores scores, reasons, officer decisions and access events with fast reads for the workspace and dashboards.

### Amazon Bedrock

**Role:** Draft case summaries

Turns confirmed leads into plain-language summaries and answers questions about the register, grounded in the authority's records and edited by an officer.

## Principles

- **Data stays with the authority**. Records remain in the AWS region agreed with each authority, isolated from every other customer.
- **Every link is traceable**. Source extracts are versioned and never edited; each lead links to the original records.
- **Shared only under agreement**. Sources are loaded only under the data-sharing agreements the authority already holds.

## Safeguards

- **Officers decide**. Revana ranks leads. An authorised officer reviews every one before any registration, assessment or audit step.
- **Explainable scores**. Every score lists its main drivers and every link shows which fields agreed, so officers can challenge them.
- **A lead is not a verdict**. A mismatch may have an innocent explanation. Revana presents evidence, not conclusions about anyone.
- **Least-privilege access**. Role-based permissions, encrypted data and a full log of who viewed and decided what.

## MVP scope

We start with one revenue head and a handful of LGAs. Your team shares the register and agreed extracts; Revana links them and ranks leads; officers review each lead and the confirmed results form the first discovery report.

- Register, utility, property, CAC and bank-feed import
- Entity resolution with officer confirmation
- Unregistered and under-declaration leads
- Officer review queue with notes
- Monthly discovery report
