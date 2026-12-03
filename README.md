# Awesome-Application-Security-Center

# Awesome Application Security Center [![Awesome](https://awesome.re)](https://awesome.re)



Top Application Security Center (Opensource) 🌟 Star if you like it! 🌟



A curated list of the best open-source application security center & CNAPP software, vulnerability & container scanners (Snyk / Trivy / Grype alternatives), Static & Dynamic Application Security Testing (SAST/DAST), Cloud Security Posture Management (CSPM) & Kubernetes security platforms (Wiz / Prisma Cloud alternatives), runtime threat detection & eBPF security sensors (Falco / CrowdStrike alternatives), ASPM & vulnerability management dashboards, and commercial SaaS security platforms.



## Contents



- [Open-Source Software](#open-source-software)

  - [Software Composition Analysis (SCA), Container & Dependency Vulnerability Scanners (Snyk Alternatives)](#software-composition-analysis-sca-container--dependency-vulnerability-scanners-snyk-alternatives)

  - [Static Application Security Testing (SAST), Secret Scanning & IaC Security](#static-application-security-testing-sast-secret-scanning--iac-security)

  - [Cloud Security Posture Management (CSPM) & Kubernetes Security (Wiz / Prisma Cloud Alternatives)](#cloud-security-posture-management-cspm--kubernetes-security-wiz--prisma-cloud-alternatives)

  - [Runtime Workload Protection, eBPF Threat Detection & XDR (CrowdStrike / Lacework Alternatives)](#runtime-workload-protection-ebpf-threat-detection--xdr-crowdstrike--lacework-alternatives)

  - [Dynamic Application Security Testing (DAST) & API Security Scanners](#dynamic-application-security-testing-dast--api-security-scanners)

  - [Application Security Posture Management (ASPM) & Vulnerability Management Consoles](#application-security-posture-management-aspm--vulnerability-management-consoles)

- [SaaS / Hosted Platforms](#saas--hosted-platforms)

- [Contributing](#contributing)

- [License](#license)



---



## Open-Source Software



### Software Composition Analysis (SCA), Container & Dependency Vulnerability Scanners (Snyk Alternatives)



* [Trivy (Aqua Security)](https://trivy.dev) - Comprehensive, all-in-one open-source security scanner for container images, filesystems, Git repositories, Kubernetes clusters, SBOMs, and IaC misconfigurations. ([Source Code](https://github.com))

* [Grype (Anchore)](https://github.com) - Fast, open-source vulnerability scanner for container images and filesystems working seamlessly with Syft SBOMs.

* [Syft (Anchore)](https://github.com) - Open-source CLI tool and library for generating accurate Software Bills of Materials (SBOMs) in CycloneDX and SPDX formats from container images and codebases.

* [OWASP Dependency-Check](https://owasp.org) - Software Composition Analysis (SCA) utility that detects publicly disclosed vulnerabilities (CVEs) contained within project dependencies. ([Source Code](https://github.com))

* [OSV-Scanner (Google)](https://github.io) - Official open-source vulnerability scanner written in Go powered by the distributed Open Source Vulnerabilities (OSV) database. ([Source Code](https://github.com))



### Static Application Security Testing (SAST), Secret Scanning & IaC Security



* [Semgrep (OSS)](https://semgrep.dev) - Lightweight, fast static analysis engine for finding bugs, security vulnerabilities, and enforcing code standards across 30+ programming languages. ([Source Code](https://github.com))

* [OpenGrep](https://opengrep.dev) - Community-driven, fully open-source fork of Semgrep providing high-speed static code analysis and custom security rule execution. ([Source Code](https://github.com))

* [Bandit](https://readthedocs.io) - Open-source security linter designed to find common security issues in Python codebases via AST analysis. ([Source Code](https://github.com))

* [Checkov (Bridgecrew)](https://checkov.io) - Open-source static code analysis tool for scanning Infrastructure-as-Code (Terraform, Kubernetes, CloudFormation, Helm, Dockerfile) for cloud misconfigurations. ([Source Code](https://github.com))

* [Gitleaks](https://gitleaks.io) - Fast, open-source SAST tool for detecting hardcoded passwords, API keys, and tokens in Git repositories and CI/CD pipelines. ([Source Code](https://github.com))

* [TruffleHog](https://trufflesecurity.com) - Open-source secret scanner that discovers, classifies, and actively verifies live leaked credentials across Git, Docker, S3, and filesystems. ([Source Code](https://github.com))



### Cloud Security Posture Management (CSPM) & Kubernetes Security (Wiz / Prisma Cloud Alternatives)



* [Prowler](https://prowler.com) - Leading open-source Cloud Security Posture Management (CSPM) platform performing hundreds of security assessments, compliance checks (CIS, SOC2, PCI-DSS, HIPAA), and incident readiness across AWS, Azure, GCP, and Kubernetes. ([Source Code](https://github.com))

* [CloudSploit (Aqua Security)](https://github.com) - Open-source cloud security configuration monitoring engine scanning AWS, Azure, GCP, Oracle Cloud, and GitHub accounts for posture risks.

* [Kubescape (ARMO)](https://kubescape.io) - CNCF open-source Kubernetes security platform offering multi-cloud KSPM, RBAC visualizer, image vulnerability scanning, and runtime threat detection. ([Source Code](https://github.com))

* [Kube-bench (Aqua Security)](https://github.com) - Open-source tool checking whether Kubernetes clusters are deployed securely by running tests documented in the CIS Kubernetes Benchmark.

* [Steampipe & Powerpipe](https://powerpipe.io) - Open-source security and compliance dashboarding engines using SQL to audit AWS, GCP, Azure, Kubernetes, and GitHub posture in real time. ([Source Code](https://github.com))



### Runtime Workload Protection, eBPF Threat Detection & XDR (CrowdStrike / Lacework Alternatives)



* [Falco (CNCF)](https://falco.org) - Cloud-native runtime security project using eBPF and Linux kernel instrumentation to detect anomalous container, host, and Kubernetes behavior in real time. ([Source Code](https://github.com))

* [Tetragon (Cilium / Isovalent)](https://tetragon.io) - eBPF-based security observability and runtime enforcement engine providing real-time process, file, and network visibility with inline kernel-level blocking. ([Source Code](https://github.com))

* [Tracee (Aqua Security)](https://github.io) - Open-source runtime security and forensics tool built on eBPF for tracing Linux system calls and detecting container threats. ([Source Code](https://github.com))

* [Wazuh](https://wazuh.com) - Unified open-source XDR and SIEM platform providing endpoint security monitoring, file integrity monitoring, vulnerability detection, and compliance auditing. ([Source Code](https://github.com))

* [Velociraptor](https://velociraptor.app) - Advanced open-source endpoint visibility, digital forensics, and incident response (DFIR) platform for hunting threats across fleets. ([Source Code](https://github.com))



### Dynamic Application Security Testing (DAST) & API Security Scanners



* [OWASP ZAP (Zed Attack Proxy)](https://zaproxy.org) - World's most widely used open-source web application and API security scanner for automated penetration testing in CI/CD. ([Source Code](https://github.com))

* [Nuclei (ProjectDiscovery)](https://projectdiscovery.io) - Fast, customizable open-source vulnerability scanner powered by YAML templates for detecting web, API, cloud, and CVE exposures. ([Source Code](https://github.com))

* [Akto](https://akto.io) - Open-source API security platform providing automated API discovery, sensitive data detection, and 1,000+ OWASP API Top 10 security tests. ([Source Code](https://github.com))



### Application Security Posture Management (ASPM) & Vulnerability Management Consoles



* [OWASP DefectDojo](https://defectdojo.org) - Leading open-source Application Security Posture Management (ASPM) and vulnerability orchestration console aggregating findings from 150+ SAST, DAST, SCA, and cloud scanners. ([Source Code](https://github.com))

* [OWASP Dependency-Track](https://dependencytrack.org) - Intelligent open-source Component Analysis platform allowing organizations to identify and reduce risk in the software supply chain via continuous SBOM monitoring. ([Source Code](https://github.com))

* [Faraday (Community Edition)](https://faradaysec.com) - Open-source collaborative vulnerability management and penetration testing platform normalizing findings across security tools. ([Source Code](https://github.com))

* [OpenVAS (Greenbone Community Edition)](https://openvas.org) - Full-featured open-source network and infrastructure vulnerability scanner (Tenable Nessus alternative). ([Source Code](https://github.com))

* [CISO Assistant](https://intuitem.com) - Open-source GRC and continuous compliance platform (Vanta alternative) supporting SOC 2, ISO 27001, NIST CSF, and risk tracking. ([Source Code](https://github.com))



---

## Sector Overview & Market Dynamics

The global Application Security (AppSec) and Cloud-Native Application Protection Platform (CNAPP) market is estimated at roughly $10–15 billion annually and is growing rapidly as organizations shift security left into CI/CD pipelines and cloud-native environments. The sector is moderately fragmented, featuring a mix of consolidated enterprise platforms (such as Wiz, Prisma Cloud, and Snyk) alongside specialized point solutions and widely adopted open-source tools across SAST, DAST, SCA, and runtime security.

## SaaS / Hosted Platforms



* [Dynatrace Application Security (Security Center)](https://dynatrace.com) - Runtime application protection and vulnerability analytics platform combining OneAgent telemetry with Davis AI to prioritize exploitable vulnerabilities in production.
