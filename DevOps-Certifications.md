### AWS Certified DevOps Engineer – Professional exam (DOP-C01)

Validates the ability to automate the testing and deployment of AWS infrastructure and applications.

WHO SHOULD TAKE THIS EXAM?

AWS Certified DevOps Engineer – Professional is intended for individuals with two or more years of experience provisioning, operating, and managing AWS environments. Before you take this exam, we recommend you have:

- Experience developing code in at least one high-level programming language; building highly automated infrastructures; and administering operating systems
- Understanding of modern development and operations processes and methodologies
- Ability to implement and manage continuous delivery systems and methodologies on AWS
- Ability to implement and automate security controls, governance processes, and compliance validation
- Ability to define and deploy monitoring, metrics, and logging systems on AWS

EXAM OVERVIEW

Level: Professional
- Length: 180 minutes to complete the exam
- Cost: 300 USD 
- Visit Exam pricing for additional cost information.
- Format: 75 questions, either multiple choice or multiple response
- Delivery method: Pearson VUE and PSI; testing center or online proctored exam

DOMAIN % OF EXAM

- Domain 1: SDLC Automation 22%
- Domain 2: Configuration Management and Infrastructure as Code 19%
- Domain 3: Monitoring and Logging 15%
- Domain 4: Policies and Standards Automation 10%
- Domain 5: Incident and Event Response 18%
- Domain 6: High Availability, Fault Tolerance, and Disaster Recover 16%

Domain 1: SDLC Automation

1.1 Apply concepts required to automate a CI/CD pipeline
- Set up repositories
- Set up build services
- Integrate automated testing (e.g., unit tests, integrity tests)
- Set up deployment products/services
- Orchestrate multiple pipeline stages

1.2 Determine source control strategies and how to implement them
- Determine a workflow for integrating code changes from multiple contributors
- Assess security requirements and recommend code repository access design
- Reconcile running application versions to repository versions (tags)
- Differentiate different source control types

1.3 Apply concepts required to automate and integrate testing
- Run integration tests as part of code merge process
- Run load/stress testing and benchmark applications at scale
- Measure application health based on application exit codes (robust Health Check)
- Automate unit tests to check pass/fail, code coverage
- CodePipeline, CodeBuild, etc.
- Integrate tests with pipeline

1.4 Apply concepts required to build and manage artifacts securely
- Distinguish storage options based on artifacts security classification
- Translate application requirements into Operating System and package configuration (build
specs)
- Determine the code/environment dependencies and required resources
- Example: CodeDeploy AppSpec, CodeBuild buildspec
- Run a code build process

1.5 Determine deployment/delivery strategies (e.g., A/B, Blue/green, Canary, Red/black) and how to
implement them using AWS services
- Determine the correct delivery strategy based on business needs
- Critique existing deployment strategies and suggest improvements
- Recommend DNS/routing strategies (e.g., Route 53, ELB, ALB, load balancer) based on
business continuity goals
- Verify deployment success/failure and automate rollbacks

Domain 2: Configuration Management and Infrastructure as Code

2.1 Determine deployment services based on deployment needs
- Demonstrate knowledge of process flows of deployment models
- Given a specific deployment model, classify and implement relevant AWS services to meet
requirements
- Given the requirement to have DynamoDB choose CloudFormation instead of
OpsWorks
- Determine what to do with rolling updates

2.2 Determine application and infrastructure deployment models based on business needs
- Balance different considerations (cost, availability, time to recovery) based on business
requirements to choose the best deployment model
- Determine a deployment model given specific AWS services
- Analyse risks associated with deployment models and relevant remedies

2.3 Apply security concepts in the automation of resource provisioning
- Choose the best automation tool given requirements
- Demonstrate knowledge of security best practices for resource provisioning (e.g., encrypting
data bags, generating credentials on the fly)
- Review IAM policies and assess if sufficient but least privilege is granted for all lifecycle stages
of a deployment (e.g., create, update, promote)
- Review credential management solutions (e.g., EC2 parameter store, third party)
- Build the automation
- CloudFormation template, Chef Recipe, Cookbooks, Code pipeline, etc.

