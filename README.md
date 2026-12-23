# Ahmed Mejbri

**Security Engineer · ISO 27001 GRC & Cyber Risk · DevSecOps**

I work on both sides of security: the technical controls, and the governance that proves they work.

[Website](https://ahmedmejbri.me) · [LinkedIn](https://www.linkedin.com/in/ahmedmejbri/) · [TryHackMe](https://tryhackme.com/p/Yahmedd)

## GRC consultant assistant

<a href="https://ahmedmejbri.me/demo/grc-dashboard.html"><img src="assets/dashboard-demo.gif" width="100%" alt="Walk through the client dashboard: applicable laws, ISO 27001 readiness, progress over time, vulnerabilities and action plan"></a>

It takes a client from the scoping questionnaire to the ISO 27001 gap analysis, risk register, policies, continuity plan and this dashboard. It runs offline, in English and French. The client shown is fictional.

**[Open the live dashboard](https://ahmedmejbri.me/demo/grc-dashboard.html)** · [Version française](https://ahmedmejbri.me/demo/grc-dashboard-fr.html) · [Narrated video](https://github.com/Yahmedd/grc-consultant-assistant/blob/main/docs/dashboard_demo.mp4) · [Code](https://github.com/Yahmedd/grc-consultant-assistant)

## SOC as code + GRC

<a href="https://github.com/Yahmedd/soc-as-code-platform"><img src="assets/detection-tests.gif" width="100%" alt="Terminal: 19 of 19 custom Suricata rules fire on their attack traffic, none on normal browsing"></a>

A SOC lab deployed with Terraform and Ansible: Wazuh, Suricata, MISP, TheHive, Cortex, Velociraptor and Grafana. Custom detections are mapped to MITRE ATT&CK and to the ISO 27001:2022 control they support. The recording replays generated attack traffic through Suricata to check all 19 network rules.

[Code](https://github.com/Yahmedd/soc-as-code-platform) · [Detection mapping](https://github.com/Yahmedd/soc-as-code-platform/blob/main/compliance/detection-mapping.md) · [Incident playbooks](https://github.com/Yahmedd/soc-as-code-platform/tree/main/compliance/incident-response)

## More projects

<table>
<tr>
<td width="50%" valign="top">
<a href="https://github.com/Yahmedd/grc-questionnaire-agent"><img src="assets/questionnaire-answers.png" alt="Draft answers to a customer security questionnaire, each with its ISO 27001 control"></a>
<h3><a href="https://github.com/Yahmedd/grc-questionnaire-agent">Security questionnaire agent</a></h3>
Drafts answers to customer questionnaires from recorded ISO 27001 evidence only. It found the right control for 25 of 30 held-out questions, so a human still reviews every answer.
</td>
<td width="50%" valign="top">
<a href="https://github.com/Yahmedd/third-party-security-assessment-sample"><img src="assets/supplier-assessment.png" alt="Supplier assessment report: 75% score, approved with conditions"></a>
<h3><a href="https://github.com/Yahmedd/third-party-security-assessment-sample">Third-party security assessment</a></h3>
Supplier review for a fictional fintech: tiering, a 31-question questionnaire mapped to ISO 27001 and DORA, an ISO 27005 risk register and a go/no-go decision.
</td>
</tr>
<tr>
<td width="50%" valign="top">
<a href="https://github.com/Yahmedd/devsecops-security"><img src="assets/pipeline-run.png" alt="GitHub Actions run: tests, SAST, SCA, secret detection and container scan passed"></a>
<h3><a href="https://github.com/Yahmedd/devsecops-security">DevSecOps security pipeline</a></h3>
GitHub Actions checks for a containerised Flask app: tests, Bandit, pip-audit, Gitleaks and Trivy.
</td>
<td width="50%" valign="top">
<a href="https://github.com/Yahmedd/aws-cloud-security-lab"><img src="assets/aws-monitoring.png" alt="CloudWatch dashboard of the AWS lab with blocked requests and load balancer metrics"></a>
<h3><a href="https://github.com/Yahmedd/aws-cloud-security-lab">AWS cloud security lab</a></h3>
Segmented AWS environment with WAF, load balancing, CloudWatch monitoring and CloudTrail auditing.
</td>
</tr>
</table>

- [ISO 27001 maturity, EBIOS RM and continuity plan](https://github.com/Yahmedd/iso27001-maturity-assessment-sample): a full GRC case study for a fictional fintech
- [NIS2, DORA and SOC 2 to ISO 27001 mapping](https://github.com/Yahmedd/nis2-dora-iso27001-mapping): what an existing ISMS covers, and what is still missing
- [ISMS RAG platform](https://github.com/Yahmedd/isms-rag-platform): questions in English or French over security frameworks, with an OWASP LLM Top 10 threat model
- [Network scanner](https://github.com/Yahmedd/NetworkScanner): desktop tool for host and service discovery, built on Nmap

## Stack

**GRC:** ISO 27001 · NIS2 · DORA · SOC 2 · EBIOS RM · ISO 22301 · NIST CSF  
**Security operations:** Wazuh · Suricata · MISP · TheHive · Velociraptor · MITRE ATT&CK  
**Engineering:** Linux · AWS · Docker · Terraform · Ansible · GitHub Actions · Python

**Certifications:** [eJPT](https://certs.ine.com/a6805872-064a-429f-9e5f-1d34faa9b72f#acc.FUe8w4f7) (INE) · [AWS Academy Cloud Security Foundations](https://www.credly.com/badges/433a4dfd-2d42-47c8-bc4e-18220a89894e) · Microsoft Applied Skills: Entra identities and access
