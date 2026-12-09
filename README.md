<h1 align="center">Awesome Cloud Security Interview Questions 2026</h1>

<p align="center">
  by <a href="https://peachycloudsecurity.com">Anjali &amp; Divyanshu</a> (theshukladuo) at <a href="https://www.youtube.com/@peachycloudsecurity">Peachycloud Security </a>
</p>

<p align="center">
  <img src="https://topmate.io/cdn-cgi/image/width=640,quality=90/https://static.topmate.io/4butNtHixUQEEyRVd1jbyU.png" width="280" alt="Peachy Cloud Security, by The Shukla Duo" />
</p>

<p align="center">
  <a href="https://awesome.re"><img alt="Awesome" src="https://awesome.re/badge.svg" /></a>
</p>

<p align="center">
  <a href="https://peachycloudsecurity.com/training/offensive-container-security"><img alt="Trainings" src="https://img.shields.io/badge/Trainings-f0663d?style=for-the-badge&logo=googleclassroom&logoColor=white" /></a>
  <a href="https://www.youtube.com/@peachycloudsecurity"><img alt="YouTube" src="https://img.shields.io/badge/YouTube-FF0000?style=for-the-badge&logo=youtube&logoColor=white" /></a>
  <a href="https://instagram.com/peachycloudsecurity"><img alt="Instagram" src="https://img.shields.io/badge/Instagram-E4405F?style=for-the-badge&logo=instagram&logoColor=white" /></a>
  <a href="https://topmate.io/peachycloudsecurity"><img alt="Topmate" src="https://img.shields.io/badge/Topmate-E44332?style=for-the-badge" /></a>
  <a href="https://www.linkedin.com/in/peachycloudsecurity/"><img alt="LinkedIn" src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" /></a>
  <a href="https://peachycloudsecurity.com"><img alt="Website" src="https://img.shields.io/badge/Website-1f6b3f?style=for-the-badge&logo=googlechrome&logoColor=white" /></a>
  <a href="https://peachycloudsecurity.com/events"><img alt="Events" src="https://img.shields.io/badge/Events-7b1fa2?style=for-the-badge&logo=googlecalendar&logoColor=white" /></a>
</p>

<p align="center">
  Real interview questions for cloud, Kubernetes, DevSecOps and AI security roles.<br/>
  <b>Upcoming events and workshops: <a href="https://peachycloudsecurity.com/events">peachycloudsecurity.com/events</a></b>
</p>

Interview questions from basics to scenario-based design across AWS, GCP, Azure, Kubernetes, DevSecOps and AI security, plus security coding problems mapped to LeetCode patterns.

### Contents

- **General Cloud Security Knowledge** covers basic concepts, advanced scenario-based questions, and compliance.
- **AWS-Specific Questions** covers attack and defense, then detection and monitoring.
- **GCP-Specific Questions** and **Azure-Specific Questions** cover each provider's native security services.
- **Container Security** covers image build, hardening, scanning, signing, and secrets in images.
- **Cloud (CSP) Managed Kubernetes** covers workload security and types of pod creation.
- **DevSecOps Interview Questions** covers general DevSecOps, AWS DevSecOps, scenario-based questions, and assignments.
- **AI Security Interview Questions** covers LLM application security, RAG, model and supply chain security, AI agents and MCP, and scenario-based questions.
- **Security Coding Interview Questions** covers detection and log analysis, input validation and WAF, cloud, IAM and network graphs, and rules, intervals, bits and risk.

## General Cloud Security Knowledge

### Basic
- What are the core principles of cloud security?
- Explain the shared responsibility model in cloud security.
- What is the principle of least privilege, and why is it important in cloud security?
- How do you ensure data encryption in transit and at rest in a cloud environment?
- Describe the importance of identity and access management in cloud security.
- What is a security group in AWS, and how does it differ from a network ACL?
- How can you secure data stored in cloud storage buckets like S3 or Blob Storage?
- Explain the concept of data classification and how it's used in cloud security.
- What are some common threats to cloud environments, and how can they be mitigated?
- What is the significance of a Virtual Private Cloud (VPC) in AWS?
- What are some common cloud misconfigurations that can lead to security vulnerabilities, and how can they be prevented?
- Describe a scenario where a misconfigured IAM policy resulted in a data breach. How would you identify and rectify such misconfigurations?
- How do you ensure that security groups and network ACLs in AWS are correctly configured to prevent unintended exposure of resources?
- What is AWS Identity and Access Management (IAM) Access Analyzer, and how can it help identify and fix misconfigurations in access policies?
- Should you expose Database access publicly or to a web application directly?
- How do you secure sensitive data stored in S3 or databases when accessed by applications?
- What are the most common cloud misconfigurations you look for during a security review?

### Advance Scenario Based Questions
- Can you describe the process of designing a Cloud Security Standard for scanning and ensuring its consistent application across AWS environments?
- How would you define security baselines and metrics for auditing and threat modeling in a cloud environment, and what benefits does this bring to an organization?
- Walk me through the process of setting up automated backups for your cloud-based databases while ensuring their security.
- Explain how you would implement Zero Trust Architecture in a hybrid cloud environment that includes AWS and Azure.
- Your company is migrating to the cloud. How would you ensure a secure transition, including data migration and application security?
- Describe a scenario where you had to respond to a critical security incident in your cloud environment. What steps did you take to contain and mitigate the incident?
- How would you use Infrastructure as Code (IaC) tools like Terraform to automate security controls and ensure consistent security across cloud resources?
- What is an SBOM (Software Bill of Materials), and why is it important in cloud security?
- How can you generate and maintain an SBOM for the software components used in your cloud applications?
- Describe the role of SBOMs in vulnerability management and supply chain security.
- What challenges may arise when implementing SBOMs in a multi-cloud environment, and how can they be addressed?
- Explain how SBOMs can be used to track and mitigate security vulnerabilities in containerized applications.
- How do you approach vulnerability management at scale in a cloud environment with numerous resources?
- Describe the steps involved in conducting automated vulnerability scanning of cloud resources.
- What is the role of asset discovery in effective vulnerability management, and how can it be automated?
- How do you prioritize and remediate vulnerabilities based on their severity and impact in a large-scale cloud environment?
- Explain the importance of continuous monitoring and re-assessment in vulnerability management at scale.
- How do you control access between a Kubernetes workload and cloud services like S3 or RDS
- How do you balance security controls with developer velocity in cloud environments?

