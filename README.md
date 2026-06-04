LADOKE AKINTOLA UNIVERSITY OF TECHNOLOGY

FACULTY OF COMPUTING AND INFORMATICS

DEPARTMENT OF CYBERSECURITY 

COURSE CODE

CYB 308

COURSE TITLE

DATA PRIVACY AND SECURITY / BIG DATA 

PROJECT TITLE

DATA PRIVACY COMPLIANCE AUDIT FRAMEWORK AND DATA PROTECTION IMPACT ASSESSMENT (DPIA) FOR A BIG DATA SYSTEMS PLATFORM

CASE STUDY

NEXACART TECHNOLOGIES LIMITED

PREPARED BY

AJAYI VICTORY

SUBMITTED TO

PROF. OMOTOSHO



GROUP MEMBERS

TABLE OF CONTENTS

COVER PAGE

EXECUTIVE SUMMARY

CHAPTER 1: INTRODUCTION & COMPANY PROFILE

1.1 Background of the Study (NexaCart Profile)

1.2 Objectives of the Compliance Audit

1.3 Primary Regulatory Frameworks (NDPR 2019 / GDPR)

CHAPTER 2: BIG DATA ARCHITECTURE & DATA FLOW MAPPING

2.1 Technical Architecture of the Big Data Pipeline

2.2 Data Mapping Across Ingestion, Storage, Processing, and Activation

2.3 Identification of Personal Identifiable Information (PII) Assets

CHAPTER 3: COMPLIANCE AUDIT & LAWFUL BASIS ASSESSMENT

3.1 Data Minimization and Purpose Limitation Gaps

3.2 Processing Activities and Lawful Basis Risk Register

3.3 Data Protection Impact Assessment (DPIA) Risk Matrix

CHAPTER 4: PRIORITIZED REMEDIATION ROADMAP

4.1 The 30-60-90 Day Implementation Timeline

4.2 Audit Conclusion & Final Recommendations


CHAPTER 1: INTRODUCTION & COMPANY PROFILE

1.1 Background of the Study (NexaCart Profile)

NexaCart Technologies Limited is a fast-growing, multi-tenant digital commerce and automated logistics enterprise operating within the Federal Republic of Nigeria. Built on modern cloud architecture, NexaCart manages an expansive supply chain network, connecting thousands of local merchants with millions of urban consumers. The platform processes high-velocity, high-volume consumer datasets (Big Data) to handle daily transactions, calculate dynamic delivery routing, manage warehouse inventories, and feed automated machine learning loops for personalized marketing.

In the modern digital economy, data has become the primary asset for retail platforms. NexaCart captures every digital footprint left by its users ranging from active inputs like names and payment tokens to passive footprints like real-time screen scrolling behavior and device metadata. By aggregating these streams into a massive cloud data lake, the company builds comprehensive consumer behavioral profiles.

Because NexaCart exercises direct authority over how this consumer data is collected, organized, and utilized, it is legally classified as a Data Controller under Nigerian law. Conversely, the individual shoppers and vendors using the platform are classified as Data Subjects. Given the high risks associated with centralizing sensitive financial, identity, and location tracking data, NexaCart must undergo independent architectural audits to ensure that its automated analytical engines do not infringe upon the fundamental constitutional privacy rights of Nigerian citizens.

1.2 Statement of the Compliance Problem

As Big Data analytics engines grow more advanced, data engineering practices often outpace regulatory compliance frameworks. At NexaCart, a significant operational gap has emerged between backend software development and the legal requirements of data protection. To maximize corporate revenue, data teams frequently implement aggressive data ingestion protocols—such as continuous background tracking and automated consumer wealth profiling—without assessing the legal risks.
In Nigeria, the regulatory landscape has shifted dramatically. Historically, data privacy was governed loosely under sector-specific guidelines. However, with the establishment of corporate enforcement mechanisms, data controllers can no longer operate under the radar. The regulatory body now actively monitors tech platforms, imposing heavy financial and legal penalties on companies that harvest consumer data illegally.

