<p align="center">
  <img src="assets/banner.svg" alt="Awesome Application Security Center - Curated Open-Source AppSec, CNAPP, SAST, DAST, SCA &amp; SaaS Platforms" width="100%" />
</p>

<p align="center">
  <a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a>
  <a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
  <a href="https://awesome.re"><img src="https://awesome.re/badge.svg" alt="Awesome" /></a>
  <a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow" /></a>
</p>

# 🛡️ Awesome Application Security Center

**Top Open-Source Application Security (AppSec), CNAPP, DevSecOps & Vulnerability Management Tools** 🌟 *Star this repo if you find it useful!* 🌟

A curated, SEO-friendly directory of the best open-source application security centers & CNAPP software, vulnerability & container scanners (Snyk / Trivy / Grype alternatives), Static & Dynamic Application Security Testing (SAST/DAST), Cloud Security Posture Management (CSPM) & Kubernetes security platforms (Wiz / Prisma Cloud alternatives), runtime threat detection & eBPF security sensors (Falco / CrowdStrike alternatives), ASPM & vulnerability management dashboards, and commercial SaaS security platforms.

---

## 📑 Table of Contents

- [🧰 Open-Source Application Security Software](#-open-source-application-security-software)
  - [📦 Software Composition Analysis (SCA), Container & Dependency Scanners](#-software-composition-analysis-sca-container--dependency-scanners)
  - [🔍 Static Application Security Testing (SAST), Secret Scanning & IaC Security](#-static-application-security-testing-sast-secret-scanning--iac-security)
  - [☁️ Cloud Security Posture Management (CSPM) & Kubernetes Security](#️-cloud-security-posture-management-cspm--kubernetes-security)
  - [⚡ Runtime Workload Protection, eBPF Threat Detection & XDR](#-runtime-workload-protection-ebpf-threat-detection--xdr)
  - [🌐 Dynamic Application Security Testing (DAST) & API Security Scanners](#-dynamic-application-security-testing-dast--api-security-scanners)
  - [📊 Application Security Posture Management (ASPM) & Vulnerability Consoles](#-application-security-posture-management-aspm--vulnerability-consoles)
- [📈 Sector Overview & Market Dynamics](#-sector-overview--market-dynamics)
- [🚀 SaaS / Hosted Application Security Platforms](#-saas--hosted-application-security-platforms)
- [🤝 Contributing](#-contributing)
- [📄 License](#-license)

---

## 🧰 Open-Source Application Security Software

### 📦 Software Composition Analysis (SCA), Container & Dependency Scanners

* **[Trivy (Aqua Security)](https://trivy.dev)** [![GitHub_Stars](https://img.shields.io/github/stars/aquasecurity/trivy?style=social&color=white)](https://github.com/aquasecurity/trivy/stargazers) — Comprehensive, all-in-one open-source security scanner for container images, filesystems, Git repositories, Kubernetes clusters, SBOMs, and IaC misconfigurations.
* **[Grype (Anchore)](https://github.com/anchore/grype)** [![GitHub_Stars](https://img.shields.io/github/stars/anchore/grype?style=social&color=white)](https://github.com/anchore/grype/stargazers) — Fast, open-source vulnerability scanner for container images and filesystems working seamlessly with Syft SBOMs.
* **[OSV-Scanner (Google)](https://google.github.io/osv-scanner/)** [![GitHub_Stars](https://img.shields.io/github/stars/google/osv-scanner?style=social&color=white)](https://github.com/google/osv-scanner/stargazers) — Official open-source vulnerability scanner written in Go powered by the distributed Open Source Vulnerabilities (OSV) database.
* **[Clair (Quay)](https://quay.github.io/clair/)** [![GitHub_Stars](https://img.shields.io/github/stars/quay/clair?style=social&color=white)](https://github.com/quay/clair/stargazers) — Open-source static analysis engine for detecting vulnerabilities in OCI and Docker container images.
* **[Syft (Anchore)](https://github.com/anchore/syft)** [![GitHub_Stars](https://img.shields.io/github/stars/anchore/syft?style=social&color=white)](https://github.com/anchore/syft/stargazers) — Open-source CLI tool and library for generating accurate Software Bills of Materials (SBOMs) in CycloneDX and SPDX formats from container images and codebases.
* **[OWASP Dependency-Check](https://owasp.org/www-project-dependency-check/)** [![GitHub_Stars](https://img.shields.io/github/stars/jeremylong/DependencyCheck?style=social&color=white)](https://github.com/jeremylong/DependencyCheck/stargazers) — Software Composition Analysis (SCA) utility that detects publicly disclosed vulnerabilities (CVEs) contained within project dependencies.

### 🔍 Static Application Security Testing (SAST), Secret Scanning & IaC Security

* **[Gitleaks](https://gitleaks.io)** [![GitHub_Stars](https://img.shields.io/github/stars/gitleaks/gitleaks?style=social&color=white)](https://github.com/gitleaks/gitleaks/stargazers) — Fast, open-source SAST tool for detecting hardcoded passwords, API keys, and tokens in Git repositories and CI/CD pipelines.
* **[TruffleHog](https://trufflesecurity.com)** [![GitHub_Stars](https://img.shields.io/github/stars/trufflesecurity/trufflehog?style=social&color=white)](https://github.com/trufflesecurity/trufflehog/stargazers) — Open-source secret scanner that discovers, classifies, and actively verifies live leaked credentials across Git, Docker, S3, and filesystems.
* **[Semgrep (OSS)](https://semgrep.dev)** [![GitHub_Stars](https://img.shields.io/github/stars/semgrep/semgrep?style=social&color=white)](https://github.com/semgrep/semgrep/stargazers) — Lightweight, fast static analysis engine for finding bugs, security vulnerabilities, and enforcing code standards across 30+ programming languages.
* **[Checkov (Bridgecrew)](https://checkov.io)** [![GitHub_Stars](https://img.shields.io/github/stars/bridgecrewio/checkov?style=social&color=white)](https://github.com/bridgecrewio/checkov/stargazers) — Open-source static code analysis tool for scanning Infrastructure-as-Code (Terraform, Kubernetes, CloudFormation, Helm, Dockerfile) for cloud misconfigurations.
* **[Bandit](https://bandit.readthedocs.io)** [![GitHub_Stars](https://img.shields.io/github/stars/PyCQA/bandit?style=social&color=white)](https://github.com/PyCQA/bandit/stargazers) — Open-source security linter designed to find common security issues in Python codebases via AST analysis.
* **[OpenGrep](https://opengrep.dev)** [![GitHub_Stars](https://img.shields.io/github/stars/opengrep/opengrep?style=social&color=white)](https://github.com/opengrep/opengrep/stargazers) — Community-driven, fully open-source fork of Semgrep providing high-speed static code analysis and custom security rule execution.
* **[KICS (Checkmarx)](https://kics.io)** [![GitHub_Stars](https://img.shields.io/github/stars/Checkmarx/kics?style=social&color=white)](https://github.com/Checkmarx/kics/stargazers) — Open-source Keeping Infrastructure as Code Secure (KICS) scanner for Terraform, Kubernetes, Docker, Ansible, and CloudFormation.

### ☁️ Cloud Security Posture Management (CSPM) & Kubernetes Security

* **[Prowler](https://prowler.com)** [![GitHub_Stars](https://img.shields.io/github/stars/prowler-cloud/prowler?style=social&color=white)](https://github.com/prowler-cloud/prowler/stargazers) — Leading open-source Cloud Security Posture Management (CSPM) platform performing hundreds of security assessments, compliance checks (CIS, SOC2, PCI-DSS, HIPAA), and incident readiness across AWS, Azure, GCP, and Kubernetes.
* **[Kubescape (ARMO)](https://kubescape.io)** [![GitHub_Stars](https://img.shields.io/github/stars/kubescape/kubescape?style=social&color=white)](https://github.com/kubescape/kubescape/stargazers) — CNCF open-source Kubernetes security platform offering multi-cloud KSPM, RBAC visualizer, image vulnerability scanning, and runtime threat detection.
* **[Kube-bench (Aqua Security)](https://github.com/aquasecurity/kube-bench)** [![GitHub_Stars](https://img.shields.io/github/stars/aquasecurity/kube-bench?style=social&color=white)](https://github.com/aquasecurity/kube-bench/stargazers) — Open-source tool checking whether Kubernetes clusters are deployed securely by running tests documented in the CIS Kubernetes Benchmark.
* **[Steampipe & Powerpipe](https://powerpipe.io)** [![GitHub_Stars](https://img.shields.io/github/stars/turbot/steampipe?style=social&color=white)](https://github.com/turbot/steampipe/stargazers) — Open-source security and compliance dashboarding engines using SQL to audit AWS, GCP, Azure, Kubernetes, and GitHub posture in real time.
* **[CloudSploit (Aqua Security)](https://github.com/aquasecurity/cloudsploit)** [![GitHub_Stars](https://img.shields.io/github/stars/aquasecurity/cloudsploit?style=social&color=white)](https://github.com/aquasecurity/cloudsploit/stargazers) — Open-source cloud security configuration monitoring engine scanning AWS, Azure, GCP, Oracle Cloud, and GitHub accounts for posture risks.

### ⚡ Runtime Workload Protection, eBPF Threat Detection & XDR

* **[Wazuh](https://wazuh.com)** [![GitHub_Stars](https://img.shields.io/github/stars/wazuh/wazuh?style=social&color=white)](https://github.com/wazuh/wazuh/stargazers) — Unified open-source XDR and SIEM platform providing endpoint security monitoring, file integrity monitoring, vulnerability detection, and compliance auditing.
* **[Falco (CNCF)](https://falco.org)** [![GitHub_Stars](https://img.shields.io/github/stars/falcosecurity/falco?style=social&color=white)](https://github.com/falcosecurity/falco/stargazers) — Cloud-native runtime security project using eBPF and Linux kernel instrumentation to detect anomalous container, host, and Kubernetes behavior in real time.
* **[Tetragon (Cilium / Isovalent)](https://tetragon.io)** [![GitHub_Stars](https://img.shields.io/github/stars/cilium/tetragon?style=social&color=white)](https://github.com/cilium/tetragon/stargazers) — eBPF-based security observability and runtime enforcement engine providing real-time process, file, and network visibility with inline kernel-level blocking.
* **[Tracee (Aqua Security)](https://aquasecurity.github.io/tracee/)** [![GitHub_Stars](https://img.shields.io/github/stars/aquasecurity/tracee?style=social&color=white)](https://github.com/aquasecurity/tracee/stargazers) — Open-source runtime security and forensics tool built on eBPF for tracing Linux system calls and detecting container threats.
* **[Velociraptor](https://velociraptor.app)** [![GitHub_Stars](https://img.shields.io/github/stars/Velocidex/velociraptor?style=social&color=white)](https://github.com/Velocidex/velociraptor/stargazers) — Advanced open-source endpoint visibility, digital forensics, and incident response (DFIR) platform for hunting threats across fleets.

### 🌐 Dynamic Application Security Testing (DAST) & API Security Scanners

* **[Nuclei (ProjectDiscovery)](https://projectdiscovery.io)** [![GitHub_Stars](https://img.shields.io/github/stars/projectdiscovery/nuclei?style=social&color=white)](https://github.com/projectdiscovery/nuclei/stargazers) — Fast, customizable open-source vulnerability scanner powered by YAML templates for detecting web, API, cloud, and CVE exposures.
* **[OWASP ZAP (Zed Attack Proxy)](https://zaproxy.org)** [![GitHub_Stars](https://img.shields.io/github/stars/zaproxy/zaproxy?style=social&color=white)](https://github.com/zaproxy/zaproxy/stargazers) — World's most widely used open-source web application and API security scanner for automated penetration testing in CI/CD.
* **[Akto](https://akto.io)** [![GitHub_Stars](https://img.shields.io/github/stars/akto-api-security/akto?style=social&color=white)](https://github.com/akto-api-security/akto/stargazers) — Open-source API security platform providing automated API discovery, sensitive data detection, and 1,000+ OWASP API Top 10 security tests.

### 📊 Application Security Posture Management (ASPM) & Vulnerability Consoles

* **[Faraday (Community Edition)](https://faradaysec.com)** [![GitHub_Stars](https://img.shields.io/github/stars/infobyte/faraday?style=social&color=white)](https://github.com/infobyte/faraday/stargazers) — Open-source collaborative vulnerability management and penetration testing platform normalizing findings across security tools.
* **[OWASP DefectDojo](https://defectdojo.org)** [![GitHub_Stars](https://img.shields.io/github/stars/DefectDojo/django-DefectDojo?style=social&color=white)](https://github.com/DefectDojo/django-DefectDojo/stargazers) — Leading open-source Application Security Posture Management (ASPM) and vulnerability orchestration console aggregating findings from 150+ SAST, DAST, SCA, and cloud scanners.
* **[OpenVAS (Greenbone Community Edition)](https://openvas.org)** [![GitHub_Stars](https://img.shields.io/github/stars/greenbone/openvas-scanner?style=social&color=white)](https://github.com/greenbone/openvas-scanner/stargazers) — Full-featured open-source network and infrastructure vulnerability scanner (Tenable Nessus alternative).
* **[CISO Assistant](https://intuitem.com)** [![GitHub_Stars](https://img.shields.io/github/stars/intuitem/ciso-assistant-community?style=social&color=white)](https://github.com/intuitem/ciso-assistant-community/stargazers) — Open-source GRC and continuous compliance platform (Vanta alternative) supporting SOC 2, ISO 27001, NIST CSF, and risk tracking.
* **[OWASP Dependency-Track](https://dependencytrack.org)** [![GitHub_Stars](https://img.shields.io/github/stars/DependencyTrack/dependency-track?style=social&color=white)](https://github.com/DependencyTrack/dependency-track/stargazers) — Intelligent open-source Component Analysis platform allowing organizations to identify and reduce risk in the software supply chain via continuous SBOM monitoring.

---

## 📈 Sector Overview & Market Dynamics

The global Application Security (AppSec) and Cloud-Native Application Protection Platform (CNAPP) market is estimated at roughly **$10–15 billion annually** and is growing rapidly as organizations shift security left into CI/CD pipelines and cloud-native environments. The sector is **moderately fragmented**, featuring a mix of consolidated enterprise platforms (such as Wiz, Prisma Cloud, and Snyk) alongside specialized point solutions and widely adopted open-source tools across SAST, DAST, SCA, and runtime security.

---

## 🚀 SaaS / Hosted Application Security Platforms

| Product | Description | Starting Price | Free Tier / Trial Limits | Company Size (Valuation / Revenue) |
| :--- | :--- | :--- | :--- | :--- |
| **[Prisma Cloud (Palo Alto Networks)](https://www.paloaltonetworks.com/prisma/cloud)** | Comprehensive multi-cloud CNAPP offering CSPM, CWPP, CIEM, and IaC security. | Starts at **$9,000–$18,000/year** (100+ Prisma Cloud Credits for basic CSPM) | **14–15 day free trial / PoC** via AWS & Cloud Marketplaces (no permanent free tier) | **~$130B+ Market Cap** (Palo Alto Networks, NASDAQ: PANW) |
| **[Wiz](https://www.wiz.io)** | Agentless Cloud-Native Application Protection Platform (CNAPP) for full-stack cloud risk visibility. | Starts at **$25,000/year** for smaller cloud footprints | **Short-term PoC / guided trial** only (no permanent free tier) | **$32B Acquisition** by Google (>$1B ARR) |
| **[Dynatrace Application Security](https://www.dynatrace.com/platform/application-security/)** | Runtime application protection & vulnerability analytics combining OneAgent telemetry with Davis AI. | **$0.00225 / memory-GiB-hour** (~$13/month per 8 GiB host for RVA/RAP) | **15-day free trial** with full platform access (no permanent free tier) | **~$10B–$11B Market Cap** (~$2.2B ARR) |
| **[Snyk](https://snyk.io)** | Developer-first AppSec platform covering SAST, SCA, Container, and IaC security. | **$25–$98 / developer / month** (Team Plan) | **Free Forever Plan ($0)**: limited monthly tests across Open Source, Code, Container & IaC | **$7.4B Valuation** (~$330M ARR) |

---

## 🤝 Contributing

Contributions are welcome! Please feel free to submit a Pull Request to add new open-source AppSec tools, update Stars_Counts, or refine SaaS pricing details.

## ⭐ Star History

[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-Application-Security-Center&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-Application-Security-Center&type=date&legend=top-left)

## 💖 Support

Thank you for visiting **Awesome Application Security Center**! If you found this curated list helpful, please consider:
- ⭐ **Starring** this repository
- 🍴 **Forking** and contributing new tools
- 📢 **Sharing** it with your team and community
- ☕ **Buying me a coffee** via the [GitHub Sponsors Dashboard](https://github.com/sponsors/ishandutta2007)

## 📄 License

[![CC0](https://mirrors.creativecommons.org/presskit/buttons/88x31/svg/cc-zero.svg)](https://creativecommons.org/publicdomain/zero/1.0/)
