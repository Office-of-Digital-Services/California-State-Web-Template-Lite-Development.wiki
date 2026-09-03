# Browser Compatibility Strategy (Backsupport.JS)

State Template Lite is designed to be **modern-first**: clean HTML, nested CSS, minimal JavaScript, and no compatibility baggage in the core files.  
Older browsers are supported through a **single optional compatibility loader**, which activates only when needed.

This page documents how compatibility is detected, how backsupport assets are organized, and how the system ensures predictable behavior even when implementers deploy CSS/JS in unconventional ways.

---

## 🎯 Goals

- Ship **modern, standards‑aligned HTML/CSS** as the default.
- Keep the **core template free of compatibility hacks**.
- Provide **one optional snippet** that detects browser gaps.
- Load **one unified compatibility bundle** (`backsupport.js`) when needed.
- Allow each component to ship **adjacent compatibility files** without complicating the main codebase.
- Ensure compatibility overrides work **regardless of how implementers deploy CSS/JS** (inline, minified, concatenated, etc.).

---

## 🧩 Architecture Overview

### 1. **Modern Core**
The base template uses:

- Modern HTML semantics  
- Native `<details>` / `<summary>`  
- Nested CSS  
- No JavaScript required for core functionality  
- No vendor prefixes or legacy selectors  

This keeps the template lightweight, maintainable, and future‑proof.

---

### 2. **Single Compatibility Check Snippet**

Implementers include **one optional line of code** in their HTML:

```html
<script src="/js/backsupport.js" defer></script>
```

But this script only loads **after** a minimal compatibility check:

```js
// @ts-check
(function () {
  if (!CSS.supports("selector(&)")) {
    const script = document.createElement("script");
    script.src = "/js/backsupport.js";
    document.head.appendChild(script);
  }
})();
```

#### Why `selector(&)`?
Nested CSS is a reliable “canary” for modern browser engines.  
If nesting fails, the browser is old enough that **other features may also be missing**, so we load the entire compatibility bundle rather than trying to detect individual issues.

---

### 3. **Backsupport.JS: Unified Compatibility Loader**

Once triggered, `backsupport.js`:

1. Loads a **flattened CSS bundle** (pre‑generated from all nested CSS).
2. Loads **all component-level compatibility CSS files**.
3. Loads **all component-level compatibility JS files**.
4. Applies supplemental polyfills and patches.

This avoids the complexity of per‑browser targeting.  
If *any* compatibility issue is detected, we load *everything* needed for older browsers.

---

## 📁 Component-Level Compatibility Files

Each component folder contains:

### **Base Files**
- `catmplt-header.css`  
- `catmplt-header.html`  
- `catmplt-header.js` *(rare)*

### **Compatibility Files**
- `catmplt-header.backsupport.css`  
  - Vendor prefixes  
  - Legacy selectors  
  - Safari 13.1 fixes  
  - Flattened nested rules  
- `catmplt-header.backsupport.js`  
  - Polyfills (e.g., `<summary name="…">` selector support)  
  - Behavioral patches for older engines  

These files are **never loaded by default**.  
They are only injected by `backsupport.js` when compatibility mode is activated.

---

## 🧱 Deployment Assumptions

We cannot assume:

- Implementers keep CSS in external files  
- Implementers avoid minification  
- Implementers avoid inline `<style>` blocks  
- Implementers preserve directory structure  

Therefore:

### ✔️ Compatibility files must work **late in the DOM**  
They override existing CSS/JS regardless of how the implementer bundled their assets.

### ✔️ No reliance on replacing or modifying original CSS files  
Backsupport assets are **additive**, not destructive.

### ✔️ All compatibility CSS loads **after** user CSS  
Ensures predictable override behavior.

---

## 🛠️ First Release Behavior

The initial version of `backsupport.js` will:

1. Detect lack of nested CSS.
2. Load a **single flattened CSS bundle** containing:
   - Flattened versions of all template CSS
   - All `.backsupport.css` files
3. Load all `.backsupport.js` files.
4. Apply polyfills and patches.

This ensures broad compatibility without requiring per‑browser logic.

---

## 🔮 Future Enhancements (Optional)

- More granular feature detection (e.g., `:has()`, `@layer`, `scroll-timeline`)
- Conditional loading of specific compatibility modules
- Automated generation of `.backsupport.css` via build tooling
- Optional console reporting for debugging compatibility mode

---

## 📌 Summary

State Template Lite achieves browser compatibility through a **simple, predictable, modern-first strategy**:

- Ship modern code.
- Detect compatibility gaps with one tiny snippet.
- Load one unified compatibility bundle.
- Allow each component to publish its own compatibility files.
- Ensure overrides work regardless of how implementers deploy their CSS/JS.

This keeps the template clean for modern browsers while still supporting older environments when necessary.