Furthermore, because NexaCart operates a modern cloud infrastructure that routinely routes web traffic across international borders, its big data storage practices fall under international compliance scrutiny. If NexaCart retains unstructured user information indefinitely, ignores consumer data-deletion requests, or bundles invasive tracking permissions into complex terms of service, it faces critical regulatory risks. This non-compliance could lead to catastrophic statutory fines, class-action lawsuits, and permanent damage to its corporate brand.

1.3 Objectives of the Privacy Audit

This comprehensive technical and legal privacy audit is designed to systematically evaluate NexaCart's big data platform. The specific objectives of this study are:
To trace and document the lifecycle of personal consumer data across NexaCart's entire distributed cloud pipeline, establishing a clear line of sight from ingestion to analytics.

To verify compliance with the core principles of Data Minimization and Purpose Limitation, determining whether the company harvests more data than is structurally necessary to run an e-commerce platform.

To conduct a formal Data Protection Impact Assessment (DPIA) on automated behavioral profiling, background tracking, and AI-driven consumer categorization loops.
To identify technical and organizational security vulnerabilities within the data lake storage tiers that could lead to unauthorized data exposures or compliance failures.
To deliver an actionable, prioritized Remediation Roadmap that provides the engineering and executive teams with a step-by-step framework to achieve full compliance under relevant laws.

1.4 Scope and Limitations of the Framework

The scope of this audit framework is strictly focused on the digital systems, cloud repositories, data routing protocols, and automated analytical workflows managed directly by NexaCart Technologies Limited. It covers all data streams passing through the consumer-facing mobile applications (iOS and Android), the web frontend platform, the internal logistics management systems, and third-party API integrations (such as payment gateways and bulk marketing services).

Audit Limitations

While this framework is comprehensive, certain operational limitations must be noted:
Fictional Modeling: Because NexaCart is a fictional entity designed to simulate a real-world enterprise, physical security controls (such as biometric access to on-premise server rooms) and internal staff behavioral logs are evaluated based on hypothetical architectural models rather than active observation.
Third-Party Black Boxes: The audit evaluates data sent to external advertising networks (e.g., Meta Pixel) and banking APIs at the point of egress (departure). It cannot audit the internal code structures of those independent third-party companies.
Dynamic Cloud Infrastructure: Big Data pipelines built on cloud environments change rapidly. This audit provides a definitive assessment of the platform's architectural state as of May 2026.



1.5 Primary Regulatory Frameworks Applied (NDPR vs. GDPR)
To build a bulletproof compliance framework, NexaCart's operations are audited concurrently against two major regulatory standards. This dual-framework approach ensures that the company remains protected both locally and internationally.
┌────────────────────────────────────────────────────────┐ │ COMPLIANCE JURISDICTION │ └───────────────────────────┬────────────────────────────┘ │ ┌─────────────┴─────────────┐ ▼ ▼ ┌─────────────────────┐ ┌─────────────────────┐ │ NIGERIAN │ │ INTERNATIONAL │ │ NDPR 2019 / NDPA │ │ GDPR │ │ Enforced by NDPC │ │ Extraterritorial │ └─────────────────────┘ └─────────────────────┘