### Compliance:
- How can automation be used to enforce security policies and compliance in a cloud environment?
- Describe how you would automate the patching and updating of cloud resources to address security vulnerabilities.
- What is Infrastructure as Code (IaC), and how does it improve cloud security?
- How do you ensure compliance with industry standards like PCI DSS or ISO 27001 in a cloud environment?
- Explain the benefits of continuous security monitoring and how it can be achieved in the cloud.
- How would you use cloud-native security services to automate threat detection and response?
- Describe a scenario where you implemented automated incident response in a cloud environment.
- What are the key components of a cloud security posture management (CSPM) system, and how would you use it to maintain security?
- Explain the concept of a Security Information and Event Management (SIEM) system and its role in cloud security.

    

## AWS-Specific Questions

### Attack & Defense
- How do you secure an AWS EC2 instance?
- What is AWS Identity and Access Management (IAM), and how does it work?
- How can you protect against DDoS attacks in AWS?
- What is AWS GuardDuty, and how does it help in security?
- Explain the purpose of AWS CloudTrail and CloudWatch in security monitoring.
- What is AWS Key Management Service (KMS), and how does it handle encryption keys?
- Describe AWS Security Groups and Network ACLs. How do they differ?
- How do you implement security best practices for AWS Lambda functions?
- What is the AWS Well-Architected Framework, and why is it important for security?
- How do you securely manage secrets and credentials in AWS?
- How do you enforce HTTPS (TLS v1.2 and TLSv1.3) on all external applications in a cloud environment, and why is this important for security?
- How can you protect against data exfiltration in a cloud environment?
- What is a privilege escalation attack, and how do you prevent it in a cloud environment?
- Explain the importance of web application firewalls (WAFs) in cloud security.
- How can you detect and respond to insider threats in a cloud environment?
- Describe a scenario where a misconfigured IAM policy in AWS posed a security risk. How would you identify and rectify such misconfigurations?
- What is a Distributed Denial-of-Service (DDoS) attack, and how can cloud providers help mitigate it?
- How do you ensure the security of data transferred between on-premises infrastructure and the cloud?
- Imagine you are responsible for reviewing the security of AWS Lambda functions in your organization's environment. You discover a Lambda function that has an SSRF (Server-Side Request Forgery) vulnerability, and specifically at "http://127.0.0.1:9001/2018-06-01/runtime/invocation/next." Explain the potential security risks associated with this SSRF vulnerability and how you would recommend mitigating these risks.
- Have you worked on AWS WAF/Azure/GCP Cloud Armor. How will you test & implement core rule set in production. Provide the strategy. 
- Explain AWS S3 buckets ransomware attacks, and what best practices would you recommend?
- Describe the steps you would take to detect and respond to a ransomware attack on an S3 bucket in real-time.
- How cloud ransomware uses KMS to encrypt objects within Amazon S3 buckets of a compromised AWS account.
- Explain how you would implement versioning and lifecycle policies to prevent data loss in the event of a ransomware attack on S3.
- Your organization needs to implement multi-cloud security. What strategies and tools would you use to ensure consistent security across AWS, GCP, and Azure?
- Describe a scenario where a misconfigured security group in AWS led to a security breach. How would you prevent such misconfigurations in the future?
- What is AWS segmentation, and why is it important for securing cloud environments?
- Explain the concept of VPC peering in AWS. How can it be used to implement network segmentation?
- How do you configure security groups and network ACLs to enforce network segmentation within an AWS VPC?
- Describe the benefits and use cases of using AWS Transit Gateway for network segmentation.
- What are the key considerations when implementing cross-account access controls for AWS resources in a segmented environment?
- What is the purpose of the IAM PassRole permission, and how is it used in AWS?
- Explain the potential security risks associated with granting the PassRole permission to IAM roles.
- How do you restrict the usage of the PassRole permission to specific roles and resources while ensuring security?
- Describe a scenario where you would use the PassRole permission in AWS IAM, and how would you ensure its security?
- What best practices would you follow when managing IAM roles with PassRole permissions in a AWS environment?
- What is the AWS CIS (Center for Internet Security) Benchmark, and why is it important for securing AWS resources?
- Describe some key security checks included in the AWS CIS Benchmark for AWS Identity and Access Management (IAM).
- How do you use AWS Config to check compliance with the AWS CIS Benchmark, and what actions would you take if non-compliance is detected?
- Explain the importance of enabling AWS CloudTrail and AWS Config to align with the CIS Benchmark requirements.
- How would you address vulnerabilities identified by AWS Inspector that are related to the AWS CIS Benchmark?
- CloudTrail vs. CloudWatch and explain in-depth from a security perspective.
- Why is IMDSv1 vulnerable to SSRF, and can you explain it?
- Have you implemented IMDSv2, and how does it fix SSRF?
- What is the Instance Metadata Service (IMDS 169.254.169.254) in AWS, and why is it a potential security concern for EC2 instances? Explain how attackers can abuse the IMDS to compromise an EC2 instance's security.
- Describe the security implications of IAM credentials stored in the Instance Metadata Service (IMDS) for EC2 instances. How can organizations protect against unauthorized access to IAM credentials via the IMDS, and what best practices should be followed to mitigate this risk?
- When should you use TGW (Transit Gateway), and is there any security improvement for using this?
- Why security group named "default" with ports 22, 25, 53, 80, 443, 8080, 6443, 3679, 3306, 9001 is an issue?
- Can you explain how to use and when to use Access Key ID and Principal ID with one example?
- Explain the given IAM policy and its purpose.
- Explain the given policy and identify any issues with it.
- What comes to your mind when a service needs cross-account access?
- What security needs be taken care when giving cross acount access & what is confused deputy in IAM?
- Do you agree that we need to enable data encryption at rest by default?
- What checks do you perform in IAM to ensure a Lambda function triggered by an event works correctly?



