# Dev Notes — AI Prompts & Reflection

## Prompts and AI outputs

### Prompt 1
Prompt:
"Create an accessible contact form with First Name, Last Name, Email, Password, Confirm Password. Use required, type, pattern, minlength. Provide per-field error messages and redirect to thankyou.html."

AI Output (summary):
Provided HTML form markup with labels, inputs, required attributes, pattern for names, minlength for password, and a JS snippet to validate and redirect.

Decision: Modified — I adjusted the name pattern to include international characters and added aria-describedby attributes and visually-hidden helper text.

---

### Prompt 2
Prompt:
"Write a minimal JavaScript snippet that shows per-field validation messages, focuses the first invalid field, and checks that confirm password matches password." 

AI Output (summary):
Returned an event listener for form submit that used checkValidity() and updated error spans; included logic for matching passwords.

Decision: Accepted with small edits — improved message wording and made aria-invalid toggling explicit.

---

### Prompt 3
Prompt:
"Add small CSS utilities for .visually-hidden and .field-error to styles.css for accessibility and error display." 

AI Output (summary):
Suggested CSS rules for visually-hidden (screen-reader only) and field-error styling.

Decision: Accepted as-is and added to `styles.css`.

---

## 150-word reflection

AI assistance helped speed up the repetitive parts of building this static site. I used AI to scaffold an accessible form and generate a clear, concise JavaScript validator. That saved time because it produced a correct structure and common validation cases that I then tailored to my project. AI made small mistakes: the first suggestions assumed a simple ASCII-only name pattern and missed aria attributes on error spans; I fixed those by adding unicode ranges and aria-describedby/aria-invalid toggles. I balanced AI help by treating its output as a draft: I reviewed for accessibility, added descriptive alt text for images, and ensured the redirect and form action matched the static site workflow. Overall, AI boosted productivity for boilerplate and logic patterns, but human review was required to ensure accessibility, clarity of messages, and alignment with the assignment requirements.