1. The Nigerian Framework: NDPR 2019 and NDPA
The baseline for local compliance is anchored to the Nigeria Data Protection Regulation (NDPR 2019) and the Nigeria Data Protection Act (NDPA), which are actively enforced by the Nigeria Data Protection Commission (NDPC). Under this regime, data controllers must process data fairly, lawfully, and transparently. The NDPA classifies large-scale e-commerce platforms as "Data Controllers of Major Importance."
Failing an official NDPC audit or suffering a data breach due to negligence carries a maximum statutory fine of up to 2% of the company's annual gross turnover from the preceding fiscal year, along with potential criminal liability for corporate directors.
2. The International Framework: GDPR
The General Data Protection Regulation (GDPR) is the European Union's gold-standard privacy law. NexaCart is explicitly bound by the GDPR due to its extraterritorial applicability. As a major digital marketplace operating in economic hubs like Lagos and Abuja, NexaCart routinely processes the transactions, delivery logistics, and personal details of European Union citizens residing, working, or traveling within Nigeria.
Under GDPR Article 3(2), if a non-EU company offers goods or services to EU citizens or monitors their behavior, it must comply fully with GDPR mandates. Non-compliance under the GDPR framework carries severe global penalties, reaching up to €20 million or 4% of worldwide annual turnover, whichever is higher.
Summary of Chapter 1 Regulatory Core
The table below highlights the key requirements enforced across both frameworks that NexaCart's big data platform must satisfy to maintain operational legitimacy:
Regulatory Pillar
NDPR / NDPA Requirement
GDPR Equivalent
Audit Focus for NexaCart
Lawful Basis
Section 2.2: Must establish one of five distinct legal grounds before processing.
Article 6: Mandates a explicit lawful basis for every processing activity.
Eliminating bundled consent flags within the user registration flow.
Data Minimization
Section 2.1(1)(a): Data must be adequate, relevant, and limited to what is necessary.
Article 5(1)(c): Mandates strict limitation of data collection to core utility.
Auditing the continuous 24/7 background mobile GPS location tracking.
Storage Limitation
Section 2.1(1)(c): Data must be destroyed or anonymized once the purpose expires.
Article 5(1)(e): Prohibits indefinite retention of identifiable consumer logs.
Inspecting the cold-storage AWS S3 data lake retention schedules.



CHAPTER 2: BIG DATA ARCHITECTURE & DATA FLOW MAPPING

2.1 Technical Architecture of the Big Data Pipeline

To perform a rigorous data privacy audit, we must first map the technical framework of NexaCart Technologies Limited’s distributed cloud infrastructure. NexaCart does not utilize a single, traditional relational database to manage its operations. Instead, to process millions of concurrent transactions, delivery calculations, and real-time user tracking logs across Nigeria, the platform relies on a distributed Lambda Architecture.

This architecture runs two parallel processing tracks: a Speed Layer for real-time transactional and event-driven data, and a Batch Layer for deep, historical machine learning analytics. Personal Identifiable Information (PII) continuously moves through four major architectural zones: the Ingestion Zone, the Storage Data Lake, the Analytics Core, and the Activation Layer.

┌─────────────────────────────────────────────────────────────────────────┐
│                       NEXACART BIG DATA PIPELINE                        │
└─────────────────────────────────────────────────────────────────────────┘
                                     │
    ┌────────────────────────────────┴────────────────────────────────┐
    ▼                                                                 ▼
 ┌───────────────────────────┐                                     ┌───────────────────────────┐
 │  1. INGESTION ZONE        │                                     │  2. STORAGE DATA LAKE     │
 │  • Web/Mobile Frontends   │ ───[Real-Time Event Streams]──────➔ │  • AWS S3 Buckets         │
 │  • Apache Kafka Clusters  │                                     │  • Unstructured Log Dumps │
 └───────────────────────────┘                                     └───────────────────────────┘
                                                                              │
    ┌─────────────────────────────────────────────────────────────────────────┘
    ▼
 ┌───────────────────────────┐                                     ┌───────────────────────────┐
 │  3. ANALYTICS CORE        │                                     │  4. ACTIVATION LAYER      │
 │  • Apache Spark Engines   │ ───[Algorithmic Profiling]────────➔ │  • Bulk SMS Gateways      │
 │  • Databricks ML Workspace│                                     │  • Meta Pixel API / Push  │
 └───────────────────────────┘                                     └───────────────────────────┘


2.2 Detailed Data Mapping Across the Pipeline

1. Ingestion Zone (Real-Time Capture)
   
Technical Mechanisms: The primary point of entry for user data occurs via the NexaCart client-side layers, which include the web frontend built in React/Next.js and the native mobile applications (iOS and Android). These frontends run background tracking scripts and software development kits (SDKs).
Data Capture Processes: The moment a user launches the NexaCart application in Lagos, Abuja, or Port Harcourt, an event-driven cluster powered by Apache Kafka captures thousands of events per second. These include explicit data inputs (typing a name or phone number) and passive data signals (device orientation, screen scroll speed, and network carrier details).

Integrated API Infrastructure: For financial identity verification and anti-fraud compliance, the ingestion layer connects directly to external banking infrastructure via secure application programming interfaces (APIs). These endpoints ingest Bank Verification Numbers (BVN) and cryptographic credit card payment tokens during customer onboarding and checkout phases.

