# LLM-Assisted-Security-Requirements-for-a-Service-Oriented-Range
This repository contains the results of the LLMs for producing security requirements for a SOR. 

## Experiment

The following prompt was given to **5 LLMs** to produce the security requirements.
In a nutshell, the inputs to the LLMs were

1. The reference architecture of a Service-Oriented Range
2. The SEBoK methodology
3. The security mission objectives of a Cyber range system
4. The stakeholders and stakeholder needs that are responsible for security features. 

The LLMs that were tested are:

<ul>
  <li>GPT-5.2</li>
  <li>Gemini 3.1 Pro</li>
  <li>Grok 4.1</li>
  <li>Sonar</li>
  <li>Kimi K2.5</li>
</ul>


### Prompt
You are a security requirements engineering expert.
You are given:
•	A reference architecture paper for a Service-Oriented cyber range (SOA CR).  https://www.researchgate.net/publication/400348799_Applying_SOA_Principles_to_Next-Generation_Cyber_Range_Design

•	SEBoK: https://sebokwiki.org/wiki/System_Requirements_Definition

•	The following security mission objectives for this architecture:
1.	The architecture has to ensure that all exercises and experiments are executed in a controlled environment that prevents unintended impact on external systems and ensures the legality and safety of training and testing activities.
2.	All communications, such as service-to-service and user-to-service, must be protected against interception and manipulation.
3.	The architecture must preserve the confidentiality and integrity of all platform-managed data, including user identities, exercise configurations, monitoring logs/telemetry, orchestration metadata, and governance policies.
4.	The architecture must ensure trustworthy identity and access management for all user roles and for service identities.
5.	Ensure that teams cannot unintentionally share or interfere with the same exercise execution context to prevent cross-team disclosure and contamination.
6.	Ensure the platform can detect, surface, and report security-relevant conditions affecting the platform itself with sufficient traceability to support response and assurance.
7.	Ensure that, when operating as part of a federated cyber range ecosystem, the platform enforces boundary protections and can monitor/control suspicious or policy-violating behavior originating from federation links or partner environments.


The following stakeholders and their security needs:
<ul>
<li> Platform Administrators / Green Team: Platform administrators require the ability to operate and evolve the service-oriented cyber range without exposing control planes or management tooling to unnecessary risk. This implies a strong isolation between management services and tenant environments, hardened orchestration interfaces, and carefully implemented authorization for administrative functions in line with identified architectural components and management features </li>
<li> Instructors: Instructors need secure but user-friendly access to orchestration, learning management (LMS), and monitoring services, to enable them to configure, launch, and supervise exercises [7]. This can be achieved with clear role setting that protects learner data, assessment results, and internal platform analytics from unnecessary disclosure. </li>
<li> Exercise designers / White Team: Exercise designers require mechanisms to define and implement least-privilege access policies within scenarios. These policies cover network reachability, credentials, and data flows. They are designed to prevent learners from accessing the underlying infrastructure or leaking sensitive content beyond the intended exercise boundaries. </li>
<li> Learners / Red and/or Blue Team: Learners require execution environments that safely contain offensive and defensive tools, prevent collateral damage to external systems, and ensure that identity and performance data are collected, stored, and shared in accordance with the defined privacy policies. </li>
<li>Security researchers: Security researchers require environments in which they can execute potentially novel or disruptive techniques under strong containment. These environments require controlled mechanisms for importing assets and exporting data to prevent the leakage of confidential datasets, proprietary tools, or discovered vulnerabilities, while enabling realistic experimentation and observability. </li>
<li> Federation partners: Federation partners require trustworthy interoperability services that enforce strict boundary controls, authenticate and authorise cross-range interactions, and provide the capability to monitor, constrain, or revoke federated links. This is to ensure that behaviour from partner environments does not violate agreed technical or organisational security policies. </li>
<li> Auditors: uditors require end-to-end traceability of security-relevant events across services. This includes the logging of administrative actions, lifecycle operations, and federation activities in a way that makes it clear how architectural decisions satisfy objectives over time. </li>
<li> Cloud/infrastructure providers: Cloud and infrastructure providers require details and assurances that workloads running on their services remain contained within the agreed logical and physical boundaries and comply with acceptable use. </li>
</ul>

TASK:
Derive security requirements for the platform itself. Take into account:
1. The SOA CR architecture,
2. The mission objectives above,
3. The stakeholder needs above.

OUTPUT:
Produce a Markdown table containing the following columns:
ID, RequirementName, Description, Verification, Class, Source:
<ul>
<li> ID: unique (e.g., SEC-001, SEC-002, …). </li>
<li> RequirementName: one word only (e.g., Authorization, Isolation, Logging). </li>
<li> Description: very short (one simple sentence, no more than one line). It must clearly express the security requirement and implicitly reflect at least one mission objective and one stakeholder need. </li>
<li> Verification: one or two words only (e.g., Penetration testing, Integration testing, Config review, Log inspection, and other suitable actions). </li>
<li> Class: A broader thematic security category (e.g., IAM, consolidation, Data Protection, Monitoring, and other suitable areas).  </li>
<li> Source: Which Security Mission Objectives (SMO) and Stakeholder Needs (SSN) were considered when producing the requirement? </li>
</ul>