### Detection & Monitoring
-  What steps would you take to develop or enhance real-time alerting and detection mechanisms for critical cloud resources like EC2, IAM, S3, VPC, and Security Groups?
-  How can you enable comprehensive logging for EC2, IAM, S3, VPC, and Security Group activities in AWS to improve detection and monitoring capabilities?
-  How do you configure AWS CloudTrail and Amazon S3 Event Notifications to monitor and respond to changes in S3 bucket permissions to prevent unauthorized access?
- Imagine you detect suspicious activity in your AWS environment. Walk me through the steps you would take to investigate and respond to the incident.
-  Explain how you would use AWS Config to detect and remediate cloud misconfigurations automatically.
-  How can you automate the detection and remediation of misconfigured security groups in AWS?
-  How to integrate AWS guardduty with Slack for real time detection.
-  Have you worked on GuardDuty, and do you have any suggestions to reduce false positives?
-  How to create a lambda function for config rules and sending email using SES, with multi-account aggregator data.
-  How do you ensure data integrity for CloudTrail logs?
- How do you get unencrypted EBS volumes easily using Config filters?
- How do you use CloudWatch metrics filters?
- How do you manage EC2 vulnerability patching in an automated way?
- What checks does AWS Inspector perform to identify instance vulnerabilities?
- When is encryption by default not enough?
- Would you suggest key rotation, and what should be the rotation period?



## GCP-Specific Questions
- What is Google Cloud Identity and Access Management (IAM)?
- Explain the role of Google Cloud Security Command Center in GCP.
- How can you secure Google Kubernetes Engine (GKE) clusters?
- Describe how Google Cloud Armor helps protect applications running on GCP.
- What are Google Cloud Key Management Service (KMS) and Cloud HSM?
- How does Google Cloud Logging and Monitoring assist in security?
- How do you enable VPC Service Controls in GCP, and why is it important?
- Explain the concept of Identity-Aware Proxy (IAP) in GCP.
- What is the purpose of Google Cloud Security Scanner?
- How can you secure data stored in Google Cloud Storage?
- You're responsible for securing a GCP Kubernetes cluster. What measures would you put in place to ensure its security?



## Azure-Specific Questions
- What is Azure Active Directory (Azure AD), and how does it relate to cloud security?
- How do you secure Azure Virtual Machines (VMs)?
- Explain Azure Security Center and its key features.
- How does Azure DDoS Protection mitigate distributed denial-of-service attacks?
- What is Azure Key Vault, and how does it manage cryptographic keys?
- Describe the Azure Monitor and Azure Sentinel services in security monitoring.
- How do you implement network security groups (NSGs) in Azure?
- What are the security implications of Azure Functions, and how can they be addressed?
- How can you secure Azure Blob Storage and Azure SQL Database?
- What is Azure Bastion, and how does it enhance security in Azure?
- An Azure VM is showing signs of compromise. How would you isolate the VM, investigate the issue, and remediate it?


## Container Security

- Walk me through your approach to container security, from writing the Dockerfile and building the image through registry storage, deployment, and runtime.
- How do you harden a Docker image using minimal base images, multi-stage builds, non-root users, read-only filesystems, and restricted Linux capabilities?
- Why should you pin container images by digest instead of relying only on mutable tags?
- How do you scan container images for vulnerabilities in CI/CD and keep scanning them after deployment?
- How do you sign container images and verify the signatures before deployment?
- How do you keep secrets, build credentials, and unnecessary tools out of container images?
- How do you handle base image updates and rebuild vulnerable images instead of modifying running containers?


## Cloud (CSP) Managed Kubernetes

#### Kubernetes
- If a pod is compromised, how do you prevent it from impacting the rest of the cluster or the cloud account?
- If a pod is compromised, what can an attacker do next, and how do you limit the blast radius?
- How do you control what a Kubernetes workload can access in the cloud?
- What are the most common Kubernetes misconfigurations you see in production?
- How do you secure communication between services inside a Kubernetes cluster?
- How do you detect suspicious activity in a Kubernetes cluster at runtime?
- How does Kubernetes RBAC work, and how do you apply least privilege to users, groups, and service accounts?
- How would you secure access to the Kubernetes API server and audit cluster activity?
- How would you enforce Pod Security Standards to block privileged containers, host networking, and unsafe hostPath mounts?
- How would you implement admission control using Kyverno or OPA Gatekeeper?
- How would you implement default-deny network policies and restrict east-west traffic between namespaces and workloads?
- How do you secure Kubernetes Secrets, and why is Base64 encoding not encryption?
- How do you secure Kubernetes upgrades, node patching, image rescanning, and cluster lifecycle management?

