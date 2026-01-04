# ISO 62304 & ISO 13485 Assessment for Awesome-SaMD

## Current Link Assessment

### ✅ Excellent ISO 62304/13485 Alignment

**Quality Management**
- **OpenRegulatory Templates** - Explicitly covers ISO 13485, IEC 62304, ISO 14971, and ISO 62366. Excellent resource.

**ALM**
- **Tuleap** - Specifically mentions ISO 13485 and IEC 62304 capabilities. Well-aligned.

**Requirements Management**
- **RDM (Regulatory Documentation Manager)** - Explicitly designed for IEC 62304, ISO 14971, FDA 510(k). Outstanding fit.
- **Doorstop**, **rtm_doorstop**, **rmToo** - Good traceability tools supporting regulatory needs.

**Unit Implementation**
- **Ferrocene** - IEC 62304 Class C qualified Rust toolchain. Exceptional resource for medical device software.

**SBOM Tools**
- All SBOM tools (Trivy, OWASP Dependency-Track, CycloneDX, SPDX, Syft, Grype) - Critical for IEC 62304 SOUP management and cybersecurity requirements.

### ⚠️ Good but General Purpose

**Architectural Design**
- C4 Model, Gaphor, Archi, Modelio - General modeling tools, not medical device specific but useful.

**Security Analysis**
- All threat modeling tools - Good for risk management (ISO 14971) but not medical device specific.

**V&V**
- QaraTMS, Kiwi TCMS - General test management, would benefit from medical device specific context.

**Cybersecurity**
- SonarQube, Betterscan, OWASP ZAP - General security tools, applicable but not medical device focused.

### 📋 Missing Critical Areas

1. **ISO 13485 QMS Platforms** - No dedicated QMS software
2. **ISO 14971 Risk Management** - No specific risk management tools
3. **IEC 62366 Usability Engineering** - Not covered
4. **CAPA Systems** - No corrective/preventive action tracking
5. **Post-Market Surveillance** - Not covered
6. **Design Controls/DHF** - Limited coverage
7. **Configuration Management** - No specific tools beyond general version control
8. **21 CFR Part 11** - E-signature compliance not addressed
9. **SOUP Management** - Limited license compliance tools
10. **CI/CD Validation** - No medical device specific pipeline tools

---

## Recommended Additions

### Quality Management Systems