3. Storage Data Lake (Long-Term Retention)
4. 
Technical Mechanisms: The real-time messaging queues from Apache Kafka are routed directly into a centralized cloud data storage infrastructure. NexaCart uses Amazon Web Services (AWS) Simple Storage Service (S3) as its core corporate Data Lake.

Data Partitioning and Organization: Inside the AWS S3 data buckets, information is divided into folders based on time and ingestion origin. Structured data, such as validated order rows and user account profiles, are held in scalable relational databases (PostgreSQL clusters).

Unstructured Log Retention: Crucially, the data lake also contains massive, raw, unstructured text files. These include continuous background GPS location histories generated by the mobile app, historic clickstream tracking logs, and unencrypted customer service live-chat transcripts managed by external support APIs.

6. Analytics Core (Automated Processing)

Technical Mechanisms: The raw, unorganized data sitting within AWS S3 is useless until it is processed. To turn this raw data into business intelligence, NexaCart deploys a distributed cluster engine powered by Apache Spark, managed inside a unified data intelligence platform called Databricks.

Algorithmic Processing Loops: Databricks allows data engineers to run complex machine learning algorithms written in Python and Scala. These algorithms continuously query the data lake, matching a user's transaction history with their continuous location logs.

Automated Consumer Profiling: The machine learning models run regression and clustering analyses to automatically categorize users into distinct demographic segments. These models estimate a customer's purchasing power, assign them an automated credit risk rating for "Buy Now, Pay Later" (BNPL) schemes, and predict their neighborhood income brackets based on delivery coordinates.

7. Activation Layer (Downstream Marketing Use)

Technical Mechanisms: Once the Analytics Core generates behavioral profiles, the insights are pushed to the Activation Layer to maximize sales conversions. This layer acts as the bridge connecting the analytics engine back to the consumer.

Downstream Targeting Vectors: The output of the machine learning models is connected directly to external programmatic marketing scripts like the Meta Pixel API and Google Tag Manager.

Automated Notification Gateways: If a user is profiled as a "High-Value Corporate Shopper," the system automatically triggers localized bulk marketing routines. These routines send personalized discount codes and push notifications through integrated Bulk SMS Gateways and cloud message brokers directly to the user’s mobile device.

2.3 Identification and Classification of Personal Identifiable Information (PII) Assets

To ensure regulatory compliance under the NDPA 2023 and GDPR, NexaCart must maintain an explicit data inventory. The audit classified NexaCart’s big data assets into three distinct technical risk tiers:

A. Direct Personal Identifiers (High Privacy Risk)
These are data assets that can immediately identify a specific human being without any additional context.
Full Legal Names: Collected during registration and merchant onboarding.
Physical Delivery Addresses: Detailed street names, apartment numbers, and city coordinates.
Primary Phone Numbers: Used as the unique account identifier across the application ecosystem.
Email Addresses: Used for corporate communications, receipts, and account recovery.

B. Indirect and Technical Identifiers (Medium Privacy Risk)
These assets do not explicitly display a person's name, but when combined with external datasets, they can easily deanonymize a consumer.
Internet Protocol (IP) Addresses: Tracked during every server request to determine general geographic location.
International Mobile Equipment Identity (IMEI): Unique hardware serial numbers captured by the mobile app SDK.
Device Fingerprints: Web browser versions, operating system patches, and hardware metadata used to track users across incognito sessions.
HTTP Tracking Cookies: Small text files dropped onto user browsers to monitor historical e-commerce viewing patterns.

C. Sensitive Personal Data (Critical Privacy Risk)
Under both Nigerian and European law, this data requires the highest level of cryptographic protection, specialized user consent, and restricted employee access.
Bank Verification Numbers (BVN): High-risk financial identifiers processed during vendor signups.
Credit Card Cryptographic Tokens: PCI-DSS compliant payment hashes used for automated one-click checkouts.
Continuous 24/7 GPS Spatial Coordinates: Real-time latitude and longitude data points streamed by the mobile application’s background location services.
Summary of PII Architecture