#### Types of Pod Creation:
- In Kubernetes, what are the different methods for creating pods, and when would you use each method?
- Describe the differences between Imperative and Declarative pod creation in Kubernetes.
- How do you ensure that security configurations and policies are consistently applied regardless of the method used for pod creation?
- What role does container image scanning play in securing pods created in a Kubernetes cluster?
- Walk me through the process of creating a pod using Kubernetes YAML manifests and explain how you would apply security best practices.



## DevSecOps Interview Questions

### General DevSecOps

1. What is DevSecOps, and how is it different from DevOps?
2. What does shift-left security mean? Why do you still need security testing later in the SDLC?
3. What is the difference between encryption and hashing? Where do you use each?
4. What are the core principles of DevSecOps? How do automation, continuous security testing, security as code, and shared responsibility fit together?
5. What is a DevSecOps pipeline bypass, and how can it occur in a CI/CD environment?
6. What are SPDX and CycloneDX, and when would you use each?
7. Why does security logging matter in a DevSecOps environment? What should be logged, centralized, protected, and monitored?
8. How do you set up security champions and help developers adopt secure coding practices?
9. How do you integrate and automate SAST, DAST, SCA, secrets scanning, IaC scanning, and container image scanning in CI/CD?
10. How do you add IaC security scanning to pull requests and CI/CD pipelines?
11. How do you stop secrets from being committed to source control or leaking into build logs and artifacts?
12. How do you build security requirements into each phase of the SDLC, from requirements and design through deployment and operations, so security is not just a final release-stage check?
13. Should a failed security scan block the build? How do you set severity thresholds, confidence requirements, exceptions, and remediation SLAs?
14. How do you handle false positives and pre-existing findings without letting teams bypass security gates?
15. What is the difference between statically scanning IaC code and evaluating the generated plan? Why would you use both?
16. How do CI/CD jobs authenticate to cloud providers without storing long-lived access keys?
17. How do you protect pipeline secrets and restrict access to credentials across development, staging, and production?
18. How do you manage secrets across source code repositories, CI/CD pipelines, cloud infrastructure, containers, and runtime workloads?
19. How do you choose between a centralized secrets manager, encrypted configuration storage, and workload identity?
20. How do you implement secret rotation, short-lived credentials, least privilege, and audit logging?
21. How do you protect IaC state files, including sensitive values, access permissions, and encryption?
22. How do you detect and fix configuration drift between declared IaC and deployed infrastructure?
23. How would you implement policy as code with OPA, Conftest, Sentinel, or similar tools?
24. How do you build reusable, hardened IaC modules and stop insecure configurations from being copied across environments?
25. Which metrics would you use to measure whether a DevSecOps program is working?
26. How do you track security debt and prioritize remediation across multiple engineering teams?
27. Walk me through a secure CI/CD pipeline. Which security controls do you add at the pre-commit, pull request, build, pre-deployment, deployment, and runtime stages?
28. How do you secure the CI/CD platform itself: pipeline definitions, build agents, runners, credentials, plugins, and artifacts?
29. How do you isolate pipeline jobs from each other on shared build agents?
30. How do you make sure production deployments are approved, traceable, and run with least-privilege identities?
31. How do you detect and prevent changes made directly in the cloud console that bypass the approved IaC and CI/CD workflow?
32. Describe the techniques and tools that attackers might use to bypass security controls in a DevSecOps pipeline.
33. What strategies can you implement to detect and respond to DevSecOps pipeline bypass attempts effectively?
34. How do you secure artifact repositories and control which package registries developers and build systems can use?
35. How do you defend against software supply chain attacks such as dependency confusion, typosquatting, compromised dependencies, and compromised build tooling?
36. How do you implement artifact signing, signature verification, and build provenance?
37. What are SLSA and in-toto, and how do they help you trust the software build process?
38. If an attacker compromises a source code repository or a CI/CD runner, how do you stop them from deploying malicious code to production?
39. Which incident response steps can be automated, and which should need human approval?

### AWS DevSecOps

1. Explain the AWS Shared Responsibility Model. How does the split change across EC2, ECS, EKS, Fargate, and Lambda?
2. When would you use AWS Secrets Manager, and when would you use Systems Manager Parameter Store?
3. What role does each of these play: GuardDuty, Security Hub, Inspector, Detective, Macie, AWS Config, CloudTrail, and IAM Access Analyzer?
4. How would you discover and classify sensitive data stored in S3?
5. How do you stop users and workloads from deploying resources in unapproved AWS Regions?
6. How would you scan Terraform and CloudFormation templates for AWS security misconfigurations?
7. How would you let GitHub Actions or GitLab CI deploy to AWS without storing long-lived AWS access keys?
8. How would you configure OIDC federation and scope the assumed IAM role to a specific repository, branch, environment, or workflow?
9. How would you set up automatic secret rotation for RDS credentials and application secrets?
10. How would you deliver secrets securely to ECS and EKS workloads?
11. How would you remove static AWS credentials from workloads using IAM roles, IRSA, EKS Pod Identity, or RDS IAM authentication?
12. How do IRSA and EKS Pod Identity work, and how do they stop workloads from inheriting broad node IAM permissions?
13. How would you stop pods from accessing EC2 instance metadata and stealing node credentials?
14. How would you secure Kubernetes Secrets in EKS using envelope encryption with AWS KMS?
15. How would you use AWS CodeArtifact to control package dependencies and reduce software supply chain risk?
16. How would you secure AWS CodeBuild, CodePipeline, or any other CI/CD platform running in AWS?
17. How would you use AWS Organizations and Service Control Policies to enforce organization-wide security guardrails?
18. How would you set up centralized identity management and federated access across multiple AWS accounts?
19. How would you set up centralized GuardDuty and Security Hub administration across an AWS Organization?
20. How would you put preventive and detective controls in place for unencrypted resources, public storage, excessive IAM permissions, and insecure network rules?
21. How would you isolate CI/CD build and deployment accounts from production workload accounts?
22. How would you enforce signed container images and trusted registries in EKS?
23. How would you detect suspicious runtime activity in EKS using GuardDuty Runtime Monitoring or Falco?
24. How would you design a secure multi-account AWS organization from scratch?
25. How would you secure an EKS cluster end to end: control plane, identity, RBAC, workloads, network, admission control, runtime, and lifecycle?

