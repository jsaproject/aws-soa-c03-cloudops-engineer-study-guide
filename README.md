# AWS Certified CloudOps Engineer - Associate (SOA-C03) Study Guide and Practice Questions (2026)

Practical open study guide for **AWS Certified CloudOps Engineer - Associate (SOA-C03)**: official exam format, domain weight breakdown, high-yield concepts, and 5 explained practice questions.

> Full interactive study guide and free 20-question timed mock: [PassIT SOA-C03 Study Guide](https://passitstudy.com/en/guides/aws_soa_c03/) ([Español](https://passitstudy.com/guides/aws_soa_c03/) | [Português](https://passitstudy.com/pt-br/guides/aws_soa_c03/))

## Exam format at a glance

- **Exam code:** `SOA-C03`
- **Vendor:** AWS
- **Mock format:** 65 questions in 130 minutes
- **Passing threshold:** 72%
- **Official syllabus:** [AWS official exam guide](https://aws.amazon.com/certification/certified-cloudops-engineer-associate/)

## Official syllabus domains and weights

Focus your first study sessions on **Monitoring, Logging, Analysis, Remediation, and Performance Optimization** (22% of the exam).

| Domain | Weight |
| :--- | :---: |
| Monitoring, Logging, Analysis, Remediation, and Performance Optimization | 22% |
| Reliability and Business Continuity | 22% |
| Deployment, Provisioning, and Automation | 22% |
| Networking and Content Delivery | 18% |
| Security and Compliance | 16% |

## High-yield concepts and exam traps

### IAM Policies & Least Privilege

> **Tip:** Always review simulated policies (IAM Policy Simulator) before applying.

> **Exam trap:** Do not grant * (all) permissions for convenience; limit to specific actions.

### Reliability Pillar Principles

The Reliability Pillar of the Well-Architected framework focuses on the ability to recover from failures, test them, automatically scale, and automate operations to maintain service availability.

- Disaster Recovery: Restore services after major disruptions.
- Fault Injection Testing: Inject controlled failures (chaos engineering) to validate resilience.
- Elasticity: Automatically adjust resources in response to load changes.
- Automation: Reduce manual intervention in routine operations.

### CloudWatch Metrics & Alarms

CloudWatch collects metrics from AWS services and custom resources in namespaces; alarms monitor thresholds and can trigger automatic actions such as Auto Scaling or SSM commands.

- **Metric**: Quantification of a real-time variable (e.g., CPU, Latency)
- **Alarm**: State (OK, ALARM, INSUFFICIENT_DATA) that triggers defined actions
- **Action**: Auto Scaling policy or SSM command execution when crossing threshold

### AWS Well-Architected Framework

Framework to evaluate and improve cloud designs. The 6 pillars guide decision-making for robust, secure, and efficient architectures.

- Operational Excellence: Operations by code, automation, continuous improvement.
- Security: Information protection, risk management, identity and access.
- Reliability: Fault recovery, fault testing, elasticity.
- Performance Efficiency: Efficient resource use, scaling, service selection.
- Cost Optimization: Spend less, analyze spending, choose the right service.

### VPC & Subnets

A VPC (Virtual Private Cloud) is a logically isolated private network within AWS, where you can securely launch AWS resources. It is subdivided into subnets (subnets) that can be public or private based on their routing configuration and Internet access.

- VPC: Isolated and customizable network container.
- Public Subnet: Has a route to an Internet Gateway (IGW); resources like EC2 with a public IP.
- Private Subnet: No route to IGW; secure resources only accessible via NAT or VPN.
- CIDR Block: IP address ranges (e.g., 10.0.0.0/16) that define the VPC size.

## Sample practice questions (with explanations)

### Question 1

A company runs a Java application on a fleet of Amazon EC2 Linux instances. The company needs an alarm when memory utilization on any instance exceeds 85%. A CloudOps engineer cannot find a memory metric in the AWS/EC2 namespace.

What should the CloudOps engineer do to meet this requirement?

- **A.** Install the Amazon CloudWatch agent on the instances. Configure it to collect the mem_used_percent metric.
- **B.** Enable detailed monitoring on each instance to publish memory metrics at 1-minute intervals.
- **C.** Create an Amazon CloudWatch metric math expression that derives memory usage from the CPUUtilization metric.
- **D.** Enable EC2 Instance Connect to allow Amazon CloudWatch to read memory statistics from each instance.

<details>
<summary>Show answer and explanation</summary>

**Correct answer: A**

The AWS/EC2 namespace does not publish memory utilization metrics by default. The Amazon CloudWatch agent is the supported tool to collect and send custom metrics, including mem_used_percent, from EC2 instances. Option B is wrong because enabling detailed monitoring only affects the frequency of standard EC2 metrics, not memory. Option C is incorrect because CPU utilization is not a reliable proxy for memory usage. Option D is invalid as EC2 Instance Connect is for remote access, not metric collection.

</details>

### Question 2

A company runs a critical background process named order-sync on Amazon EC2 Linux instances. The process sometimes stops without writing any error to the application logs. The company needs an alarm within 1 minute of the process stopping on any instance.

Which solution will meet this requirement?

- **A.** Create an Amazon CloudWatch alarm on the StatusCheckFailed_Instance metric for each instance that runs order-sync.
- **B.** Create a metric filter on the application log group that counts events containing the text order-sync, and alarm on it.
- **C.** Use the Amazon CloudWatch agent procstat plugin to publish the order-sync process count, and alarm when the count is below 1.
- **D.** Enable detailed monitoring and alarm when the CPUUtilization metric for any of the instances drops below 5 percent.

<details>
<summary>Show answer and explanation</summary>

**Correct answer: C**

The procstat plugin of the CloudWatch agent can monitor specific process states and publish a metric representing the process count. Alarming when the count is below 1 triggers an alarm when the process stops. Option A checks instance status, not application processes. Option B requires application logs to contain specific error text, which the scenario states are absent. Option D alarms on CPU, which may not drop when a background process stops.

</details>

### Question 3

A company has 30 AWS accounts in AWS Organizations. The company's central operations team must search logs, view metrics, and view traces from all accounts in one place without copying the data. New accounts must be included automatically.

Which solution will meet these requirements?

- **A.** Create subscription filters in every account that copy all log groups to a central account through Data Firehose.
- **B.** Create an Amazon CloudWatch dashboard in each account. Share each dashboard publicly with the central operations team.
- **C.** Set up Amazon CloudWatch cross-account observability with a monitoring account, and link the source accounts through Organizations.
- **D.** Create a cross-account IAM role in each account, and switch roles in the console to view the data for each account.

<details>
<summary>Show answer and explanation</summary>

**Correct answer: C**

Cross-account observability allows a monitoring account to collect and view logs, metrics, and traces from multiple source accounts linked via AWS Organizations. This provides a unified view without data duplication. New accounts are automatically included as they are added to the organization. Option A (Firehose) requires manual subscription filters in every account and causes data copying. Option B (separate dashboards) does not provide a single pane of glass. Option D (IAM role switching) is manual and not scalable for 30 accounts.

</details>

### Question 4

A company needs to give its support managers access to an Amazon CloudWatch dashboard that shows application health. The managers do not have AWS accounts, and the company does not want to create IAM identities for them. The dashboard contains internal hostnames and must not be visible to the public.

What should a CloudOps engineer do to meet these requirements?

- **A.** Share the dashboard with the managers' email addresses.
- **B.** Create an IAM user for each manager that has console access and the CloudWatchReadOnlyAccess policy.
- **C.** Take a screenshot of the dashboard every hour with an AWS Lambda function, and email it to all of the managers.
- **D.** Share the dashboard publicly. Send the link to the managers through the company's internal chat tool.

<details>
<summary>Show answer and explanation</summary>

**Correct answer: A**

Sharing a dashboard via a link is the simplest way to grant access without creating IAM identities. By default, dashboards shared via link are private and not indexed by search engines, satisfying the requirement to keep internal hostnames hidden from the public. Option B creates IAM users, which the company explicitly wants to avoid. Option C is operationally burdensome. Option D makes the dashboard public, violating the security requirement.

</details>

### Question 5

A CloudOps engineer uses AWS CloudFormation to create an Amazon EventBridge rule that sends Amazon EC2 instance state-change events to an AWS Lambda function. When instances stop, the rule's MatchedEvents metric increases, and its FailedInvocations metric increases at the same rate. The function never runs.

What is the MOST likely cause of this issue?

- **A.** The EventBridge rule was created on the default event bus instead of on a custom event bus.
- **B.** The event pattern in the rule does not match EC2 Instance State-change Notification events.
- **C.** The Lambda function's execution role does not allow the function to write to Amazon CloudWatch Logs.
- **D.** The Lambda function's resource-based policy does not allow EventBridge to invoke the function.

<details>
<summary>Show answer and explanation</summary>

**Correct answer: D**

Option D is correct because the FailedInvocations metric increasing indicates that EventBridge is not permitted to invoke the Lambda; the resource-based policy must allow the service principal. Option A is wrong because the default event bus still receives EC2 state-change events. Option B is wrong because the event pattern was already confirmed working since MatchedEvents increased. Option C is wrong because CloudWatch Logs write permission is unrelated to invocation permissions.

</details>

## Continue practicing

- **Full online study guide & flashcards:** [SOA-C03 Study Guide on PassIT](https://passitstudy.com/en/guides/aws_soa_c03/)
- **5 more explained exam questions:** [SOA-C03 Free Exam Questions](https://passitstudy.com/en/certifications/aws_soa_c03/practice/)
- **Free 20-question timed mock (no sign-up):** [Start free SOA-C03 mock exam](https://passitstudy.com/en/demo/aws_soa_c03/#demo)
- **Complete bank (345 explained questions, 120 flashcards, 48 cheat-sheet cards, 5 guide chapters, €2.99 one-time, no subscription):** [SOA-C03 Certification Pack](https://passitstudy.com/en/certifications/aws_soa_c03/)

## Disclaimer

Independent exam preparation notes written from public AWS exam objectives. Not affiliated with or endorsed by AWS. Contains original practice questions, never leaked dumps.