The table below maps these identified data assets directly to their storage systems and internal access privileges before we begin our legal compliance gap analysis:

PII Data Asset
Primary Ingestion Tool
Cloud Storage Target
Internal Employee Access Level
Names & Addresses
React Web Frontend
PostgreSQL Production Instance
General Customer Support & Logistics Drivers
Card Tokens & BVN
Banking API Endpoint
Encrypted Vault Service
Restricted Security & Compliance Engineers Only
24/7 GPS Locations
Mobile App Location SDK
AWS S3 Unstructured Buckets
Data Scientists & Automated Marketing Scripts
Clickstream Logs
Apache Kafka Stream
Databricks HDFS Cache
Algorithmic Machine Learning Engines



CHAPTER 3: COMPLIANCE AUDIT & DATA PROTECTION IMPACT ASSESSMENT (DPIA)

3.1 Evaluation of Data Minimization Compliance

The principle of Data Minimization, codified under Section 24(1)(b) of the Nigeria Data Protection Act (NDPA) 2023 and Article 5(1)(c) of the GDPR, mandates that personal data must be adequate, relevant, and strictly limited to what is necessary for the specific purposes for which it is processed. The technical audit of NexaCart’s big data architecture revealed a systemic engineering failure to enforce this boundary.

Background Tracking Vulnerability

The primary compliance breach occurs within the NexaCart Mobile Application Ingestion Layer. Software Development Kits (SDKs) embedded in the mobile application are configured to request continuous, high-precision GPS location access (latitude and longitude coordinates). Once granted by the user at installation, the app captures location telemetry at 30-second intervals 24/7, streaming this data via Apache Kafka into AWS S3.

The Minimization Mismatch

While capturing precise spatial coordinates is entirely justifiable at the exact moment a delivery courier routes a package to a consumer's doorstep, maintaining continuous tracking while the user is asleep, at work, or traveling unrelated to the platform is heavily excessive. NexaCart gathers deep, persistent behavioral patterns under the guise of "logistics optimization." Because the core e-commerce transaction can be completely executed using static delivery addresses and on-demand location checks, NexaCart’s continuous background tracking directly fails the legal minimization test.

3.2 Evaluation of Purpose Limitation and Consent Architectures

The principle of Purpose Limitation, established under Section 24(1)(a) of the NDPA 2023 and GDPR Article 5(1)(b), dictates that personal data must be collected for specified, explicit, and legitimate purposes and must not be further processed in a manner incompatible with those initial purposes.

Hidden Processing Loops

During account creation, users provide their primary phone numbers and email addresses under the explicit operational understanding that these channels will be used for transactional authentication (One-Time Passwords) and delivery fulfillment updates. However, NexaCart's pipeline architecture introduces an illegal downstream routing loop:

[Account Creation: Transactional Contact Data]
                       │
                       ▼
         [AWS S3 Raw Storage Bucket]
                       │
                       ▼ (Downstream Extraction Link)
       [Databricks / Apache Spark ML Engine]
                       │
                       ▼ (Incompatible Purpose Shift)
    [Third-Party Ad Networks & Bulk Marketing]

Consent Architecture Failures

This extraction of contact data into machine learning profiling engines is completely hidden from the user. Furthermore, the audit of the user interface revealed that NexaCart utilizes bundled, pre-checked opt-in consent checkboxes during the registration process. Under the NDPA 2023 and GDPR, consent cannot be bundled into general Terms and Conditions, nor can it rely on passive or silent configurations like pre-checked boxes. Consent must be freely given, specific, informed, and manifested by an unambiguous, affirmative, action-oriented click. NexaCart's current marketing loop operates entirely without a valid, lawful consent architecture.

3.3 Lawful Basis and Processing Risk Register

To insulate NexaCart from catastrophic regulatory fines from the Nigeria Data Protection Commission (NDPC), every data processing pipeline must map cleanly to an explicit lawful basis. Processing data without a verified legal pillar constitutes an immediate statutory violation.

The audit compiled the following exhaustive structural inventory of NexaCart’s big data activities:

