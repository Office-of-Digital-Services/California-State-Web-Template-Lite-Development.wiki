# Project Principals  
*(Template Lite — Opinionated Architecture)*

## 🧱 1. No‑SCRIPT  
Core components must function without JavaScript. Structure, semantics, and CSS define all required behavior. JavaScript may be used only for optional enhancements and must never be required for template compliance.

---

## 🏷️ 2. Classless  
Core components must not rely on classes for structure, layout, or behavior. Classes introduce complexity, override chains, and inconsistent naming across departments.  
Classes may be used inside department content, but **never inside Template Lite components**.

---

## 🧩 3. Custom Tags for Core Components  
Template Lite defines structure using custom HTML tags (e.g., `<cagov-header>`, `<cagov-branding>`, `<cagov-nav>`).  
Custom tags provide:

- Clear, semantic structure  
- Zero reliance on classes  
- Predictable CSS targeting  
- Portability across all departments  
- A single, authoritative component contract  

Custom tags are required for all one‑per‑page components.

---

## 🚫 4. No IDs in Core Components  
IDs are prohibited in core components due to uniqueness constraints, portability issues, and implied JavaScript behavior.  
Components must be reusable, copy/paste‑safe, and free of global naming collisions.

---

## 🧼 5. Structure Over Styling  
HTML structure defines the component. CSS is layered on top of predictable, enforced markup.  
Departments may style content, but **may not alter the structural tags** of Template Lite components.

---

## 📦 6. Zero Configuration  
Core components must work out‑of‑the‑box with no configuration, no initialization, and no dependency loading.  
Departments should not need to “set up” the template — they should simply include the required tags.

---

## 🔒 7. Immutable Core  
Departments may not modify, rename, or restructure core components.  
Template Lite components are standardized statewide and must remain consistent across all implementations.

---

## 🧭 8. Predictable CSS Targeting  
CSS selectors must be simple, stable, and structural:

```css
cagov-header { … }
cagov-header > cagov-branding { … }
cagov-header > cagov-nav { … }
```

No BEM.  
No utility classes.  
No override chains.

---

## 🧱 9. One‑Per‑Page Components  
Certain components (header, footer, site branding) are unique and must appear exactly once per page.  
Custom tags enforce this constraint naturally.

---

## 🧪 10. Testable by Structure  
Compliance should be verifiable by inspecting the DOM structure alone.  
If the required tags exist in the correct order, the component is valid.

---

## 📄 11. Copy/Paste Friendly  
Departments must be able to copy/paste core components without breaking them.  
No IDs, no classes, no JS hooks, no configuration — just structural tags.

---

## 🧘 12. Minimal Surface Area  
Template Lite avoids exposing configuration, options, or API surfaces.  
The fewer moving parts, the fewer ways departments can accidentally break the template.

---

## 🏛️ 13. Statewide Consistency  
All departments share the same structural markup.  
Visual differences may exist, but structural differences must not.

---

## 🧭 14. Opinionated by Design  
Template Lite intentionally restricts flexibility in order to guarantee:

- Accessibility  
- Consistency  
- Maintainability  
- Predictability  
- Simplicity  

This is not a framework — it is a standard.