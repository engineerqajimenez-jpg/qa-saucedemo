# 🧪 QA Portfolio — Sauce Demo

Manual testing project on [Sauce Demo](https://www.saucedemo.com), an e-commerce web application designed for software testing practice.

---

## 👤 Author
**Jose Jimenez**  
QA Engineer  
📅 May 2026

---

## 🎯 Project Goal
Validate the main functionalities of Sauce Demo applying manual QA techniques: test case design, execution, bug reporting and evidence documentation.

---

## 🗂️ Repository Structure

qa-saucedemo/
├── README.md
├── test-plan/
│   └── plan-de-pruebas.md        ← scope, environment and criteria
├── test-cases/
│   ├── TC-login.md               ← 6 test cases
│   └── TC-carrito-checkout.md    ← 8 test cases
├── bug-reports/
│   └── bug-reports.md            ← bugs found with evidence
└── evidence/
└── (screenshots per case)

---

## 📋 Modules Tested
| Module | Test Cases | Result |
|---|---|---|
| Login | 6 | ✅ |
| Cart | 4 | ✅ |
| Checkout | 4 | ✅ |
| **Total** | **14** | |

---

## 🐛 Bugs Found
| ID | Title | Severity | Status |
|---|---|---|---|
| BUG-001 | Wrong images in catalog with `problem_user` | Medium | 🔴 Open |
| BUG-002 | Add to Cart button doesn't work with `problem_user` | High | 🔴 Open |

---

## 🛠️ Tools
- **Browser:** Google Chrome
- **Documentation:** Markdown / VS Code
- **Version Control:** Git / GitHub
- **Screenshots:** Windows Snipping Tool

---

## 📚 Testing Types Applied
- ✅ Manual functional testing
- ✅ Happy Path testing
- ✅ Negative testing (empty fields, invalid credentials)
- ✅ Edge case testing
- ✅ Exploratory testing

---

## 🚀 How to Review This Project
1. Start with [`test-plan/plan-de-pruebas.md`](./test-plan/plan-de-pruebas.md) to understand the scope
2. Review the test cases in the [`test-cases/`](./test-cases/) folder
3. Check the documented bugs in [`bug-reports/bug-reports.md`](./bug-reports/bug-reports.md)
4. Visual evidence is in the [`evidence/`](./evidence/) folder

---

## 📈 What I Learned
- Test plan and test case design with professional format
- Bug identification and documentation with reproducible steps
- Difference between severity and priority in defect reporting
- Organizing a QA project on GitHub as a portfolio
