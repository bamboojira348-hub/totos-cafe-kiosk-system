# ☕ Toto's Cafe Kiosk Ordering System

A self-service kiosk and counter-sync ordering system designed to streamline beverage ordering, minimize manual order errors, support PromptPay/Cash checkout, and integrate a LINE LIFF membership loyalty flow for Toto's Cafe.

---

## 📋 Project Overview & Scope
Developed as part of the **System Analysis and Design (SA)** course, this project covers the end-to-end software planning, requirements analysis, system modeling, UI prototyping, and functional test case design lifecycle.

### Key Functional Requirements
- **Menu Browsing & Customization:** Categorized menu with size selection, sweetness levels (`0, 25, 50, 100`), milk options, and add-on toppings.
- **Cart & Real-Time Pricing:** Quantity adjustments, itemized breakdown, member point discount deduction, and automatic 7% VAT calculation.
- **Payment Processing:** Dynamic **PromptPay QR** payment (with POS staff verification) and **Cash** payment at the counter using sequential queue numbers.
- **Membership & Loyalty (LINE LIFF):** Member registration via QR code, phone-number lookup at checkout to earn/redeem points, and Guest Checkout support.

---

## 🛠️ My Role & Contributions
My primary focus was on **Requirements Analysis, Behavioral Modeling, Risk/Edge-Case Assessment, and Quality Assurance**:

- **Requirements & SRS Documentation:** Authored the System Requirements Specification (SRS) and structured functional/non-functional boundaries to align business needs with system workflows.
- **Use Case Modeling (`UC01–UC06`):** Designed the Use Case Diagram and wrote detailed **Use Case Descriptions** covering *Place Counter Order, Place Order, Select Payment Method, Manage Membership, Pay with Cash,* and *Pay via PromptPay* (including main, alternative, and exception flows).
- **Functional Test Case Design (`9 Test Cases`):** Designed and executed positive, negative, and boundary test cases across 3 core modules:
  you can see in (https://docs.google.com/spreadsheets/d/1W7qGbvHbDKoSN23q665ZBcDtlWQ7NolqUIQ4MpVDH_o/edit?usp=sharing)
  - **Membership (`TC_PNT_001–003`):** Valid, invalid, and empty phone-number validation and point balance updates.
  - **Order & Cart (`TC_ORD_001–003`):** Adding items with modifiers, removing items with price recalculation, and queue generation.
  - **Payment (`TC_PAY_001–003`):** Exact cash payment, cash with change calculation, and PromptPay QR verification.
- **Risk & Edge-Case Assessment:** Identified operational and technical failure scenarios (e.g., Cloud Firestore offline handling during `awaiting_approval`, PDPA phone-number masking on public kiosk screens, and cash-vs-kiosk user confusion).
- **UI/UX Wireframing & Project Planning:** Collaborated on touch-friendly kiosk wireframes in **Figma** and tracked team milestones using a **Gantt Chart**.

---

## 🔗 Project Artifacts & Diagrams
- **Figma Prototype / Wireframes:** [คลิกดู UI designs บน Figma](https://www.figma.com/design/WLp4B7xR5slnrHmc9Wm38r/%E0%B8%81%E0%B8%B2%E0%B9%81%E0%B8%9F%E0%B8%99%E0%B8%81%E0%B8%82%E0%B8%B8%E0%B8%99%E0%B8%97%E0%B8%AD%E0%B8%87?node-id=0-1&t=Tb1DqWsmPnL66l7n-1)
- **Behavioral & Requirements Artifacts (My Focus):**
  - Use Case Diagram & Use Case Descriptions (`UC01–UC06`)
  - Functional Test Cases (`TC_PNT`, `TC_ORD`, `TC_PAY`)
  - Risk Assessment & Gantt Chart
- **Team System & Data Modeling Artifacts:**
  - Entity-Relationship Diagram (ERD)
  - Class Diagram
  - Data Flow Diagram (DFD Level 0) & Sequence / Activity Diagrams

---

## 🧰 Tools Used
- **QA & Documentation:** Google Sheets / Microsoft Excel (Test Case Design), Microsoft Word (SRS Report)
- **UI/UX & Modeling:** Figma, Draw.io, Mermaid.live
- **Planning & Collaboration:** Google Sheets (Gantt Chart), GitHub