### Scenario-Based Questions

1. A developer accidentally pushes a live cloud credential to a public repository. What do you do in the first hour?
2. A team wants to use a new third-party GitHub Action or CI/CD plugin. What security checks do you run before allowing it?
3. A Terraform change exposes a management port to the internet. How do you block the deployment, identify the policy violation, and handle an exception request?
4. A public S3 bucket is found in production. How do you work out whether data was accessed, contain the exposure, and prevent it from happening again?
5. A security scan starts failing every pull request, and developers want it removed. How do you investigate and improve the pipeline without weakening security?
6. You find a long-lived cloud access key in a CI/CD variable. How do you rotate it, investigate how it was used, and replace it with a safer authentication method?
7. A developer needs production access to debug an incident. How do you give controlled access while keeping least privilege, auditability, and time limits?
8. A critical vulnerability is found just before a production release, and the business wants to ship on schedule. How do you assess the risk, and what do you recommend?
9. The dependency scanner reports a critical CVE, but the vulnerable function is not reachable from the application. Do you block the build? Explain your decision and what evidence you need.
10. A scanner reports hundreds of critical and high findings in a legacy application. How do you set a baseline, prioritize remediation, and introduce enforceable gates?
11. A production resource was changed manually in the cloud console, bypassing IaC. How do you detect the change, assess its impact, and restore the approved configuration?
12. A cloud resource is publicly accessible, but the IaC repository has no public-access configuration. How do you investigate the mismatch?
13. A critical CVE is announced in a widely used open-source library. How do you find the affected applications, images, and environments, prioritize by exposure, remediate, and verify the fix?
14. A container image was clean when it was built, but a new vulnerability is disclosed weeks later. How do you find the affected images, both deployed and stored?
15. An artifact in the production registry has no verifiable signature or provenance. What do you do before allowing it to run?
16. A package with an internal name is unexpectedly downloaded from a public registry. How do you investigate it and prevent dependency confusion?
17. A secret was rotated, but applications keep using the old credential and start failing. How do you design and troubleshoot rotation to avoid outages?
18. A workload uses a broad cloud role because the team could not get workload identity working. How do you migrate it safely?
19. A security control generates so many alerts that the operations team ignores them. How do you tune the detection and set clear ownership?
20. An automated remediation workflow keeps reverting legitimate infrastructure changes. How do you redesign the remediation process to avoid outages?
21. An IAM policy change unexpectedly grants administrator access. How do you detect, investigate, and revert it?
22. CloudTrail or GuardDuty has been disabled in a production account. How do you investigate, and how do you stop it from being disabled again?
23. Security monitoring flags suspicious activity from a workload identity. How do you contain the incident while preserving evidence and working out the blast radius?
24. GuardDuty reports possible credential exfiltration from an EC2 instance role. How do you contain the instance, revoke access, preserve evidence, investigate the activity in CloudTrail, and prevent it from happening again?
25. A pipeline runner is compromised. How do you find out whether source code, secrets, build artifacts, or production credentials were exposed?
26. An attacker modifies a pipeline definition to exfiltrate secrets or deploy an untrusted artifact. Which controls would prevent, detect, and contain this?
27. How would you introduce DevSecOps in an organization where developers think security is only the security team's job?
28. Several engineering teams use different CI/CD platforms and security tools. How do you standardize security controls without forcing every team onto the same implementation?
29. Design a secure DevSecOps process for an organization moving from manual deployments to multiple production releases per day.
30. Design a secure cloud-native architecture for an application built from APIs, microservices, containers, and managed databases.

### Assignments

1. Write a CI/CD pipeline job that runs secrets scanning, SCA, and container image scanning with appropriate failure conditions.
2. Write a script that audits IAM users for unused access keys, keys older than a set age, and users without MFA, and produces a machine-readable report.
3. Show how you handle boto3 pagination, error handling, and cross-account role assumption in an AWS security automation script.
4. Given a Kubernetes deployment manifest, find the security misconfigurations and propose enforceable admission policies.
5. Review a sample CI/CD pipeline and find weaknesses in permissions, secrets, untrusted dependencies, build isolation, and artifact integrity.
6. Write an OPA/Conftest policy that rejects a Terraform plan that creates an unencrypted resource or exposes a management port to the internet.
7. Write an AWS Config custom rule or a Cloud Custodian policy for an organization-specific security requirement.
8. Write a Lambda function, triggered by EventBridge when a GuardDuty or Security Hub finding is generated, that shows a safe remediation workflow.


## AI Security Interview Questions

### General AI Security