Core Processing Activity
Technical Component
PII Assets Processed
Asserted Lawful Basis
True Compliance Status & Regulatory Risk
Order Checkout, Invoicing, and Delivery Logistics
React Frontend, PostgreSQL Core Instance
Full Name, Physical Shipping Address, Primary Phone Number.
Performance of a Contract (NDPA Sec. 25(1)(b) / GDPR Art. 6(1)(b))

🟢 Compliant (Low Risk): The processing is strictly necessary to fulfill the commercial purchase contract requested by the user.
Financial Security and Identity Verification
Merchant API Endpoints, Banking Gateways
Bank Verification Numbers (BVN), Cryptographic Card Tokens.
Legal Obligation (NDPA Sec. 25(1)(c) / GDPR Art. 6(1)(c))

🟢 Compliant (Low Risk): Processing is legally mandated under Central Bank of Nigeria (CBN) anti-money laundering and anti-fraud guidelines.
24/7 Continuous Background Location Surveillance
Mobile OS Location Services SDK
Persistent real-time GPS coordinates (Latitude/Longitude).
Consent (Illegally bundled within general corporate T&Cs)

🔴 NON-COMPLIANT (Critical Risk): The tracking occurs without explicit, unbundled, granular consent. This represents an illegal, high-exposure violation.
Algorithmic Purchasing Power and Demographic Profiling
Apache Spark Databricks Workspaces
Historical clickstream logs, browsing history, and estimated income brackets.
Legitimate Interest (Asserted internally by marketing teams)

🔴 NON-COMPLIANT (High Risk): Legitimate interest cannot override the fundamental privacy rights of a user when running automated profiling that impacts economic choices.
Indefinite Data Lake Log Archiving
Amazon Web Services (AWS) S3 Storage Tiers
Deep historical user interaction logs and deleted account records.
None (Omission of retention schedules)

🔴 NON-COMPLIANT (High Risk): Violates the principle of Storage Limitation. Keeping consumer PII indefinitely after account closure violates statutory deletion rights.

3.4 Data Protection Impact Assessment (DPIA)
Because NexaCart processes high-risk personal data on a large scale—specifically involving automated behavioral profiling, systematic spatial tracking, and large-scale data lake accumulation—conducting a formal DPIA is a strict statutory mandate under Section 28 of the NDPA 2023.

1. DPIA Methodology
This DPIA utilizes a standardized quantitative risk matrix, evaluating risk based on two primary variables: Probability of Occurrence (1-5) and Compliance/Privacy Impact Severity (1-5). The Product of these variables determines the Inherent Risk Score ($Risk = Probability \times Severity$), ranging from 1 (Negligible) to 25 (Critical).
$$\text{Risk Score Matrix Layout}$$
$$\begin{array}{|c|c|c|c|c|c|}
\hline
\textbf{Severity} \setminus \textbf{Probability} & \textbf{1 (Rare)} & \textbf{2 (Unlikely)} & \textbf{3 (Possible)} & \textbf{4 (Likely)} & \textbf{5 (Almost Certain)} \ \hline
\textbf{5 (Catastrophic)} & 5 \text{ (Low)} & 10 \text{ (Medium)} & 15 \text{ (High)} & 20 \text{ (Critical)} & 25 \text{ (Critical)} \ \hline
\textbf{4 (Major)} & 4 \text{ (Low)} & 8 \text{ (Medium)} & 12 \text{ (High)} & 16 \text{ (High)} & 20 \text{ (Critical)} \ \hline
\textbf{3 (Moderate)} & 3 \text{ (Low)} & 6 \text{ (Low)} & 9 \text{ (Medium)} & 12 \text{ (High)} & 15 \text{ (High)} \ \hline
\textbf{2 (Minor)} & 2 \text{ (Low)} & 4 \text{ (Low)} & 6 \text{ (Low)} & 8 \text{ (Medium)} & 10 \text{ (Medium)} \ \hline
\textbf{1 (Negligible)} & 1 \text{ (Low)} & 2 \text{ (Low)} & 3 \text{ (Low)} & 4 \text{ (Low)} & 5 \text{ (Low)} \ \hline
\end{array}$$

