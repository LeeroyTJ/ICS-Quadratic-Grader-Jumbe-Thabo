# ICS Quadratic Solver & Grading System

**Author:** Thabo Jumbe  
**Course:** ICT251 – JavaScript and GitHub Activity  
**Institution:** Mulungushi University  
**Year:** 2025  

---

## 📖 Overview

This project is a **single-page web application** developed as part of the ICT251 JavaScript and GitHub Activity.  
It demonstrates how to use **HTML**, **CSS**, and **JavaScript** to create an **interactive calculator** and **grading tool**.  

The app performs two main functions:
1. **Quadratic Equation Solver** – Solves quadratic equations of the form *ax² + bx + c = 0* and displays the discriminant, nature of roots, and the actual roots (real or complex).  
2. **Grading System** – Converts a numeric score (0–100) into a letter grade (A+, A, B+, B, C+, C, or D).

---

## ⚙️ Features

### Quadratic Solver
- Accepts user input for coefficients **a**, **b**, and **c**.  
- Validates inputs (e.g., ensures `a ≠ 0` and all values are numbers).  
- Calculates and displays:
  - The **discriminant (D = b² - 4ac)**
  - The **nature of roots** (real, repeated, or complex)
  - The **roots** of the equation.

### Grading System
- Accepts a numeric score between **0 and 100**.  
- Validates for missing, invalid, or out-of-range inputs.  
- Displays the corresponding **letter grade** based on this scale:

| Score Range | Grade |
|--------------|--------|
| 85–100 | A+ |
| 75–84 | A |
| 65–74 | B+ |
| 60–64 | B |
| 55–59 | C+ |
| 50–54 | C |
| 0–49 | D |

---

## 🧮 Test Cases

### Quadratic Solver Tests
| Input (a,b,c) | Expected Result |
|----------------|----------------|
| 1, -3, 2 | D=1 → Roots: x₁=2, x₂=1 |
| 1, 2, 1 | D=0 → Root: x=-1 (repeated) |
| 1, 0, 1 | D=-4 → Complex roots: 0 ± 1i |
| 0, 2, 1 | Error → "a must not be 0" |

### Grading System Tests
| Score | Expected Grade |
|--------|----------------|
| 85 | A+ |
| 84 | A |
| 75 | A |
| 74 | B+ |
| 60 | B |
| 55 | C+ |
| 50 | C |
| 49 | D |
| 0 | D |
| 101 | Error → Out of range |

---

## 🖥️ How to Run the App

1. Clone the repository:
   ```bash
   git clone https://github.com/LeeroyTJ/ICS-Quadratic-Grader-Jumbe-Thabo.git

ICS-Quadratic-Grader-Jumbe-Thabo/
│
├── index.html      # Main web app (HTML, CSS, JS in one file)
└── README.md       # Project documentation