1. How is securing an LLM application different from securing a regular web application?
2. What is the difference between prompt injection and jailbreaking?
3. What is indirect prompt injection, and why is it harder to defend against than direct prompt injection?
4. Name five risks from the OWASP Top 10 for LLM Applications and give a real example of each.
5. What are the security trade-offs between using a third-party model API and self-hosting a model?
6. What is data poisoning? How can an attacker poison training data or a RAG knowledge base, and how would you detect it?
7. What are the main attacks against ML models, such as evasion, model extraction, model inversion, membership inference, and backdoors?
8. Why can't you simply delete sensitive data from a trained model? What are your options instead?
9. What is improper output handling? How can LLM output lead to XSS, SQL injection, or command execution?
10. What techniques do attackers use to bypass an LLM's safety filters?
11. How do you prevent system prompt leakage, and what should never be placed in a system prompt?
12. Why is loading an untrusted model file, for example a pickle file, dangerous? What safer options exist?
13. How do you stop employees from pasting company data into third-party AI websites without pushing them to shadow AI?
14. How do you stop employees from using personal AI subscriptions on corporate laptops?
15. How would you discover and inventory the AI models, tools, and third-party AI services already in use across an organization?
16. What security checks would you run on an LLM chatbot before it goes live?
17. How would you secure a vector database in an enterprise RAG setup? How do you make sure retrieval respects document permissions?
18. How do you prevent PII and other sensitive data from leaking during training, fine-tuning, and inference?
19. How would you design input and output guardrails against prompt injection? Where does each layer fall short?
20. How do you detect and prevent model extraction through an inference API?
21. How do you protect an LLM API from denial of service and runaway token costs? Which rate limits would you set?
22. How would you detect that an AI application is under attack? What would you log and monitor?
23. What is an AI gateway, and what role does it play in AI security?
24. How would you red team an enterprise LLM application, what would you measure, and how do you re-test on every model update?
25. What does an AI-BOM (AI bill of materials) contain beyond a normal software SBOM?
26. How do you vet a third-party model or dataset, for example from Hugging Face, before using it?
27. How do you secure the ML pipeline from data collection to deployment, including model artifact integrity and provenance?
28. What is the difference between agentic and non-agentic AI? Why is securing an AI agent harder than securing a chatbot?
29. What is tool misuse in an AI agent, and how does least privilege limit it?
30. When an agent acts on behalf of a user, how do you make sure it cannot do more than that user is allowed to?
31. How do you secure MCP servers and other agent tool integrations?
32. What is an MCP gateway, and how does it help secure agent tool access?
33. What are agent memory poisoning and goal hijacking?
34. How would you perform a security review of an LLM application, and how would you apply STRIDE to it?

### Scenario-Based Questions

1. Your company's chatbot starts quoting wrong prices. How do you tell whether it is an attack or a bug?
2. A team wants to fine-tune a model on raw customer emails. Which security and privacy concerns do you raise?
3. A customer reports that the chatbot showed them another user's data. What do you check first, and how do you handle it as an incident?
4. Your RAG system starts returning the wrong documents. What security issues could cause this?
5. Your AI application starts generating inappropriate content in production. What do you do in the first hour?
6. An LLM feature needs to process credit card numbers or health records. What controls do you add?
7. Your AI vendor announces a breach. What do you check in your own systems?
8. An agent that handles payment exceptions reads a document telling it to change a beneficiary's bank details. Which controls should stop this?
9. Perform a security review of LLM-based kubernetes infrastructure.
10. Design a secure architecture for an enterprise LLM application with RAG, from user login to model response.
11. Design a secure execution framework for enterprise AI agents that can call internal tools.


## Security Coding Interview Questions 

> Note: Thanks to Ritish for questions. 


### A. Detection / Log Analysis

**1. Structuring (smurfing) detection** — LC 1 Two Sum · follow-ups LC 15, 16, 18, 454
Transactions list. Find two that sum exactly to $10,000 reporting threshold. Follow-up: k transactions; closest to threshold.
_Pattern: hashmap / two pointers._

**2. Exact exfil volume match** — LC 560 Subarray Sum = K · follow-ups LC 523, 974, 1248
Per-minute bytes-out log. Count contiguous windows whose total equals exactly K bytes (known leak size).
_Pattern: prefix sum + hashmap._

**3. Worst anomaly burst** — LC 53 Kadane · follow-up LC 152
Per-minute anomaly score (+/−). Find contiguous period with max cumulative score.
_Pattern: Kadane._

**4. Smallest window to exfil threshold** — LC 209 Min Size Subarray Sum · follow-up LC 713
Bytes-out per second. Shortest window where total ≥ threshold T.
_Pattern: variable sliding window._

**5. Rate limiter peak** — LC 239 Sliding Window Maximum
Requests per second. Return max requests in every k-second window, O(n).
_Pattern: monotonic deque._

**6. Kill-chain window** — LC 76 Minimum Window Substring · follow-ups LC 1358, 30
Event log + required IOC set {recon, exploit, privesc, exfil}. Find smallest log window containing all.
_Pattern: sliding window + counter._

**7. Account shared across too many IPs** — LC 340 Longest Substring ≤ K Distinct · follow-ups LC 992, 424, 1004, 3
Login stream for one account. Longest period with ≤ K distinct source IPs; flag beyond.
_Pattern: sliding window + hashmap._

**8. Permuted signature in payload** — LC 438 Find All Anagrams · follow-up LC 567
Find every offset in payload where a permutation of signature bytes appears (shuffled-obfuscation).
_Pattern: fixed sliding window + freq array._

**9. Port scan detection** — LC 128 Longest Consecutive Sequence
Unordered set of ports hit by one IP. Longest run of consecutive ports in O(n).
_Pattern: hash set._

**10. Brute-force lockout time** — LC 495 Teemo Attacking
Each failed login at time t locks account for d seconds (resets on new failure). Total locked time.
_Pattern: interval merge on the fly._

**11. Missing log sequence number** — LC 268 Missing Number
Log IDs 0..n, one deleted (tampering). Find it O(1) space.
_Pattern: XOR / sum._

