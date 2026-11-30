# Password Strength Checker

A lightweight browser-based interface that evaluates a password against a set of basic composition rules and provides immediate visual feedback.

## Features

- Checks for a minimum length of eight characters.
- Checks for uppercase and lowercase letters.
- Checks for at least one digit.
- Checks for at least one special character.
- Displays a checklist and a simple strength label.
- Provides show/hide password and clipboard-copy controls.
- Includes a password-generation control.
- Supports a dark-mode toggle.

## Technology

- HTML5
- CSS3
- Vanilla JavaScript
- Browser Clipboard API

## Project structure

```text
Password Checker/
├── Assets/
│   ├── 1.png
│   ├── 2.png
│   ├── 3.png
│   ├── 4.png
│   ├── 5.png
│   ├── 6.png
│   └── 7.png
├── index.html
├── script.js
├── style.css
└── README.md
```

## Run locally

1. Clone the parent repository:

   ```bash
   git clone https://github.com/LousyCake/CyberSecurity_Projects.git
   cd CyberSecurity_Projects
   ```

2. Open `Password Checker/index.html` in a modern browser.

No package manager or build process is required.

## Evaluation logic

The interface checks five conditions:

| Rule | Condition |
|---|---|
| Length | At least 8 characters |
| Uppercase | At least one A–Z character |
| Lowercase | At least one a–z character |
| Number | At least one digit |
| Special character | At least one non-alphanumeric character |

The application counts the conditions met and maps that count to a simple Weak, Medium, or Strong label. This is a basic educational heuristic, not a password-auditing standard or a reliable measure of entropy.

## Important security limitations

- The current password generator uses `Math.random()`, which is not a cryptographically secure random number generator. Do not use generated values for real accounts.
- The strength label is based only on the five visible rules. It does not check breached-password databases, common-password dictionaries, or password entropy.
- Passwords are processed in the browser by this page; nevertheless, use sample values only when demonstrating the project.
- Clipboard access depends on browser permissions and secure-context restrictions.

## Screenshots and design notes

The `Assets/` directory contains diagrams and interface screenshots:

![Password evaluation flow](./Assets/1.png)

![Password generator logic](./Assets/3.png)

![Strong password example](./Assets/7.png)

![Weak password example](./Assets/6.png)

## License

See the parent repository's [LICENSE](../LICENSE) file.
