# Maknon Developers Guidelines

## 1. Odoo Coding Standards
- Follow the [Odoo Official Coding Guidelines](https://www.odoo.com/documentation/18.0/contributing/development/coding_guidelines.html).  
- Always include **company_id** to support **multi-company** environments.  
- Use **_()** for translations to support **multi-language** environments.  

---

## 2. Write Clean & Readable Code
- Use clear and meaningful variable names (avoid abbreviations or unclear names).  
- Follow Odoo field naming conventions:  
  - **_id** → Many2one  
  - **_ids** → One2many / Many2many  
- Ensure **Class, Function, Model, and View** names are descriptive and meaningful.  
- Add comments where necessary, especially for complex logic or design decisions.  

---

## 3. Modularization & Inheritance
- Use inheritance wisely:  
  - **_inherit** → to extend existing models/views.  
  - **_inherits** → to inherit properties from another model.  
- Break down code into smaller, reusable modules to ensure scalability and maintainability.  

---

## 4. Database Queries Optimization
- Avoid unnecessary queries and iterating over records one by one.  
- Use domain filters in **search** instead of filtering in Python loops.  
- Leverage ORM methods like **search, read, filtered, mapped** for batch operations.  

---

## 5. Business Logic in Models
- Keep business logic inside **.py files** rather than **.xml files**.  
- Maintain separation of concerns between business logic and data presentation.  

---

## 6. Version Control
- Use **Git** for version control.  
- Ensure commits are:  
  - Small and focused on a single task/feature.  
  - Accompanied by clear commit messages explaining *what* and *why*.  

---

## 7. Testing & Debugging
- Test code locally before pushing to **staging** or **production**.  
- Minimize the use of **print** statements and prefer using **_logger** for better traceability.  
- Make sure log messages have a clear **level**: `info`, `warning`, `error`.

---

## 8. XML Guidelines
- Use **XPath** smartly to modify views instead of full template overrides.  
- Keep XML changes minimal to avoid conflicts with other modules.  
- Maintain consistent **indentation** (spaces, not tabs).  
- Use **descriptive IDs** in XML (avoid generic names like `view_1` or `action_2`).  

---

## 9. Avoid Hardcoding
- Do not hardcode values (IDs, VAT rates, fiscal year dates, etc.).  
- Use **ir.config_parameter** or module settings whenever possible.  

---

## 10. Performance Optimization
- Avoid recursive methods or loops over large datasets.  
- Use **@api.depends** and **@api.constrains** only when necessary.  
- Ensure **computed fields** have properly defined dependencies to avoid redundant recalculations.  

---

## 11. Collaboration & Documentation
- Encourage **code reviews** to share knowledge and ensure quality.  
- Maintain proper **technical documentation** for custom modules.  
- Follow consistent coding styles across the team for better collaboration.  

---

## 12. Deployment Rules
- Do not deploy directly to **production**.  
- Follow the deployment flow: **Local → Staging → Review → Production**.  

---

## 13. Dependencies Management
- Add any new libraries to **requirements.txt**.  
- Avoid running `pip install` directly on the server.  

---

