# Cybersecurity Projects

A collection of small applications and written security studies covering password hygiene, security governance, endpoint hardening, application security, and network security concepts.

The repository is organized as an educational portfolio. Each project folder contains its own source files, supporting material, or report.

## Repository contents

### 1. Password Strength Checker

A browser-based password evaluation interface built with HTML, CSS, and JavaScript.

**Current functionality**
- Checks password length and character-class requirements.
- Displays a checklist and a simple strength indicator.
- Includes a password-generation control.
- Supports show/hide password, clipboard copy, and a dark-mode toggle.

**Implementation note:** the current generator uses JavaScript's `Math.random()`. It is a demonstration feature and must not be treated as a cryptographically secure password generator.

[Open the project](./Password%20Checker/)

### 2. Security Governance and Hardening

A set of written security studies covering:

- Application security assessment.
- Data security governance and compliance concepts.
- Endpoint security hardening.
- Network security architecture and SIEM concepts.

These are educational reports and design/assessment exercises. They should not be interpreted as evidence of an independent enterprise audit or production deployment.

[Open the documentation](./Security-Governance-and-Hardening/)

## Repository structure

```text
CyberSecurity_Projects/
├── Password Checker/
│   ├── Assets/
│   ├── index.html
│   ├── script.js
│   ├── style.css
│   └── README.md
├── Security-Governance-and-Hardening/
│   ├── Application_Security_Assessment.pdf
│   ├── Data_Security_Governance_and_Compliance_Report.pdf
│   ├── Endpoint_Security_Hardening_Report.pdf
│   ├── Network_Security_Architecture_and_SIEM_Implementation.pdf
│   └── README.md
├── LICENSE
└── README.md
```

## Run the Password Strength Checker

No build step or package installation is required.

1. Clone the repository:

   ```bash
   git clone https://github.com/LousyCake/CyberSecurity_Projects.git
   cd CyberSecurity_Projects
   ```

2. Open `Password Checker/index.html` in a modern browser.

3. Enter a sample password to view the checklist and strength indicator. Do not enter a real password used for any account.

## Scope and responsible use

The reports and application are provided for learning and demonstration. They do not replace a professional security assessment, formal compliance review, or production-grade password-management solution.

## License

See [LICENSE](./LICENSE) for the repository license.
