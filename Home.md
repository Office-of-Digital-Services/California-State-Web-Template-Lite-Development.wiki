# California State Web Template Lite  
### A minimal, modern, opinionated foundation for California government websites

Template Lite is a simplified, standards‑driven version of the California State Web Template. It focuses on **clarity**, **portability**, and **zero‑configuration adoption** for departments across the state. This wiki documents the architecture, principals, and implementation guidance for building with Template Lite.

---

## 🎯 Purpose  
Template Lite exists to provide a **lightweight, no‑script, classless, structurally enforced** foundation for statewide web consistency. It is designed for:

- Departments that need a simple, stable template  
- Developers who want predictable markup  
- Sites that must meet accessibility and branding requirements  
- Environments where JavaScript cannot be guaranteed  

This project intentionally reduces complexity to make adoption easier and breakage harder.

---

## 🧱 Core Philosophy  
Template Lite is built on a small set of strong, opinionated architectural principles:

### **No‑SCRIPT**  
Core components must function without JavaScript. Structure and CSS define behavior.

### **Classless Architecture**  
Core components do not use classes for structure or layout. Classes may appear in department content, but never inside Template Lite components.

### **Custom Tags**  
Structural components are defined using custom HTML tags (e.g., `<catmplt-header>`). This ensures clarity, portability, and predictable CSS targeting.

### **No IDs**  
IDs are prohibited in core components due to uniqueness constraints and implied JS behavior.

### **Zero Configuration**  
Components work out‑of‑the‑box. No initialization, no setup, no dependencies.

A full breakdown of these principles is available on the **Project Principals** page.

---

## 📦 What’s Included  
Template Lite provides:

- A standardized header  
- A standardized footer  
- Required branding elements  
- Structural tags for statewide consistency  
- CSS that enforces layout without classes  
- Optional enhancements that do not affect core functionality  

This is not a framework — it is a structural standard.

---

## 📚 Documentation  
Use the sidebar to explore:

- **Project Principals** — the architectural rules that define Template Lite  
- **Component Structure** — how each custom tag is organized  
- **Implementation Examples** — copy/paste markup for departments  
- **Accessibility Requirements** — built‑in compliance expectations  
- **Customization Guidance** — what departments *can* and *cannot* change  

More pages will be added as the project evolves.

---

## 🛠️ Contributing  
This project is actively developed within the Office of Digital Services. Contributions should follow the established architectural principles and maintain statewide consistency.

---

## 🔗 Clone the Wiki  
```
https://github.com/Office-of-Digital-Services/California-State-Web-Template-Lite-Development.wiki.git
```