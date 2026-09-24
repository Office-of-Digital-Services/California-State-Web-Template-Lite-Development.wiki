## 9/3/26
- tag prefix `<catmplt`

## CSS should use modern structures

- Any compatibility elements (vendor tags, etc) will be stored in a separate flat compatibility file that is brought in via JavaScript Polyfill

## CSS media query syntax backward compatibility
- Should be handled by flat css builder

## CSS hacks and old browser support
- Will be handled in backsupport.css per component and will be part of the library

I’m refining that wording so it reads more clearly and professionally for the project docs.

## Grid strategy

- The current Lite implementation uses Bootstrap’s grid system.
- This is convenient because it is familiar, fast for prototyping, and already aligned with the State Template breakpoints.
- However, it also brings drawbacks: it still depends on Bootstrap, adds extra weight, and does not fully match the rest of the TAC CSS approach.

### Pros
- Convenient and familiar
- Fast for page prototyping
- Compatible with the current State Template breakpoints

### Cons
- Still relies on Bootstrap and is relatively large
- Inconsistent with the rest of the TAC CSS system

### Alternative: create our own grid
- A custom grid would be smaller and more consistent with TAC methodology.
- The tradeoff is that it is less tested and would require rebuilding functionality that already exists in Bootstrap.

### Pros
- Smaller footprint
- More consistent with TAC design and CSS conventions

### Cons
- Not yet proven or fully tested
- Recreates functionality that already exists elsewhere


Here’s a cleaner version:

## Assumption

Most users in the state are still using Bootstrap.
- For now, we will ship with the Bootstrap grid until the design system is fully established.
- This grid is optional and not required for use.

If you want, I can also make it sound more formal, more concise, or more stakeholder-friendly.

Call it "State Web Template Lite Grid System"

## 9/24/26

We need Survey/Research
- What are the issues for developers to run and implement current state template?
- Create user group and ask them to start website using state template and observe their struggles.
- We are not building v7 or design system.
- Should we bring in other devs without rising questions what it this for is this new design system?

Actions:
- Contact specific devs you know
- Workshop (developing a landing page from Figma prototype from scratch using state template). Document their struggles
- Use lessons and try to fix them and address them in Lite

Ca.gov scope only
- Make Lite is Scoped for ca.gov to use Lite components

What we should be avoiding?
- Stay within ca.gov proof of concept, do not make it sky is the limit
- This is no more than State Template (this is the limit)






