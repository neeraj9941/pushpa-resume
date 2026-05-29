# 🔍 Project Findings & Research

## 1️⃣ Profile Summary: C.E. Pushpalatha

- **Name**: C.E. Pushpalatha
- **Gender**: Female
- **Date of Birth**: 30.03.1991
- **Marital Status**: Married
- **Native**: Chennai
- **Contact Number**: +91 9677146783
- **Email**: pushpaprem1403@gmail.com
- **Notice Period**: Immediate Joinee
- **Total Experience**: 13 Years and 1 Month
- **Domain Focus**: PowerBuilder 11 & Appeon, Sybase 9.0, Oracle, Flutter & AI Augment
- **Education**:
  - B.Tech (Information Technology) - MIT Campus, Anna University, Chennai (2009-2013)
  - H.S.C - R.K.M Saradha Vidyalaya, Chennai
  - S.S.L.C - R.K.M Saradha Vidyalaya, Chennai

### Professional Timeline
- **Oct 2013 - Dec 2018 (5 Yrs, 2 Mos)**: Eco-tech Software Pvt. Ltd., Chennai (Software Programmer Analyst)
- **Dec 2018 - May 2023 (4 Yrs, 2 Mos)**: Customer Analytics India Pvt Ltd (Project Lead)
- **May 2023 - Nov 2023 (6 Mos)**: Gavs Technologies Pvt Ltd (Project Lead)
- **Nov 2023 - Till Now (1 Yr, 7 Mos approx, total overlaps/calculations make it 4 Yrs 1 Mo with Gavs & Ashley combined)**: Ashley Furniture India Pvt Ltd (Project Lead)

### Project Details
1. **STAGE & PROMAN (ERP for Textiles and Garment Enterprises) [Eco-tech]**:
   - Integrated solutions (STAGE, PROMAN) for Garment & Export Oriented Companies.
   - Streamlining Production planning, Purchase, Resource tracking, Financials, Order Booking, Cost, Payroll, Inventory, Retail Sales, and MIS.
   - Specific Module Work: Order Booking, Security, Address.
2. **Transportation Management System (TRANSCOM) [Customer Analytics]**:
   - For Ashley Furniture Industry (one of the largest US transportation groups).
   - Track pickup/drop locations of drivers, tractors, trailers on a trip basis (Fleet Management).
   - Calculate driver pay based on miles/time. Weekly Tuesday driver pay summary export to Ultipro.
3. **Transportation Management System [Gavs & Ashley Furniture]**:
   - Mobile app using Flutter & AI Augment (Copilot, ChatGPT) to track driver GPS and in-group chat.
   - Track & Trace, image capture, WhatsApp-like and Instagram-like video recording, published to Google Play Store and Apple App Store.

### Skills & Core Competencies
- **Languages**: PowerBuilder 11, Appeon, Flutter (Dart), PL/SQL.
- **Databases**: Sybase 9.0, Oracle, SQL Server.
- **Tools / Technologies**: AI Augment, Copilot, ChatGPT, Ultipro integration, Git, App Store/Play Store Publishing.
- **Processes / Roles**: Technical Specs, Datawindow expert, Stored Procedures/Triggers, Stored functions, Unit Testing, Team Leadership, Requirements Analysis, Bug Fixing, Team Lead.

---

## 2️⃣ Design & Print Constraints (Research findings)

### A. Print CSS Best Practices
1. **Paging Controls**:
   - `@page` rule determines paper dimensions and margins.
   - Use standard A4 or Letter sizes:
     ```css
     @page {
       size: A4;
       margin: 15mm 20mm 15mm 20mm;
     }
     ```
2. **Page Breaks**:
   - Avoid orphan headings: `h1, h2, h3 { page-break-after: avoid; break-after: avoid; }`.
   - Prevent mid-section breaks: `section, article, .project-card, .experience-card { page-break-inside: avoid; break-inside: avoid; }`.
3. **Color & Typography**:
   - High contrast dark text on pure white background is essential for printing.
   - Colored backgrounds or headers must use CSS `print-color-adjust: exact; -webkit-print-color-adjust: exact;` to preserve subtle accents, but high-contrast monochrome is the fallback.
   - Linear layouts are more reliable than multi-column grids when text flows dynamically. A split 2-column sidebar layout looks great on screen, but must stack beautifully in print or remain rigid if carefully sized.
4. **Interactive Element Hiding**:
   - Hide the theme toggle, download PDF button, and other interactive elements using `@media print { .no-print { display: none !important; } }`.

---

## 3️⃣ Reference Architecture
We will use a modern, fully responsive, glassmorphic layout for screen display, which transforms into an elegant, high-contrast, perfectly-structured 2-column grid or single-column standard for print, with meticulous page-break tuning to ensure it fits perfectly across exactly 2 or 3 pages without awkward splits.
Given the 13 years of extensive experience, a **2-page resume** is the ideal target for printing. We will style it so that page breaks are clean, predictable, and aesthetic.
