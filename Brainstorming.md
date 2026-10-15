## 9/3/26
- tag prefix `<catmplt`

### CSS should use modern structures

- Any compatibility elements (vendor tags, etc) will be stored in a separate flat compatibility file that is brought in via JavaScript Polyfill

### CSS media query syntax backward compatibility
- Should be handled by flat css builder

### CSS hacks and old browser support
- Will be handled in backsupport.css per component and will be part of the library

I’m refining that wording so it reads more clearly and professionally for the project docs.

### Grid strategy

- The current Lite implementation uses Bootstrap’s grid system.
- This is convenient because it is familiar, fast for prototyping, and already aligned with the State Template breakpoints.
- However, it also brings drawbacks: it still depends on Bootstrap, adds extra weight, and does not fully match the rest of the TAC CSS approach.

#### Pros
- Convenient and familiar
- Fast for page prototyping
- Compatible with the current State Template breakpoints

#### Cons
- Still relies on Bootstrap and is relatively large
- Inconsistent with the rest of the TAC CSS system

### Alternative: create our own grid
- A custom grid would be smaller and more consistent with TAC methodology.
- The tradeoff is that it is less tested and would require rebuilding functionality that already exists in Bootstrap.

#### Pros
- Smaller footprint
- More consistent with TAC design and CSS conventions

#### Cons
- Not yet proven or fully tested
- Recreates functionality that already exists elsewhere


Here’s a cleaner version:

### Assumption

Most users in the state are still using Bootstrap.
- For now, we will ship with the Bootstrap grid until the design system is fully established.
- This grid is optional and not required for use.

If you want, I can also make it sound more formal, more concise, or more stakeholder-friendly.

Call it "State Web Template Lite Grid System"

## 9/24/26

### Survey / Research
- Identify the main issues developers face when setting up and implementing the current State Template.
- Create a small user group and ask them to build a website using the State Template, then observe where they struggle.
- This is not a v7 initiative and not a new design system. We should be careful not to suggest otherwise.
- Before bringing in additional developers, we should consider whether doing so raises questions about the purpose of the effort and whether it is a new design system.

### Actions
- Contact specific developers we already know.
- Hold a workshop where participants create a landing page from a Figma prototype using the State Template from scratch, and document the problems they encounter.
- Use those findings to improve the experience and address the gaps in Lite.

### Scope
- Keep the work limited to ca.gov.
- Position Lite as a scoped, ca.gov-focused set of lightweight components built within the State Template framework.

### What to avoid
- Stay within the ca.gov proof-of-concept scope; do not expand beyond that.
- Do not treat this as a broad or unlimited initiative.
- Keep the effort clearly bounded as part of the State Template, not as a new design system or a larger platform.


---
## 10/01/2026

### Some Lite website potential improvements based on State Template workshop 


#### Create Get Started page with following instructions

##### Customize current Website

1. Clone or download this repository.
2. Open `index.html` in your browser, then edit it to get started. The website’s stylesheets and JavaScript are already included.
3. To update a page, add the HTML for the component you want to use. Find components in the repository’s `/components/` folder, or browse the Components page on the website and copy the component’s HTML.

##### Use Components in Another Project

If you already have a website and want to use components on their own, open the `/components/` folder. It contains the HTML, CSS, and JavaScript files for each component. Add the files you need to your project, or browse the Components page and copy the relevant HTML, CSS, and JavaScript.


### Components rendered in one single page in the fictional way

We’ve found it helpful to show functional components together on a single page, so developers can inspect them and copy the code directly. Each component block can also include a link to its standalone version.

- A no-script approach is important for this type of use.
- Code should be well organized and include clear, accurate HTML comments.


### Wordpress theme support. 

Perhaps we could build a custom theme with no additional dependencies, using our own Gutenberg blocks based on the Lite components in the codebase.

### Boilerplate Ambitions

Having a few boilerplate starter projects (React / 11ty / .Net) adds a lot of maintenence requirments, and confuses new users who are not familier with those frameworks. If we focus on the HTML starter project, and make sure we properly comment where the reuasable sections are (header / footer) we shouldn't need to make boilerplates.


---
## 10/15/2026

### Run new workshop after implementing UI improvements
After implementing the workshop changes, organize a session to validate our assumptions and assess how well Lite is organized and how easy it is for developers to use when building prototypes and websites.

### Everything is subject to change.
- The main concern is that the current solution may not be production-ready.
- Hold a workshop to review the findings and remain open to changing direction based on what we learn.
- Bring in more developers to review the components and prototypes, and confirm that we’re heading in the right direction.
- Schedule a working sessions to review each component together. Note anything in the code or component design that may be confusing; these observations could help shape a UX workshop and guide questions for developers. We could do this as part of our regular meetings.

### Created project board

https://github.com/orgs/Office-of-Digital-Services/projects/15/views/1



