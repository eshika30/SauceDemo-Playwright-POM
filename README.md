# SauceDemo Playwright Automation Framework

## Project Overview

This project automates web application test scenarios on SauceDemo using **Playwright with JavaScript** and the **Page Object Model (POM)** design pattern.

The framework separates test scripts, page actions, page objects, and reusable methods to improve maintainability and reusability.

## Technologies Used

- JavaScript
- Playwright
- Node.js
- Visual Studio Code
- Git and GitHub

## Project Structure

```text
PracticeFormPOM/
│
├── .github/
│   └── workflows/
│       └── playwright.yml
│
├── tests/
│   ├── baselibrary/
│   ├── commonmethods/
│   ├── pageaction/
│   ├── pageobject/
│   └── TestScript/
│
├── .gitignore
├── package.json
├── package-lock.json
└── playwright.config.js
```

## Framework Design

The framework follows the Page Object Model approach:

- **Base Library:** Contains reusable browser-related methods.
- **Page Object:** Stores web element locators.
- **Page Action:** Contains methods to interact with web elements.
- **Test Scripts:** Execute test scenarios using page action methods.
- **Common Methods:** Provides reusable utility methods.

## Test Scenarios

- SauceDemo login workflow.
- Adding products to the shopping cart.
- Shopping cart navigation.
- Checkout process.
- Entering checkout information.

## Installation and Setup

1. Clone the repository:
git clone https://github.com/eshika30/SauceDemo-Playwright-POM.git

2. Navigate to the project directory:
cd SauceDemo-Playwright-POM

3. Install dependencies:
npm install

4. Install Playwright browsers:
npx playwright install

## Execute Tests

Run all Playwright tests:
npx playwright test

Run tests in headed mode:
npx playwright test --headed


View the HTML report:
npx playwright show-report


## Author

**Eshika Raut**

GitHub: https://github.com/eshika30

---

*This project is part of my continuous learning journey in Software Testing and Test Automation.*# SauceDemo Playwright Automation Framework

## Project Overview

This project automates web application test scenarios on SauceDemo using **Playwright with JavaScript** and the **Page Object Model (POM)** design pattern.

The framework separates test scripts, page actions, page objects, and reusable methods to improve maintainability and reusability.

## Technologies Used

- JavaScript
- Playwright
- Node.js
- Visual Studio Code
- Git and GitHub

## Project Structure

```text
PracticeFormPOM/
│
├── .github/
│   └── workflows/
│       └── playwright.yml
│
├── tests/
│   ├── baselibrary/
│   ├── commonmethods/
│   ├── pageaction/
│   ├── pageobject/
│   └── TestScript/
│
├── .gitignore
├── package.json
├── package-lock.json
├── playwright.config.js
└── README.md
```

## Framework Design

The framework follows the Page Object Model approach:

- **Base Library:** Contains reusable browser-related methods.
- **Page Object:** Stores web element locators.
- **Page Action:** Contains methods to interact with web elements.
- **Test Scripts:** Execute test scenarios using page action methods.
- **Common Methods:** Provides reusable utility methods.

## Test Scenarios

- SauceDemo login workflow.
- Adding products to the shopping cart.
- Shopping cart navigation.
- Checkout process.
- Entering checkout information.
- Order confirmation verification (if implemented).

## Installation and Setup

**1. Clone the repository**

```bash
git clone https://github.com/eshika30/SauceDemo-Playwright-POM.git
```

**2. Navigate to the project directory**

```bash
cd SauceDemo-Playwright-POM
```

**3. Install dependencies**

```bash
npm install
```

**4. Install Playwright browsers**

```bash
npx playwright install
```

## Execute Tests

**Run all Playwright tests**

```bash
npx playwright test
```

**Run tests in headed mode**

```bash
npx playwright test --headed
```

**View the HTML report**

```bash
npx playwright show-report
```

## Author

**Eshika Raut**

GitHub: https://github.com/eshika30

---

*This project is part of my continuous learning journey in Software Testing and Test Automation.*