3. Detailed Risk Analysis
🔴 Risk Scenario 1: Unauthorized 24/7 Spatial Surveillance via Mobile App Tracking
Risk Identification: NexaCart collects a continuous history of user movements across Nigeria, creating a permanent, highly detailed digital map of a data subject’s daily routine, workplace, and domestic residence.

Probability Evaluation: 5 (Almost Certain). The ingestion layer is actively configured to capture this data automatically from every mobile user by default.
Severity Evaluation: 4 (Major). A cloud database leak, an AWS S3 bucket misconfiguration, or an internal malicious employee with access to these raw logs could expose users to real-world security threats, targeted stalking, and extortion.
Inherent Risk Calculation: $5 \times 4 = 20$ ➔ 🔴 CRITICAL RISK LEVEL

🟡 Risk Scenario 2: Algorithmic Purchasing Power Discrimination via Automated Profiling
Risk Identification: Apache Spark machine learning models process historical clickstream metrics and location tiers to automatically estimate a user’s socioeconomic status. This profile is used to run automated, dynamic pricing models.
Probability Evaluation: 4 (Likely). The marketing algorithms are engineered to segment users and modify advertising visibility based on wealth scores.
Severity Evaluation: 3 (Moderate). This results in systematic economic discrimination, where users in specific geographical regions are quietly penalized with higher fees, violating their fundamental right to transparent, fair data treatment.
Inherent Risk Calculation: $4 \times 3 = 12$ ➔ 🟡 HIGH RISK LEVEL

5. Technical and Organizational Security Mitigations

To downgrade these critical inherent risks to an legally acceptable residual risk level, NexaCart must immediately integrate the following engineering controls into its big data pipeline:

Pseudonymization & Tokenization (Analytics Core): The AWS S3 Data Lake must be structurally separated. Direct personal identifiers (such as real names, phone numbers, and emails) must be cryptographically stripped from behavioral datasets and replaced with random, salted algorithmic tokens. When data scientists run analysis inside Databricks, they must only interact with tokenized strings (e.g., User_ID_9921_Alpha), making it impossible to map habits back to a real individual without access to a strictly isolated identity vault.

Granular Mobile API Restrictions (Ingestion Zone): The mobile application code must be rewritten to transition from background tracking to explicit, foreground on-demand execution. Background GPS tracking configurations must be completely deleted from the mobile source repositories.

Advanced Encryption Standard (AES-256) and Role-Based Access Control (RBAC): All raw unstructured data blobs stored within AWS S3 buckets must be encrypted at rest using AES-256. Cryptographic keys must be managed through cloud Key Management Services (KMS), governed by strict RBAC policies. General employees and marketing scripts must be systematically denied read-access to raw data buckets, restricting access exclusively to vetted, high-level cloud security engineers.


CHAPTER 4: PRIORITIZED REMEDIATION ROADMAP & CONCLUSION
4.1 The 30-60-90 Day Implementation Timeline
To systematically transition NexaCart Technologies Limited from its current high-risk exposure state to complete regulatory alignment under the NDPA 2023 and GDPR, the compliance team must execute a structured remediation strategy. This roadmap breaks down engineering, legal, and operational actions into a phased 30-60-90 day timeline.

 ┌────────────────────────────────────────────────────────────────────────┐
 │                   NEXACART REMEDIATION TIMELINE                        │
 └────────────────────────────────────────────────────────────────────────┘
     │
     ├─► DAYS 1–30: IMMEDIATE IMPACT & EMERGENCY HALTS
     │   • Deactivate 24/7 mobile background GPS tracking.
     │   • Unbundle the user sign-up consent check-boxes.
     │   • Confirm NDPC Data Controller registration status.
     │
     ├─► DAYS 31–60: PIPELINE ENHANCEMENT & ENCRYPTION
     │   • Deploy Apache Spark pseudonymization models in Databricks.
     │   • Apply AES-256 stateful encryption to AWS S3 buckets.
     │   • Formally onboard a licensed external DPCO.
     │
     └─► DAYS 61–90: AUDIT SUBMISSION & COMPLIANCE LOCK
         • Automate a 180-day retention pruning script inside AWS.
         • Formally file the 2025 Compliance Audit Return (CAR).


