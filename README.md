# 🎭 Playwright ERP Stocks POM Framework

![Playwright](https://img.shields.io/badge/Playwright-Automation-green?logo=playwright)
![TypeScript](https://img.shields.io/badge/TypeScript-Language-blue?logo=typescript)
![Node.js](https://img.shields.io/badge/Node.js-Runtime-brightgreen?logo=nodedotjs)
![Allure](https://img.shields.io/badge/Allure-Reports-orange)

A data-driven test automation framework for an **ERP Stocks** module, built with **Playwright and TypeScript** using the **Page Object Model (POM)** design pattern.

## ✨ Features
- 📄 Page Object Model for clean, reusable code
- 📊 Data-driven testing using Excel and JSON files
- 🧪 Single data and multiple data test scenarios
- 🧩 Custom fixtures and utility helpers
- 📈 Playwright HTML report and Allure report
- 🤖 GitHub Actions workflow file included

## 🛠️ Tech Stack
| Tool | Purpose |
|------|---------|
| Playwright | Browser automation |
| TypeScript | Programming language |
| Node.js | Runtime |
| Allure Report | Test reporting |
| GitHub Actions | CI workflow |

## 📁 Project Structure

    ERP_Stocks
    ├── Pages/               Page Object classes
    ├── tests/               Test specs (single data, Excel, JSON)
    ├── TestData/            Excel and JSON test data
    ├── fixtures/            Custom Playwright fixtures
    ├── Utils/               Helper utilities
    ├── .github/workflows/   CI workflow
    ├── playwright.config.ts
    ├── tsconfig.json
    └── package.json

## ▶️ How to Run
1. Clone the repo: `git clone https://github.com/Venkatachandu10/Playwright-ERP-Stocks-POM.git`
2. Install packages: `npm install`
3. Install browsers: `npx playwright install`
4. Run tests: `npx playwright test`
5. Open report: `npx playwright show-report`

## 🧪 Test Scenarios
- 📌 SingleData.spec.ts: one data set
- 📊 MultipleDataUsingExcel.spec.ts: data from Excel
- 🗂️ MultipleDataUsingJson.spec.ts: data from JSON

## 👨‍💻 Author
**Venkata Chandu**
🔗 [GitHub](https://github.com/Venkatachandu10)

---
📌 Based on a training project.
