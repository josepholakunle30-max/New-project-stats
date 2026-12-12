
# GitHub Profile README Automation

This project demonstrates the automation of GitHub profile statistics using **GitHub Actions** and **GitHub Stats Extended**. It is designed to improve professional portfolio management through automated statistics generation, secure authentication, workflow scheduling and repository visualisation.

## Table of Contents

- [Project Overview](#project-overview)
- [Network Topology](#network-topology)
- [Tools and Technologies](#tools-and-technologies)
- [Configuration Steps](#configuration-steps)
- [Results and Findings](#results-and-findings)
- [Challenges and Solutions](#challenges-and-solutions)
- [Author](#author)

## Project Overview

The purpose of this project is to develop an automated workflow that improves the presentation, security and maintenance of my GitHub professional portfolio.

This project demonstrates the practical application of IT automation, cybersecurity principles, risk management and configuration management.

### Project Objectives

- Automate GitHub profile statistics updates.
- Display programming language statistics.
- Showcase pinned GitHub repositories.
- Develop practical knowledge of GitHub Actions.
- Understand Continuous Integration and Continuous Deployment (CI/CD).
- Implement secure authentication and access control.
- Reduce manual repository maintenance.
- Apply cybersecurity and Governance, Risk and Compliance (GRC) principles.
- Build a professional IT and cybersecurity portfolio.

### GitHub Statistics

![GitHub Stats](./profile/stats.svg)

![Top Languages](./profile/top-langs.svg)

![Pinned Repository](./profile/pin-stats-organization-github-readme-stats.svg)

## Network Topology

This project uses a **cloud-based automation architecture** rather than a traditional physical network topology.

### Architecture Components

- **GitHub Repository:** Stores documentation, workflow configurations and generated statistics.
- **GitHub Actions Runner:** Executes automated tasks within an Ubuntu Linux environment.
- **GitHub API:** Retrieves user and repository information.
- **GitHub Stats Extended:** Processes data and generates statistics cards.
- **GitHub Token:** Provides authentication and authorised repository access.
- **Profile Directory:** Stores generated SVG files.

### Logical Architecture

```text
GitHub Profile Repository
          |
          v
GitHub Actions Workflow
          |
          v
Ubuntu Linux Runner
          |
          v
GitHub API Authentication
          |
          v
GitHub Stats Extended
          |
          v
Generated SVG Cards
          |
          v
Git Commit and Push
          |
          v
Updated Profile README
```

Physical routers, switches, IP addresses, subnet masks and VLAN configurations are not applicable to this cloud-based automation project.

## Tools and Technologies

| Tool / Technology | Purpose |
| --- | --- |
| GitHub | Repository hosting and portfolio management |
| GitHub Actions | Workflow automation |
| GitHub Stats Extended | Statistics generation |
| Git | Version control |
| YAML | Workflow configuration |
| Markdown | Technical documentation |
| Ubuntu Linux | Workflow execution environment |
| GitHub API | Data retrieval |
| SVG | Statistics card visualisation |
| Cron | Automated task scheduling |
| GitHub Secrets | Secure credential management |
| Personal Access Token (PAT) | Optional additional authentication |

## Configuration Steps

1. **Prepare the GitHub Profile Repository**

   Create a public GitHub repository with the same name as the GitHub username.

   Repository name:

   `josepholakunle30-max`

2. **Create the Workflow Directory**

   Create the following directory within the repository:

   `.github/workflows/`

   Create a workflow configuration file named:

   `update-readme.yml`

3. **Configure the GitHub Actions Workflow**

   Add the following YAML configuration to `.github/workflows/update-readme.yml`:

   ```yaml
   name: Update README cards

   on:
     schedule:
       - cron: "0 0 * * *"
     workflow_dispatch:

   jobs:
     build:
       runs-on: ubuntu-latest

       permissions:
         contents: write

       steps:
         - uses: actions/checkout@v6

         - name: Generate stats card
           uses: stats-organization/github-readme-stats-action@v2
           with:
             card: stats
             options: username=${{ github.repository_owner }}&show_icons=true
             path: profile/stats.svg
             token: ${{ secrets.GITHUB_TOKEN }}
             fail_on_error: true

         - name: Generate top languages card
           uses: stats-organization/github-readme-stats-action@v2
           with:
             card: top-langs
             options: username=${{ github.repository_owner }}&layout=compact&langs_count=6
             path: profile/top-langs.svg
             token: ${{ secrets.GITHUB_TOKEN }}
             fail_on_error: true

         - name: Generate pin card
           uses: stats-organization/github-readme-stats-action@v2
           with:
             card: pin
             options: username=stats-organization&repo=github-readme-stats
             path: profile/pin-stats-organization-github-readme-stats.svg
             token: ${{ secrets.GITHUB_TOKEN }}
             fail_on_error: true

         - name: Commit cards
           run: |
             git config user.name "github-actions[bot]"
             git config user.email "41898282+github-actions[bot]@users.noreply.github.com"
             git add profile/*.svg
             if git diff --cached --quiet; then
               echo "No changes to commit"
               exit 0
             fi
             git commit -m "Update README cards"
             git push
   ```

4. **Configure Automated Scheduling**

   Configure the following Cron expression:

   `0 0 * * *`

   This schedules the workflow to run daily at midnight UTC.

   The `workflow_dispatch` configuration enables manual workflow execution.

5. **Configure Authentication and Permissions**

   Use the built-in `GITHUB_TOKEN` for secure authentication.

   Configure the workflow with the required repository write permissions:

   ```yaml
   permissions:
     contents: write
   ```

   Apply the following security principles:

   - Principle of Least Privilege (PoLP).
   - Secure credential management.
   - Protection of sensitive information.
   - Repository access control.
   - Third-party dependency monitoring.

6. **Generate GitHub Statistics Cards**

   Configure the workflow to generate the following files:

   - `profile/stats.svg`
   - `profile/top-langs.svg`
   - `profile/pin-stats-organization-github-readme-stats.svg`

   The pinned repository currently references an external example repository and can be replaced with a personal project.

7. **Embed Statistics Cards in the README**

   Add the following Markdown configuration to `README.md`:

   ```markdown
   ![GitHub Stats](./profile/stats.svg)

   ![Top Languages](./profile/top-langs.svg)

   ![Pinned Repository](./profile/pin-stats-organization-github-readme-stats.svg)
   ```

8. **Configure Automated Git Commits**

   Configure Git to stage, commit and push updated statistics files.

   ```bash
   git add profile/*.svg
   git commit -m "Update README cards"
   git push
   ```

   The workflow checks for changes before creating a commit.

9. **Test and Validate the Workflow**

   - Navigate to the GitHub repository.
   - Open the Actions tab.
   - Select Update README cards.
   - Click Run workflow.
   - Review workflow execution logs.
   - Confirm that SVG files have been generated.
   - Verify that the statistics cards display correctly.
   - Confirm that generated files are automatically committed.

10. **Monitor and Troubleshoot**

    Review workflow outputs and error classifications:

    - `path` - Generated SVG file location.
    - `error_type` - Error classification.
    - `error_message` - Error description.
    - `error_secondary_message` - Additional troubleshooting information.
    - `fail_on_error` - Explicit workflow failure reporting.

## Results and Findings

### Expected Project Results

- Automated daily GitHub profile statistics updates.
- Dynamic programming language statistics.
- Automated repository visualisation.
- Reduced manual README maintenance.
- Improved professional portfolio presentation.
- Automated version control.
- Secure token-based authentication.
- Improved workflow monitoring and error reporting.

### Technical Learning Outcomes

- GitHub Actions workflow configuration.
- CI/CD fundamentals.
- YAML configuration management.
- Markdown technical documentation.
- Git version control.
- API-based data retrieval.
- Linux-based automation.
- Authentication and access management.
- Workflow monitoring and troubleshooting.
- Cloud-based automation architecture.

### Cybersecurity and GRC Considerations

| Security Domain | Application in the Project |
| --- | --- |
| Identity and Access Management (IAM) | Token-based authentication |
| Principle of Least Privilege (PoLP) | Restricted workflow permissions |
| Risk Management | Identification of automation risks |
| Third-Party Risk Management | Review of external GitHub Actions |
| Change Management | Automated and traceable Git commits |
| Configuration Management | Version-controlled YAML configurations |
| Security Monitoring | Workflow logs and error reporting |
| Credential Management | Protection of authentication tokens |
| Governance | Defined workflow permissions and controls |
| Audit and Compliance | Traceable repository activity and documentation |

### Project Validation Status

The workflow has been documented and prepared for deployment. Successful workflow execution, SVG generation and automated updates remain subject to testing and validation through GitHub Actions.

## Challenges and Solutions

Several potential technical, operational and security challenges were identified during the configuration review. The following solutions were incorporated into the workflow design or recommended for deployment.

### 1. GitHub Authentication and Access Permissions

- **Challenge:** The automated workflow requires permission to access repository information and commit generated files.
- **Solution:** Configure `GITHUB_TOKEN` and enable `contents: write` permissions.
- **Expected Outcome:** Authenticated repository access and automated file updates.

### 2. Automated Workflow Scheduling

- **Challenge:** Manually updating GitHub statistics is time-consuming and inefficient.
- **Solution:** Configure Cron scheduling and enable `workflow_dispatch` for manual execution.
- **Expected Outcome:** Consistent and automated profile maintenance.

### 3. Statistics Cards Not Displaying

- **Challenge:** Statistics cards may not display if SVG files have not been generated or file paths are incorrect.
- **Solution:** Configure the correct output paths and ensure they match the image references in `README.md`.
- **Expected Outcome:** Statistics cards display correctly after successful workflow execution.

### 4. GitHub API Rate Limits

- **Challenge:** GitHub API rate limits may interrupt statistics generation.
- **Solution:** Use authenticated API requests, avoid unnecessary workflow executions and enable `fail_on_error: true`.
- **Expected Outcome:** Improved reliability and error visibility.

### 5. Unnecessary Git Commits

- **Challenge:** Automated workflows may attempt to commit files when no changes have occurred.
- **Solution:** Use `git diff --cached --quiet` to check for changes before creating a commit.
- **Expected Outcome:** Cleaner repository history and improved workflow efficiency.

### 6. Credential and Secrets Management

- **Challenge:** Exposing authentication tokens could introduce security vulnerabilities.
- **Solution:** Use GitHub Secrets, avoid hardcoded credentials and apply the Principle of Least Privilege.
- **Expected Outcome:** Reduced risk of credential exposure and unauthorised access.

### 7. Third-Party Dependency Risks

- **Challenge:** External GitHub Actions may introduce software supply chain security risks.
- **Solution:** Review third-party dependencies, monitor security updates and consider pinning actions to trusted commit SHAs.
- **Expected Outcome:** Improved software supply chain security and third-party risk management.

### Risk Assessment Summary

| Identified Risk | Potential Impact | Recommended Mitigation |
| --- | --- | --- |
| Credential exposure | High | Secure secrets management |
| Excessive permissions | High | Principle of Least Privilege |
| Third-party dependency compromise | High | Dependency reviews and SHA pinning |
| API rate limits | Medium | Authenticated requests and scheduling |
| Workflow execution failure | Medium | Error reporting and monitoring |
| Incorrect file paths | Low | Configuration validation |
| Unnecessary commits | Low | Git change detection |

The impact ratings are preliminary qualitative assessments, not the results of a formal security audit.

### Lessons Learned

- The importance of secure authentication and access management.
- The benefits of automation in IT operations.
- The importance of workflow monitoring and troubleshooting.
- The role of risk assessment in software development.
- The application of cybersecurity and GRC principles to cloud-based automation.
- The importance of technical documentation and change management.
- The need for continuous improvement and security monitoring.

## Author

### Fadahunsi Joseph

**Aspiring Governance, Risk and Compliance (GRC) Analyst | Cybersecurity | Networking | Business Analysis | IT**

I am an aspiring IT and cybersecurity professional based in Paris, France, with a strong interest in Governance, Risk and Compliance, Networking, Risk Management and Business Analysis.

I am developing my technical and analytical skills through professional training, independent learning and practical hands-on projects.

### Personal Information

- **Name:** Fadahunsi Joseph
- **Location:** Paris, France
- **Education and Training:** Amdari, United Kingdom / Self-taught
- **Field:** Networking, IT, Cybersecurity and GRC

### Skills I Am Developing

- Governance, Risk and Compliance (GRC)
- Risk Management and Assessment
- Business Analysis
- Cybersecurity Fundamentals
- Cisco Networking
- IP Addressing and Subnetting
- Network Security
- IT Infrastructure
- Identity and Access Management
- Technical Documentation
- GitHub and Workflow Automation

### Tools I Use

- Cisco Packet Tracer
- Wireshark
- Microsoft Windows
- Microsoft Excel
- GitHub
- GitHub Actions
- Git

### Career Goals

- Become a Governance, Risk and Compliance Analyst.
- Obtain Cisco Certified Network Associate (CCNA) certification.
- Develop practical cybersecurity and networking expertise.
- Build a professional portfolio of IT, cybersecurity and GRC projects.
- Strengthen my risk management and business analysis capabilities.
- Continuously develop my technical and professional skills.

### Hobbies and Interests

- Football
- Building home labs
- Networking and cybersecurity
- Exploring new technologies
- Continuous learning and professional development

### Connect With Me

[![Email](https://img.shields.io/badge/Email-D14836?style=for-the-badge&logo=gmail&logoColor=white)](mailto:Josepholakunle30@gmail.com)

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0077B5?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/fadahunsi-joseph-724721145)

[![GitHub](https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/josepholakunle30-max)

- **Email:** [Josepholakunle30@gmail.com](mailto:Josepholakunle30@gmail.com)
- **LinkedIn:** [Fadahunsi Joseph](https://www.linkedin.com/in/fadahunsi-joseph-724721145)
- **GitHub:** [josepholakunle30-max](https://github.com/josepholakunle30-max)

---

**Thank you for visiting my GitHub portfolio.**

I am passionate about continuous learning, professional development and building practical solutions in IT, Networking, Cybersecurity and Governance, Risk and Compliance.

*Building knowledge. Managing risk. Securing technology.*