Phase 1: Days 1–30 (Immediate Impact & Emergency Halts)

The focus of the first 30 days is to eliminate the company's highest legal liabilities by stopping non-compliant data collection practices immediately.
Mobile Tracking Rollback: Software engineering teams must release an emergency patch for both iOS and Android applications. This update must completely disable background location collection, shifting the application entirely to a foreground-only model where location is accessed only when actively tracking an incoming delivery.

Consent Architecture Redesign: UI/UX designers must update the registration web and mobile views. The bundled, pre-checked opt-in consent checkboxes for marketing analytics must be stripped out. They must be replaced with separate, unbundled toggle options that require a user to take a deliberate, affirmative action to opt in.
Corporate Registration: NexaCart must verify and update its registration status as a "Data Controller of Major Importance" on the official NDPC electronic portal, ensuring its internal Data Protection Officer (DPO) is formally listed.

Phase 2: Days 31–60 (Pipeline Enhancement & Encryption)

The second phase introduces technical safety measures to protect user data within NexaCart's processing and storage systems.
Data Lake Cryptography: Cloud engineers must enable server-side Advanced Encryption Standard (AES-256) on all AWS S3 buckets. Access keys must be locked down using cloud Key Management Services (KMS), enforced by a strict Role-Based Access Control (RBAC) scheme.

Analytics Pseudonymization: The analytics team must implement masking algorithms within the Apache Spark and Databricks clusters. Direct identifiers (names, phone numbers) must be separated from clickstream logs and behavioral habits, replacing them with anonymous tokens (User_ID_Hash).
DPCO Engagement: NexaCart must formally partner with a licensed Data Protection Compliance Organisation (DPCO) to validate these architectural fixes and prepare the official compliance documentation.

Phase 3: Days 61–90 (Audit Submission & Compliance Lock)
The final phase establishes long-term data lifecycle controls and completes NexaCart's legal obligations with regulatory authorities.
Retention Lifecycle Scripting: To resolve storage limitation gaps, data teams must deploy automated lifecycle policies inside AWS S3. These scripts must automatically delete or permanently anonymize all clickstream records, location logs, and closed account data exactly 180 days after creation, unless an active transaction hold exists.

Official Regulatory Filing: Working with the licensed DPCO, NexaCart must compile its updated data blueprints and file its comprehensive Compliance Audit Return (CAR) through the NDPC portal before regulatory deadlines.

4.2 Policy Recommendations for NexaCart Management

To prevent future compliance gaps as NexaCart updates its big data platform, executive management should adopt the following operational principles:
Privacy by Design (PbD): Data privacy must not be an afterthought. Product managers and data engineers must include a formal Privacy Impact Review in the blueprint stage of any new software feature, tracking tool, or machine learning model before a single line of production code is written.
Continuous Internal Auditing: Moving beyond annual checkups, NexaCart’s internal cybersecurity compliance team must run automated quarter-by-quarter access reviews on all cloud infrastructure repositories containing sensitive personal data.

Third-Party Vetting Frameworks: Before integrating external advertising pixels or shipping APIs, partners must sign a data-processing addendum. This document must legally bind them to the same strict processing standards required under the NDPA 2023 and GDPR.

4.3 Audit Conclusion and Final Compliance Declarations

This compliance audit framework demonstrates that operating an advanced, big-data-driven e-commerce platform does not require sacrificing consumer privacy rights. NexaCart Technologies Limited’s initial cloud data framework had critical vulnerabilities—specifically in its data minimization limits, consent collection methods, and long-term storage choices. By deploying excessive background location tracking and automated behavioral profiling without a distinct, lawful basis, the company faced substantial regulatory risks, including major financial fines from the NDPC.

However, by implementing the technical and structural fixes detailed in this report—transitioning to on-demand location checking, tokenizing analytics pipelines, encrypting cloud data lake storage, and following the 30-60-90 day roadmap—NexaCart can completely resolve its compliance gaps. Adopting these mitigations fulfills local and international regulatory requirements under the NDPA 2023 and GDPR, while establishing NexaCart as a trusted, highly secure leader in the African digital marketplace ecosystem.