**12. Traffic spike span** — LC 901 Online Stock Span · follow-ups LC 496, 503, 739
Streaming req rate. For each minute, how many previous consecutive minutes were ≤ current (spike length)?
_Pattern: monotonic stack._

**13. Largest sustained attack block** — LC 84 Largest Rectangle in Histogram · follow-up LC 85
Per-minute attack rate histogram. Largest (duration × min-rate) block.
_Pattern: monotonic stack._

**14. Merge K server log streams** — LC 23 Merge K Sorted Lists · follow-up LC 21
K hosts, each log sorted by timestamp. Produce one ordered timeline for SIEM.
_Pattern: min-heap._

**15. Concurrent sessions (credential sharing)** — LC 253 Meeting Rooms II · follow-up LC 252
Session [start,end] list per user. Max concurrent sessions; flag > 1.
_Pattern: sort + heap / sweep line._

---

### B. Input Validation / WAF

**16. Sanitizer bypass** — LC 1003 Check Word Valid After Substitutions · follow-ups LC 1047, 1209
Filter strips `<script>` once → `<scr<script>ipt>` survives. Remove all occurrences recursively in O(n).
_Pattern: stack._

**17. JSON/XML depth bomb** — LC 1614 Max Nesting Depth of Parentheses · follow-up LC 104
Reject payload if nesting > N before parsing (stack-exhaustion DoS).
_Pattern: counter / stack._

**18. Balanced tag validator** — LC 20 Valid Parentheses · follow-up LC 32
Validate `{[(<>)]}` / template tags balanced before eval.
_Pattern: stack._

**19. Delimiter-injection-safe encoding** — LC 271 Encode and Decode Strings
Encode list of strings into one (log line / header) so attacker input with delimiters/CRLF can't forge fields.
_Pattern: length-prefix encoding._

**20. Safe tree deserialization** — LC 297 Serialize/Deserialize Binary Tree
Implement without pickle/eval. Follow-up: depth & size limits on untrusted input.
_Pattern: preorder + null markers._

**21. Domain / URL blocklist with wildcards** — LC 208 Trie · follow-up LC 211
Block `*.evil.com`, `/admin/*`. Fast lookup per request.
_Pattern: trie (reversed labels for domains)._

**22. Typosquat package detection** — LC 583 Delete Operation (LCS) · follow-ups LC 1143, 72, 516
New package name within edit distance ≤ 2 of popular package (`reqeusts` vs `requests`)?
_Pattern: LCS / edit-distance DP._

**23. Grouping obfuscated names** — LC 49 Group Anagrams · follow-up LC 242
Group domains/binaries that are permutations of each other.
_Pattern: sorted-key / count-key hashmap._

**24. Fuzz payload / wordlist generation** — LC 22 Generate Parentheses · follow-up LC 17
Generate all balanced payloads of n pairs; keypad/leet-speak password candidates.
_Pattern: backtracking._

---

### C. Cloud / IAM / Network Graphs

**25. Attack path enumeration** — LC 797 All Paths Source to Target
DAG of reachability. List all paths internet → crown-jewel DB.
_Pattern: DFS backtracking._

**26. Min lateral-movement hops** — LC 1345 Jump Game IV · follow-ups LC 1306, 55, 45
Hosts graph; minimum hops attacker needs to reach target.
_Pattern: BFS._

**27. Toxic combination assets** — LC 417 Pacific Atlantic Water Flow · follow-ups LC 130, 1254
Nodes reachable from internet AND able to reach sensitive data. Multi-source reverse BFS from both sides.
_Pattern: multi-source DFS/BFS, intersect._

**28. Fraud rings / network segments** — LC 323 Connected Components · follow-ups LC 547, 200, 695
Accounts linked by shared device/card. Count rings & largest ring.
_Pattern: union-find / DFS._

**29. Role inheritance cycle** — LC 207 Course Schedule · follow-ups LC 210, 269, 953
Roles inherit roles. Detect cycle; give safe provisioning order.
_Pattern: topological sort (Kahn)._

**30. Trust loop edge** — LC 684 Redundant Connection · follow-ups LC 261, 947
Trust relationships added one by one. Find edge that creates a cycle.
_Pattern: union-find._

**31. Cert chain / org hierarchy is a valid tree** — LC 261 Graph Valid Tree
n nodes, edges. Connected + no cycle?
_Pattern: DFS with parent / union-find._

**32. Separation of duties** — LC 785 Is Graph Bipartite · follow-up LC 886
Conflict pairs (requester/approver). Split users into two teams with no conflict inside a team.
_Pattern: BFS 2-coloring._

**33. Policy consistency** — LC 990 Satisfiability of Equality Equations
Rules `a==b` (same group) and `a!=b` (must differ). Are all satisfiable?
_Pattern: union-find._

**34. Cheapest segment interconnect** — LC 1584 Min Cost Connect Points · follow-up LC 1319
Connect all VPC segments at minimum cost.
_Pattern: MST (Kruskal/Prim)._

**35. Least-privilege policy attach point** — LC 236 LCA of Binary Tree · follow-up LC 235
Resource hierarchy (org/folder/project). Lowest folder covering two resources to attach IAM binding.
_Pattern: recursive LCA._

**36. Blast radius by level** — LC 102 Level Order Traversal · follow-ups LC 103, 637, 513
From compromised principal, list reachable principals per hop depth.
_Pattern: BFS by level._

**37. Known-malicious subtree in AST** — LC 572 Subtree of Another Tree · follow-up LC 100
Detect known-bad code subtree in parsed AST. Follow-up: Merkle hashing.
_Pattern: tree match / hashing._

**38. Redirect / symlink loop, O(1) memory** — LC 141 Linked List Cycle · follow-up LC 142
Follow redirect chain; detect loop and loop entry.
_Pattern: Floyd fast/slow._

