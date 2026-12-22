# Hi, I'm Donato

I build backends with Java and Spring Boot, with security and tests, and use Python for machine learning and local language models. I'm based in Monopoli (Bari), Italy, and open to developer roles and software projects, on-site, hybrid or remote.

[Portfolio](https://donatocorbacio.dev/en/) | [LinkedIn](https://www.linkedin.com/in/donato-corbacio) | [Email](mailto:dc@donatocorbacio.dev)

<p>
  <img src="assets/icons/java.svg" alt="Java" title="Java" width="40" height="40">
  <img src="assets/icons/spring.svg" alt="Spring" title="Spring" width="40" height="40">
  <img src="assets/icons/mysql.svg" alt="MySQL" title="MySQL" width="40" height="40">
  <img src="assets/icons/redis.svg" alt="Redis" title="Redis" width="40" height="40">
  <img src="assets/icons/python.svg" alt="Python" title="Python" width="40" height="40">
  <img src="assets/icons/fastapi.svg" alt="FastAPI" title="FastAPI" width="40" height="40">
  <img src="assets/icons/ts.svg" alt="TypeScript" title="TypeScript" width="40" height="40">
  <img src="assets/icons/react.svg" alt="React" title="React" width="40" height="40">
  <img src="assets/icons/nextjs.svg" alt="Next.js" title="Next.js" width="40" height="40">
  <img src="assets/icons/docker.svg" alt="Docker" title="Docker" width="40" height="40">
  <img src="assets/icons/linux.svg" alt="Linux" title="Linux" width="40" height="40">
  <img src="assets/icons/githubactions.svg" alt="GitHub Actions" title="GitHub Actions" width="40" height="40">
  <img src="assets/icons/jest.svg" alt="Jest" title="Jest" width="40" height="40">
</p>

## BCM, my main project

A web app that tracks contract renewals, notice deadlines and supplier invoices for small companies. A local language model reads each contract and quotes the clause it used, and a person confirms before anything is saved.

[Try the live demo](https://bcm.donatocorbacio.dev/en) with a fictional company, or read the [case study](https://donatocorbacio.dev/en/bcm/).

| Repository | Contents |
|---|---|
| [bcm-v2-backend](https://github.com/DonatoCorbacioDev/bcm-v2-backend) | REST API: Spring Boot, Spring Security, MySQL, Redis |
| [bcm-v2-frontend](https://github.com/DonatoCorbacioDev/bcm-v2-frontend) | Web interface: Next.js, React, TypeScript |
| [bcm-v2-ml](https://github.com/DonatoCorbacioDev/bcm-v2-ml) | Research and notebooks behind the contract reading |
| [bcm-v2-docker](https://github.com/DonatoCorbacioDev/bcm-v2-docker) | Docker Compose deployment, backups and restore tests |

## Testing and security

On every change to `main`, GitHub Actions runs these checks on BCM:

- **Tests:** JUnit 5, with integration tests on a real MySQL through Testcontainers; Jest and Playwright for the web interface; pytest for the Python service.
- **Security:** Gitleaks for leaked secrets, CodeQL and SonarCloud for code analysis, Trivy on the CycloneDX SBOM and npm audit for vulnerable dependencies.

## Other projects

- [store-sales-project](https://github.com/DonatoCorbacioDev/store-sales-project): retail sales forecasting, from raw data to an API
- [n8n-business-automation](https://github.com/DonatoCorbacioDev/n8n-business-automation): business automation with n8n and Google Gemini, including a RAG chatbot that answers from PDFs, built during the AI & Business Automation course
- [donatocorbacio-portfolio](https://github.com/DonatoCorbacioDev/donatocorbacio-portfolio): my website, in four languages

## Background

Degree in Computer Science and Software Production Technologies from the University of Bari. Before that, more than eight years as a mechatronics technician, where I learned to find the cause of a fault before replacing parts. I debug the same way.