**High Priority:**
- **[Tidepool qmsOS](https://www.tidepool.org/open)** - ISO 13485:2016 certified open-source QMS built on Google Workspaces, Jira, Confluence, and Slack. First truly open-source, certified medical device QMS.
- **[QDMS](https://github.com/qdms/qdms)** - Open-source QMS focused on document management, audits, and compliance tracking for ISO 9001/13485.

**Worth Considering:**
- **[GitLab ISO 13485 Compliance](https://about.gitlab.com/solutions/iso-13485/)** - Using GitLab for ISO 13485 compliance (note: e-signatures may not be 21 CFR Part 11 compliant).
- **[Setting Up QMS in GitHub/GitLab](https://openregulatory.com/quality-management-system-qms-in-github-gitlab/)** - Guide for using version control as QMS foundation.

### Risk Management (ISO 14971)

**High Priority:**
- **[CAIRIS](https://github.com/cairis-platform/cairis)** - Already in the list but should be highlighted for ISO 14971 risk analysis capabilities.
- **FMEA/FTA Templates** - While not software, open-source templates would be valuable.

**Note:** Most ISO 14971 tools are commercial. Consider creating a section on methodologies (FMEA, FTA, HAZOP, PHA) with references to open frameworks.

### SOUP Management & License Compliance

**High Priority:**
- **[soup](https://github.com/Cloud-Officer/soup)** - Tool for SOUP list generation and license compliance checking per IEC 62304 Section 8.1.2. Supports multiple package managers (Bundler, CocoaPods, Composer, PIP, SPM, Yarn).
- **[FOSSology](https://www.fossology.org/)** - Open-source license compliance software system and toolkit for scanning software packages.
- **[REUSE](https://reuse.software/)** - Initiative to make licensing and copyright easy for developers, provides specifications and tools.
- **[LicenseFinder](https://github.com/pivotal/LicenseFinder)** - Find licenses for project dependencies across multiple package managers.

### Configuration Management

**High Priority:**
- **[Git](https://git-scm.com/)** - Should be explicitly listed as the foundation for IEC 62304 configuration management.
- **[GitLab](https://about.gitlab.com/)** / **[GitHub](https://github.com/)** - Should note their configuration management, traceability, and audit trail capabilities for IEC 62304 Clause 8.

**Worth Considering:**
- **[Fossil](https://fossil-scm.org/)** - Distributed version control with integrated wiki, bug tracking, and web interface - all-in-one CM solution.

### Documentation Automation

**High Priority:**
- **[RDM](https://github.com/innolitics/rdm)** - Already listed but should be highlighted for markdown-based regulatory documentation generation.
- **[Pandoc](https://pandoc.org/)** - Universal document converter, crucial for converting markdown to regulatory submission formats.
- **[Sphinx](https://www.sphinx-doc.org/)** - Documentation generator that can be used with Open-Needs for requirements management.
- **[Open-Needs](https://github.com/useblocks/sphinxcontrib-needs)** - Sphinx extension for managing requirements, test cases, and creating traceability.

### Requirements Management (Additional)

**Worth Considering:**
- **[Open-Needs](https://github.com/useblocks/sphinxcontrib-needs)** - Sphinx-based requirements management with traceability matrices.
- **[FRET](https://github.com/NASA-SW-VnV/fret)** - NASA's Framework for Requirements Elicitation and Specification.
- **[Duvet](https://github.com/awslabs/duvet)** - Requirements traceability tool from AWS Labs.

### CAPA & Issue Tracking

**Worth Considering:**
- **General Issue Trackers with Medical Device Context:**
  - **[Jira](https://www.atlassian.com/software/jira)** - While not open-source, widely used and can be configured for CAPA workflows.
  - **[GitLab Issues](https://docs.gitlab.com/ee/user/project/issues/)** / **[GitHub Issues](https://github.com/features/issues)** - Can be adapted for CAPA tracking with proper workflows.
  - **[Redmine](https://www.redmine.org/)** - Open-source project management and issue tracking, can be customized for CAPA.
  - **[Taiga](https://www.taiga.io/)** - Open-source agile project management platform.

**Note:** Dedicated open-source CAPA systems for medical devices are rare. Most organizations adapt general issue trackers or use commercial solutions.

### Usability Engineering (IEC 62366)

**Educational Resources:**
- **[OpenRegulatory Usability Templates](https://openregulatory.com/or_template/)** - Free templates for usability summative evaluation.
- **Reference:** Design of Open-Source Medical Devices for Improved Usability (Springer chapter on applying IEC 62366 to open-source devices).

**Tools:**
- Most usability testing tools are general UX tools, not medical device specific. Consider adding:
  - **[Open Broadcaster Software (OBS)](https://obsproject.com/)** - For recording usability sessions.
  - **[OpenSesame](https://osdoc.cogsci.nl/)** - For creating psychology/usability experiments.

### Post-Market Surveillance

**High Priority:**
- **[OWASP Dependency-Track](https://dependencytrack.org/)** - Already listed for SBOM, but should be highlighted for post-market vulnerability monitoring.
- **[OpenObserve](https://openobserve.ai/)** - Open-source observability platform for logs, metrics, traces (for monitoring deployed medical devices).
- **[Grafana](https://grafana.com/)** - Open-source analytics and monitoring (useful for post-market surveillance dashboards).

**Worth Considering:**
- **[Matomo](https://matomo.org/)** - Open-source analytics platform (for SaMD usage analytics, privacy-compliant).
- **[Sentry](https://sentry.io/welcome/)** - Open-source error tracking (community edition available).

### CI/CD & Validation

**High Priority:**
- **[GitLab CI/CD](https://docs.gitlab.com/ee/ci/)** - Open-source CI/CD with comprehensive pipeline validation capabilities.
- **[Jenkins](https://www.jenkins.io/)** - Open-source automation server for building CI/CD pipelines.
- **[GitHub Actions](https://github.com/features/actions)** - CI/CD integrated with GitHub (free for public repos).

**Testing Frameworks:**
- **[Robot Framework](https://robotframework.org/)** - Open-source automation framework for test automation and robotic process automation.
- **[Pytest](https://pytest.org/)** - Python testing framework widely used in medical device software.
- **[JUnit](https://junit.org/)** - Java testing framework.
- **[Selenium](https://www.selenium.dev/)** - Web application testing automation.

### Container & Deployment Validation

**Worth Considering:**
- **[Docker](https://www.docker.com/)** - Container platform (should note validation requirements for medical devices).
- **[Harbor](https://goharbor.io/)** - Open-source container registry with security scanning.
- **[Kubernetes](https://kubernetes.io/)** - Container orchestration (note HIPAA/HITRUST considerations).
- **[k9s](https://k9scli.io/)** - Terminal UI for Kubernetes cluster management.

### Static Analysis (Additional)

**High Priority:**
- **[Cppcheck](http://cppcheck.net/)** - Static analysis for C/C++.
- **[Pylint](https://pylint.org/)** / **[Flake8](https://flake8.pycqa.org/)** - Python static analysis.
- **[ESLint](https://eslint.org/)** - JavaScript/TypeScript linting.
- **[Clippy](https://github.com/rust-lang/rust-clippy)** - Rust linter (pairs well with Ferrocene).

### Additional Standards & Guidance

**High Priority:**
- **[ISO 14971:2019](https://www.iso.org/standard/72704.html)** - Risk management for medical devices (add to Standards section).
- **[IEC 62366-1:2015](https://www.iso.org/standard/63179.html)** - Usability engineering for medical devices.
- **[IEC 82304-1](https://www.iso.org/standard/59543.html)** - Health software general requirements for product safety.
- **[ISO/TR 80002-2:2017](https://www.iso.org/standard/60044.html)** - Validation of software for medical device QMS.
- **[FDA 21 CFR Part 820 (QMSR)](https://www.ecfr.gov/current/title-21/chapter-I/subchapter-H/part-820)** - Quality System Regulation.
- **[FDA 21 CFR Part 11](https://www.ecfr.gov/current/title-21/chapter-I/subchapter-A/part-11)** - Electronic Records and Electronic Signatures.

### Educational Resources

**High Priority:**
- **[OpenRegulatory Learn](https://openregulatory.com/learn)** - Free educational content on medical device compliance.
- **[Medical Device HQ](https://medicaldevicehq.com/)** - Illustrated guides and educational content.
- **[Johner Institute Blog](https://blog.johner-institute.com/)** - Articles on medical device compliance.

---

## New Section Recommendations

### 1. Add "Risk Management (ISO 14971)" Section
Currently, risk analysis is under "Security Analysis" but should have its own section covering:
- ISO 14971 methodology and tools
- FMEA/FTA/HAZOP frameworks
- Risk management templates
- Integration with CAIRIS (already listed)

### 2. Add "Usability Engineering (IEC 62366)" Section
Critical standard not currently covered:
- Templates and guidance
- Usability testing tools
- Integration with risk management

### 3. Add "Configuration Management" Section
IEC 62304 Clause 8 requirement:
- Version control systems (Git)
- Configuration management platforms
- Change control tools

### 4. Add "Post-Market Surveillance" Section
ISO 13485 and regulatory requirement:
- Monitoring and observability tools
- Analytics platforms
- Incident tracking
- Vulnerability management (link to SBOM tools)

### 5. Add "Quality Management Systems" Section
Separate from general quality management:
- Complete QMS platforms (Tidepool qmsOS)
- Document management systems
- CAPA systems
- Audit trail and e-signature considerations

### 6. Add "CI/CD & Automation" Section
Under software development lifecycle:
- CI/CD platforms
- Automated testing frameworks
- Container and deployment tools
- Pipeline validation

### 7. Expand "Documentation" Section
Currently not explicitly covered:
- Documentation generation tools (Pandoc, Sphinx)
- DHF/DMR/DHR management
- IFU/Labeling tools
- Regulatory submission formatting

### 8. Add "SOUP Management" Section
Critical IEC 62304 requirement:
- License compliance tools
- SOUP inventory management
- Third-party component tracking
- Link to existing SBOM section

---

## Summary Statistics

**Current Status:**
- Total links in repository: ~40
- ISO 62304/13485 specific: ~15 (38%)
- General purpose but applicable: ~25 (62%)

**Gaps Identified:**
- 10 major capability gaps
- 8 recommended new sections
- 50+ potential additions identified

**Priority Recommendations:**
1. Add Tidepool qmsOS (groundbreaking ISO 13485 certified open-source QMS)
2. Add SOUP management tools section
3. Restructure to add ISO 14971 risk management section
4. Add configuration management section
5. Add post-market surveillance section
6. Expand with CI/CD and automation tools
7. Add usability engineering resources
8. Include additional regulatory standards

---

## Sources

### Standards & Regulatory
- [IEC 62304:2006 - Medical device software lifecycle processes](https://www.iso.org/standard/38421.html)
- [ISO 13485:2016 - Medical devices QMS requirements](https://www.iso.org/standard/59752.html)
- [ISO 14971:2019 - Risk management for medical devices](https://www.iso.org/standard/72704.html)
- [IEC 62366-1:2015 - Usability engineering for medical devices](https://www.iso.org/standard/63179.html)
- [21 CFR Part 820 - Quality System Regulation](https://www.ecfr.gov/current/title-21/chapter-I/subchapter-H/part-820)
- [21 CFR Part 11 - Electronic Records and Signatures](https://www.ecfr.gov/current/title-21/chapter-I/subchapter-A/part-11)

### QMS & Quality Management
- [Tidepool's Open Source QMS Gets ISO 13485 Certified](https://www.tidepool.org/blog/tidepools-open-source-qms-gets-iso-13485-certified)
- [Tidepool Achieves ISO 13485 Certification](https://www.businesswire.com/news/home/20250418072247/en/Tidepool-Achieves-ISO-13485-Certification-for-Open-Source-Quality-Management-System)
- [QMS Software for Medical Devices Comparison](https://openregulatory.com/articles/qms-software-iso-13485-comparison)
- [Free Open Source QMS Tools 2025](https://goabsinc.com/free-open-source-qms-tools-for-business-explained/)
- [Setting Up QMS in GitHub/GitLab](https://openregulatory.com/quality-management-system-qms-in-github-gitlab/)
- [Meeting ISO 13485 with GitLab](https://about.gitlab.com/solutions/iso-13485/)

### IEC 62304 & Software Lifecycle
- [IEC 62304 Requirements for Medical Device Software - Tuleap](https://www.tuleap.org/software-quality/iec62304-requirements-medical-device-software-standard)
- [The ISO standards you need to know for SaMD - 2025 update](https://www.hardianhealth.com/insights/iso-standards-for-software-medical-device)
- [What You need to know about IEC 62304](https://www.securitycompass.com/blog/iec-62304-medical-software-lifecycle/)

### Configuration Management
- [Configuration management and the IEC 62304 standard](https://medicaldevicehq.com/articles/the-iec-62304-standard-and-configuration-management/)
- [Configuration management for medical devices](https://blog.johner-institute.com/iec-62304-medical-software/configuration-management/)

### SOUP & License Compliance
- [SOUP List (Software of Unknown Provenance)](https://openregulatory.com/or_template/soup-list-software-of-unknown-provenance/)
- [SOUP Software Definition and Guide](https://www.ketryx.com/blog/what-is-soup)
- [GitHub - Cloud-Officer/soup](https://github.com/Cloud-Officer/soup)
- [Understanding SOUP in Medical Devices](https://mavenprofserv.com/blog/soup-in-medical-devices/)

### Design Controls & DHF
- [RDM - Regulatory Documentation Manager](https://github.com/innolitics/rdm)
- [21 CFR Part 820 Design Controls](https://www.ecfr.gov/current/title-21/chapter-I/subchapter-H/part-820/subpart-C/section-820.30)
- [Medical Device Design Controls for ISO 13485 and FDA 21 CFR 820](https://www.cognidox.com/blog/what-is-design-control-iso-13485-fda-21-cfr-820)
- [How to Create a Design History File (DHF) for Medical Devices](https://www.ketryx.com/blog/how-to-create-a-design-history-file-dhf-for-medical-devices)

### Documentation & Requirements
- [Medical device documentation automation](https://openregulatory.com/automating-medical-device-compliance-with-qms-software/)
- [Doorstop Requirements Management](https://github.com/doorstop-dev/doorstop)
- [Open source requirements management tools](https://gist.github.com/stanislaw/aa40eb7de9f522ad482e5d239c435ff8)
- [Docs-as-Code approach to Medical OSHW](https://tetrabiodistributed.github.io/docs-as-code-for-medical-oshw/presentation.html)

### Post-Market Surveillance
- [Post-Market Surveillance of Software Medical Devices](https://www.cambridge.org/core/books/digital-health-care-outside-of-traditional-clinical-settings/postmarket-surveillance-of-software-medical-devices/3FD90E3E74E940FA2C17704658975E65)
- [Building and Sustaining Open-Source Medical Device Projects](https://pmc.ncbi.nlm.nih.gov/articles/PMC12684831/)
- [Software to Bolster the Security of Medical Devices](https://www.mddionline.com/software/software-to-bolster-the-security-of-medical-devices)

### CAPA
- [CAPA: What Is It and How To Be Compliant](https://openregulatory.com/articles/capa-corrective-and-preventive-action-iso-13485)

### Usability Engineering
- [IEC 62366-1 Usability Engineering](https://www.iso.org/standard/63179.html)
- [Design of Open-Source Medical Devices for Improved Usability](https://link.springer.com/chapter/10.1007/978-3-030-79363-0_4)
- [OpenRegulatory Usability Templates](https://openregulatory.com/document_templates/instructions-for-use)

### CI/CD & Validation
- [ISO 13485 Software Validation Process](https://www.ideagen.com/thought-leadership/blog/iso-13485-software-validation-process-everything-you-need-to-know)
- [ISO/TR 80002-2:2017 - Validation of software for medical device QMS](https://www.iso.org/standard/60044.html)
- [Managing ISO 13485 process validation](https://advisera.com/13485academy/blog/2017/09/07/using-iso-13485-to-manage-process-validation-in-the-medical-device-manufacturing-industry/)

### Container & Deployment
- [Building Healthcare Infrastructure with Docker, Kubernetes](https://dineshpsingh.medium.com/building-healthcare-infrastructure-with-docker-kubernetes-and-helm-25ffdf4861f0)
- [How to build a Medical AI/ML Application on Kubernetes](https://www.redhat.com/en/blog/how-to-build-a-medical-ai/ml-application-on-kubernetes)
- [Case Study - Decisio Health](https://www.fairwinds.com/case-studies/decisio-health)

### Labeling & IFU
- [IFU for Medical Devices, a Definitive Guide](https://instrktiv.com/en/ifu-medical-devices/)
- [Instructions for Use (IFU) - OpenRegulatory](https://openregulatory.com/document_templates/instructions-for-use)
- [Medical Device Instructions for Use: IFU Compliance](https://kaseprinting.com/a-device-labeling-managers-guide-to-medical-device-instructions-for-use-ifu-printing-compliance/)

### Educational Resources
- [OpenRegulatory Learn](https://openregulatory.com/learn)
- [Medical Device HQ - Illustrated Guide](https://medicaldevicehq.com/articles/the-illustrated-guide-to-medical-device-software-development-and-iec-62304/)
- [Johner Institute Blog](https://blog.johner-institute.com/)