2.4 Determine how to implement lifecycle hooks on a deployment
- Determine appropriate integration techniques to meet project requirements
- Choose the appropriate hook solution (e.g., implement leader node selection after a node
failure) in an Auto Scaling group
- Evaluate hook implementation for failure impacts (if a remote call fails, if a dependent service
is temporarily unavailable (i.e., Amazon S3), and recommend resiliency improvements
- Evaluate deployment rollout procedures for failure impacts and evaluate rollback/recovery
processes

2.5 Apply concepts required to manage systems using AWS configuration management tools and
services
- Identify pros and cons of AWS configuration management tools
- Demonstrate knowledge of configuration management components
- Show the ability to run configuration management services end to end with no assistance
while adhering to industry best practices

Domain 3: Monitoring and Logging

3.1 Determine how to set up the aggregation, storage, and analysis of logs and metrics
- Implement and configure distributed logs collection and processing (e.g., agents, syslog,
flumed, CW agent)
- Aggregate logs (e.g., Amazon S3, CW Logs, intermediate systems (EMR), Kinesis FH –
Transformation, ELK/BI)
- Implement custom CW metrics, Log subscription filters
- Manage Log storage lifecycle (e.g., CW to S3, S3 lifecycle, S3 events)

3.2 Apply concepts required to automate monitoring and event management of an environment
- Parse logs (e.g., Amazon S3 data events/event logs/ELB/ALB/CF access logs) and correlate
with other alarms/events (e.g., CW events to AWS Lambda) and take appropriate action
- Use CloudTrail/VPC flow logs for detective control (e.g., CT, CW log filters, Athena, NACL or
WAF rules) and take dependent actions (AWS step) based on error handling logic (state
machine)
- Configure and implement Patch/inventory/state management using ESM (SSM), Inspector,
CodeDeploy, OpsWorks, and CW agents
- EC2 retirement/maintenance
- Handle scaling/failover events (e.g., ASG, DB HA, route table/DNS update, Application Config,
Auto Recovery, PH dashboard, TA)
- Determine how to automate the creation of monitoring

3.3 Apply concepts required to audit, log, and monitor operating systems, infrastructures, and
applications
- Monitor end to end service metrics (DDB/S3) using available AWS tools (X-ray with EB and
Lambda)
- Verify environment/OS state through auditing (Inspector), Config rules, CloudTrail (process
and action), and AWS APIs
- Enable, configure, and analyze custom metrics (e.g., Application metrics, memory, KCL/KPL)
and take action
- Ensure container monitoring (e.g., task state, placement, logging, port mapping, LB)
- Distinguish between services that enable service level or OS level monitoring
- Example: AWS services that use OS agents (e.g., Inspector, SSM)

3.4 Determine how to implement tagging and other metadata strategies
- Segregate authority based on tagging (lifecycle stages – dev/prod) with Condition context
keys
- Utilize Amazon S3 system/user-defined metadata for classification and automation
- Design and implement tag-based deployment groups with CodeDeploy
- Best practice for cost allocation/optimisation with tagging

Domain 4: Policies and Standards Automation

4.1 Apply concepts required to enforce standards for logging, metrics, monitoring, testing, and security
- Detect, report, and respond to governance and security violations
- Apply logging standards across application, operating system, and infrastructure
- Apply context specific application health and performance monitoring
- Outline standards for delivery models for logs and metrics (e.g., JSON, XML, Data
Normalisation)

4.2 Determine how to optimize cost through automation
- Prioritise automation effort to reduce labor costs
- Implement right sizing of workload based on metrics
- Assess ways to improve time to market through automating process orchestration and
repeatable tasks
- Diagnose outliers to determine use case fit
- Example: Configuration drift
- Measure and automate cost optimization through events
  Example: Trusted Advisor

4.3 Apply concepts required to implement governance strategies
- Generalize governance standards across CI/CD pipeline
- Outline and measure the real-time status of compliance with governance strategies
- Report on compliance with governance strategies
- Deploy governance policies related to self-service capabilities
  Example: Service Catalog, CFN Nag

Domain 5: Incident and Event Response

5.1 Troubleshoot issues and determine how to restore operations
- Given an issue, evaluate how to narrow down the unhealthy components as quickly as possible
- Given an increase in load, determine what steps to take to mitigate the impact
- Determine the causes and impacts of a failure
  Example: Deployment, operations
- Determine the best way to restore operations after a failure occurs
- Investigate and correlate logged events with application components
  Example: application source code

5.2 Determine how to automate event management and alerting
- Set up automated restores from backup in the event of a catastrophic failure
- Set up methods to deliver alerts and notifications that are appropriate for different types of
events
- Assess the quality/actionability of alerts
- Configure metrics appropriate to an application’s SLAs
- Proactively update limits

5.3 Apply concepts required to implement automated healing
- Set up the correct scaling strategy to enable auto-healing when a failure occurs (e.g., with
Auto Scaling policies)
- Use the correct rollback strategy to avoid impact from failed deployments
- Configure Route 53 to ensure cross-Region failover
- Detect and respond to maintenance or Spot termination events

5.4 Apply concepts required to set up event-driven automated actions
- Configure Lambda functions or CloudWatch actions to implement automated actions
- Set up CloudWatch event rules and/or Config rules and targets
- Use AWS Systems Manager or Step Functions to coordinate components (e.g., Lambda, use
maintenance windows)
- Configure a build/roll-out process to automatically respond to critical software updates

Domain 6: High Availability, Fault Tolerance, and Disaster Recovery

6.1 Determine appropriate use of multi-AZ versus multi-Region architectures
- Determine deployment strategy based on HA/DR requirements
- Determine data replication strategy based on cost and durability requirements
- Determine infrastructure, platform, and services based on HA/DR requirements
- Design for HA/FT/DR based on service availability (i.e., global/regional/single AZ)

6.2 Determine how to implement high availability, scalability, and fault tolerance
- Design deployment strategy to support HA/FT/scalability
- Assess statefulness of application infrastructure components
- Use load balancing to distribute traffic across multiple AZ/ASGs/instance types (spot/M4 vs
C4) /targets
- Use appropriate caching solutions to improve availability and performance

6.3 Determine the right services based on business needs (e.g., RTO/RPO, cost)
- Determine cost-effective storage solution for your application
  Example: tiered, archival, EBS type, hot/cold
- Choose a database platform and configuration to meet business requirements
- Choose a cost-effective compute platform based on business requirements
  Example: Spot
- Choose a deployment service/model based on business requirements
  Example: Code Deploy, Blue/Green deployment
- Determine when to use managed service vs. self-managed infrastructure (Docker on EC2 vs.
ECS)

6.4 Determine how to design and automate disaster recovery strategies
- Automate failure detection
- Automate components/environment recovery
- Choose appropriate deployment strategy for environment recovery
- Design automation to support failover in hybrid environment

6.5 Evaluate a deployment for points of failure
- Determine appropriate deployment-specific health checks
- Implement failure detection during deployment
- Implement failure event handling/response
- Ensure that resources/components/processes exist to react to failures during deployment
- Look for exit codes on each event of the deployment
- Map errors to different points of deployment

### Exam AZ-400: Designing and Implementing Microsoft DevOps Solutions

Candidates for this exam should have subject matter expertise working with people, processes, and technologies to continuously deliver business value.

Responsibilities for this role include designing and implementing strategies for collaboration, code, infrastructure, source control, security, compliance, continuous integration, testing, delivery, monitoring, and feedback.

A candidate for this exam must be familiar with both Azure administration and development and must be expert in at least one of these areas.

Skills measured

- Develop an instrumentation strategy (5-10%)
- Develop a Site Reliability Engineering (SRE) strategy (5-10%)
- Develop a security and compliance plan (10-15%)
- Manage source control (10-15%)
- Facilitate communication and collaboration (10-15%)
- Define and implement continuous integration (20-25%)
- Define and implement a continuous delivery and release management strategy (10-15%)

### Professional Cloud DevOps Engineer

A Professional Cloud DevOps Engineer is responsible for efficient development operations that can balance service reliability and delivery speed. They are skilled at using Google Cloud to build software delivery pipelines, deploy and monitor services, and manage and learn from incidents.

The Professional Cloud DevOps Engineer exam assesses your ability to:
- Apply site reliability engineering principles to a service
- Optimize service performance
- Implement service monitoring strategies
- Build and implement CI/CD pipelines for a service
- Manage service incidents

About this certification exam

- Length: Two hours
- Registration fee: $200 (plus tax where applicable)
- Languages: English
- Exam format: Multiple choice and multiple select

Exam Delivery Method:

a. Take the online-proctored exam from a remote location
b. Take the onsite-proctored exam at a testing center

Prerequisites: None

Recommended experience: 

3+ years of industry experience including 1+ years managing solutions on Google Cloud.

Certification Renewal / Recertification: 

Candidates must recertify in order to maintain their certification status. Unless explicitly stated in the detailed exam descriptions, all Google Cloud certifications are valid for two years from the date of certification. Recertification is accomplished by retaking the exam during the recertification eligibility time period and achieving a passing score. You may attempt recertification starting 60 days prior to your certification expiration date. 

Certification exam guide

A Professional Cloud DevOps Engineer is responsible for efficient development operations that can balance service reliability and delivery speed. They are skilled at using Google Cloud to build software delivery pipelines, deploy and monitor services, and manage and learn from incidents.

Section 1. Applying site reliability engineering principles to a service

1.1 Balance change, velocity, and reliability of the service:
- Discover SLIs (e.g., availability, latency)
- Define SLOs and understand SLAs
- Agree to consequences of not meeting the error budget
- Construct feedback loops to decide what to build next
- Eliminate toil via automation

1.2 Manage service life cycle:
- Manage a service (e.g., introduce a new service, deploy, maintain, and retire it)
- Plan for capacity (e.g., quotas and limits management)

1.3 Ensure healthy communication and collaboration for operations:
- Prevent burnout (e.g., set up automation processes to prevent burnout)
- Foster a learning culture
- Foster a culture of blamelessness

Section 2. Building and implementing CI/CD pipelines for a service

2.1 Design CI/CD pipelines:
- Creating and storing immutable artifacts with Artifact Registry
- Deployment strategies with Cloud Build and Spinnaker
- Deployment to hybrid and multicloud environments with Anthos, Spinnaker, and Kubernetes
- Artifact versioning strategy with Cloud Build and Artifact Registry
- CI/CD pipeline triggers with Cloud Source Repositories, external SCM, and Pub/Sub
- Testing a new version with Spinnaker
- Configuring deployment processes (e.g., approval flows)

2.2 Implement CI/CD pipelines:
- CI with Cloud Build
- CD with Cloud Build
- Open source tooling (e.g., Jenkins, Spinnaker, GitLab, Concourse)
- Auditing and tracing of deployments (e.g., CSR, Artifact Registry, Cloud Build, Cloud Audit Logs)

2.3 Manage configuration and secrets:
- Secure storage methods
- Secret rotation and config changes

2.4 Manage infrastructure as code:
- Terraform
- Infrastructure code versioning
- Make infrastructure changes safer
- Immutable architecture

2.5 Deploy CI/CD tooling:
- Centralized tools vs. multiple tools (single vs. multi-tenant)
- Security of CI/CD tooling

2.6 Manage different development environments (e.g., staging, production):
- Decide on the number of environments and their purpose
- Create environments dynamically per feature branch with GKE
- Local development environments with Docker, Cloud Code, Skaffold

2.7 Secure the deployment pipeline:
- Vulnerability analysis with Artifact Registry
- Binary Authorization
- IAM policies per environment

Section 3. Implementing service monitoring strategies

3.1 Manage application logs:
- Collecting logs from Compute Engine, GKE with Cloud Logging, Fluentd
- Collecting third-party and structured logs with Cloud Logging, Fluentd
- Sending application logs directly to the Cloud Logging API

3.2 Manage application metrics with Cloud Monitoring:
- Collecting metrics from Compute Engine
- Collecting GKE/Kubernetes metrics
- Use Metrics Explorer for ad hoc metric analysis

3.3 Manage Cloud Monitoring platform:
- Creating a monitoring dashboard
- Filtering and sharing dashboards
- Configure third-party alerting in Cloud Monitoring (e.g., PagerDuty, Slack)
- Define alerting policies based on SLIs with Cloud Monitoring
- Automate alerting policy definition with Terraform
- Implementing SLO monitoring and alerting with Cloud Monitoring
- Understand Cloud Monitoring integrations (e.g., Grafana, BigQuery)
- Using SIEM tools to analyze audit/flow logs (e.g., Splunk, Datadog)
- Design Cloud Monitoring metrics scopes

3.4 Manage Cloud Logging platform:
- Enabling data access logs (e.g., Cloud Audit Logs)
- Enabling VPC flow logs
- Viewing logs in the Google Cloud Console
- Using basic vs. advanced logging filters
- Implementing logs-based metrics
- Understanding the logging exclusion vs. logging export
- Selecting the options for logging export
- Implementing a project-level / org-level export
- Viewing export logs in Cloud Storage and BigQuery
- Sending logs to an external logging platform

3.5 Implement logging and monitoring access controls:
- Set ACL to restrict access to audit logs with IAM, Cloud Logging
- Set ACL to restrict export configuration with IAM, Cloud Logging
- Set ACL to allow metric writing for custom metrics with IAM, Cloud Monitoring

Section 4. Optimizing service performance

4.1 Identify service performance issues:
- Evaluate and understand user impact
- Utilize Google Cloud’s operations suite to identify cloud resource utilization
- Utilize Cloud Trace and Cloud Profiler to profile performance characteristics
- Interpret service mesh telemetry
- Troubleshoot issues with the image/OS
- Troubleshoot network issues (e.g., VPC flow logs, firewall logs, latency, view network details)

4.2 Debug application code:
- Application instrumentation
- Cloud Debugger
- Cloud Logging
- Cloud Trace
- Debugging distributed applications
- App Engine local development server
- Error Reporting
- Cloud Profiler

4.3 Optimize resource utilization:
- Identify resource costs
- Identify resource utilization levels
- Develop plan to optimize areas of greatest cost or lowest utilization
- Manage preemptible VMs
- Utilize committed use discounts where appropriate
- TCO considerations (e.g., security, logging, networking)
- Consider network pricing

Section 5. Managing service incidents

5.1 Coordinate roles and implement communication channels during a service incident:
- Define roles (incident commander, communication lead, operations lead)
- Handle requests for impact assessment
- Provide regular status updates, internal and external
- Record major changes in incident state (e.g., When mitigated? When is all clear?)
- Establish communications channels (e.g., email, IRC, Hangouts, Slack, phone)
- Scaling response team and delegation
- Avoid exhaustion / burnout
- Rotate / hand over roles
- Manage stakeholder relationships

5.2 Investigate incident symptoms impacting users:
- Identify probable causes of service failure
- Evaluate symptoms against probable causes; rank probability of cause based on observed behavior
- Perform investigation to isolate most likely actual cause
- Identify alternatives to mitigate issue

5.3 Mitigate incident impact on users:
- Roll back release
- Drain / redirect traffic
- Turn off experiment
- Add capacity

5.4 Resolve issues with deployments (e.g., Cloud Build, Jenkins):
- Code change / fix bug
- Verify fix
- Declare all-clear

5.5 Document issue in a postmortem:
- Document root causes
- Create and prioritize action items
- Communicate postmortem to stakeholders