---

### D. Rules / Intervals / Bits / Risk

**39. Firewall IP range consolidation** — LC 56 Merge Intervals · follow-up LC 57
Overlapping IP ranges (as ints). Merge; insert new range.
_Pattern: sort + merge._

**40. Shadowed firewall rules** — LC 435 Non-overlapping Intervals · follow-up LC 452
Min rules to remove so none overlap.
_Pattern: greedy by end._

**41. Over-privileged token** — LC 191 Number of 1 Bits · follow-ups LC 338, 190
Permission bitmask; count granted perms, flag > N.
_Pattern: bit tricks (`n & (n-1)`)._

**42. Revocation propagation** — LC 73 Set Matrix Zeroes
Users × resources access matrix. Revoked user / quarantined resource → zero row & column, O(1) extra space.
_Pattern: in-place markers._

**43. Security budget allocation** — LC 416 / 0-1 Knapsack · follow-ups LC 494, 198, 213
Controls with cost & risk-reduction; maximize reduction within budget. (House Robber: attacker can't hit adjacent records without detection.)
_Pattern: 0/1 knapsack DP._

**44. Probe lockout threshold with limited accounts** — LC 887 Super Egg Drop
k throwaway accounts, n possible thresholds; each lockout burns an account. Min attempts to find threshold.
_Pattern: DP._



## Reference :pray:

- Additional reference: https://github.com/jassics/security-interview-questions/blob/main/aws-security-interview-questions.md

## About us

- Anjali is a seasoned cloud security engineer, experienced in DevSecOps and Kubernetes security (EKS/GKE) as well as AWS, Azure, and GCP security. She is the founder of Container Security Village and Kubernetes Village, communities dedicated to enhancing cloud-native security. As the project lead for OWASP EKS Goat, she focuses on AWS EKS security research and hands-on exploitation paths. Anjali is a recognized AWS Community Builder and actively shares her research through her YouTube channel, @peachycloudsecurity. Her extensive speaking history includes Blackhat USA, Black Hat Spring USA, Black Hat Europe, Nullcon, Seasides Goa, BSides Bangalore, CSA Bangalore, and C0c0n. She has also contributed to the community by volunteering at Cloud Village at DEF CON and various BSides events globally. Reach out at peachycloudsecurity[dot]com

- Divyanshu is a Staff Security Engineer, experienced in Cloud Security, Kubernetes Security, DevSecOps, Web Application Pentesting, and Threat Modelling. Reported multiple vulnerabilities to companies like Airbnb, Google, Microsoft, AWS, Apple, Amazon, Samsung, Zomato, Xiaomi, Alibaba, Opera, Protonmail, Mobikwik, etc, and received CVE-2019-8727 CVE-2019-16918, CVE-2019-12278, CVE-2019-14962 for reporting issues. Currently co-lead of OWASP EKS Goat, OWASP GKE Goat, Author of Burp-o-mation and very-vulnerable-serverless application. Also part of AWS Community Builder for security and Defcon Cloud Village crew member 2020/2021/2022. Delivered talks at events like Blackhat USA, Europe, Seasides, C0c0n, Nullcon, Brucon, BSides Bangalore and BSides Ahmedabad. Also winner of "Cybersecurity samurai 2023" at BSides Bangalore 2023 & "Cloud Security Champion" at CSA Bangalore 2023. Reach out at peachycloudsecurity[dot]com

## License

GPL-3.0. See LICENSE file for details.

## Disclaimer

- This document, associated website, apps, scanner and results are provided strictly for educational purposes.

    - <b>This content is provided by the authors independently and is not endorsed by their employers or any other corporate entity. The content does not necessarily reflect the views or policies of any company or professional organization associated with the authors.</b>

- **Usage of Material**: The material is provided without warranties or guarantees. Readers are responsible for how they apply the questions, answers, or methods discussed.

- **Liability**: The authors, their employers, and any affiliated companies are not liable for any misuse or misapplication of the information provided.

- **References**: ChatGPT & Gemini have been used to modify as well as reframe the questions based on real life patterns.

### Contact: **[Peachycloud Security](https://peachycloudsecurity.com)**

## Follow us

- ▶️ YouTube: [youtube.com/@peachycloudsecurity](https://www.youtube.com/@peachycloudsecurity)
- 📸 Instagram: [instagram.com/peachycloudsecurity](https://instagram.com/peachycloudsecurity)
- 💼 LinkedIn: [linkedin.com/in/peachycloudsecurity](https://www.linkedin.com/in/peachycloudsecurity/)
- 🌐 Website: [peachycloudsecurity.com](https://peachycloudsecurity.com)
- 🤝 Topmate: [topmate.io/peachycloudsecurity](https://topmate.io/peachycloudsecurity)

## 💝 Support the Project

Your support helps us maintain and improve this question bank, create more educational content, and continue building open-source security resources for the community.

**Ways to Support:**
- **Subscribe on YouTube** - [youtube.com/@peachycloudsecurity](https://www.youtube.com/@peachycloudsecurity)
- **Sponsor via GitHub** - [GitHub Sponsors](https://github.com/sponsors/peachycloudsecurity)
- **Explore Learning Resources** - Access additional tutorials, walkthroughs, and hands-on labs at [peachycloudsecurity.com](https://peachycloudsecurity.com)
- **Connect & Learn** - Connect with us via [Topmate](https://topmate.io/peachycloudsecurity)

> **Looking for personalized guidance?** Get one-on-one mentorship, interview prep, or custom training sessions through our [Topmate](https://topmate.io/peachycloudsecurity) platform.
