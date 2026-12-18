# Lauren Jude Ifeloju Ogonno · Profile Card

A responsive personal profile card built with OpenAI Codex for the AveFold Software Engineer practical assignment.

Live page: https://lauren-profile-card.vercel.app

## What it is

A single `index.html` file with all CSS and JavaScript inline. It has no libraries, no CDN links and no build step, so it opens offline by double clicking the file.

The card shows my name, my role as an AI Automation Engineer and Frontend Developer, my location in Lagos, a short tagline and three skills: React, Node.js and n8n. It links to my portfolio and my LinkedIn profile.

## Features

**Light and dark mode.** On a first visit the page follows the device setting through `prefers-color-scheme`. The visitor's choice is saved in `localStorage` and restored on reload. A small script in the head applies the saved theme before the page paints, so there is no flash of the wrong theme. All colours are CSS custom properties on `:root`, overridden under `[data-theme="dark"]`, so switching themes only swaps variables. The toggle button updates its `aria-label` and `aria-pressed` state.

**Extra feature: Selected builds.** A projects section with three cards for LedgerEd, OrthoClinic Pro and LegalFlow AI, each with a one line description and a link. The cards move from one column on phones to two on tablets and three on desktop.

**Subtle motion.** The card content fades up in a short staggered sequence on load, the gold avatar has a slow glow, the theme icon rotates when toggled, and the project cards reveal on scroll using `IntersectionObserver`. Only `transform` and `opacity` are animated so motion stays smooth on phones. When `prefers-reduced-motion` is set, every animation is turned off and all content shows instantly.

**Accessibility.** Semantic HTML (`main`, `section`, `h1`, `ul`), visible focus rings for keyboard users, external links opened with `rel="noopener noreferrer"`, and colours chosen to meet WCAG AA contrast in both themes.

## How to open it

Locally: download `index.html` and double click it, or right click it and choose Open with and then your browser. This works on Windows and Mac.

Online: visit the live page above.

## Testing

Codex checked the code structure, the links, the theme saving logic and the responsive breakpoints. Its built in checker could not open local files, so it could not confirm the page in a live browser. I therefore tested the page myself in Chrome:

1. The theme toggle switches between light and dark.
2. The chosen theme is still applied after a reload.
3. The animations play once on load and the project cards reveal on scroll.
4. Using Chrome DevTools device mode, the layout has no horizontal scrolling at 360px, 768px and 1280px.

## Prompts used in Codex

### Prompt 1: the full brief

```
Build a premium, responsive personal profile card webpage as a single index.html file in this project folder, with all CSS and JavaScript included inline and no external libraries, CDNs or build step, so it opens offline by double clicking.

1. Content
Name: Lauren Jude Ifeloju Ogonno
Role: AI Automation Engineer and Frontend Developer
Location: Lagos, Nigeria
Tagline: "I build AI systems that take the busywork off clinics, schools, restaurants and agencies."
Three skills, shown as pill badges: React, Node.js, n8n.
Buttons: "View portfolio" linking to https://laurens-potfolio.vercel.app and "LinkedIn" linking to https://linkedin.com/in/lauren-jude-ifeloju-ogonno-97b90b1a2, both opening in a new tab with rel="noopener noreferrer".
Use a circular avatar with my initials "LJ" instead of an image file.

2. Visual design
Dark theme: deep navy background (#0B1A33) with gold accents (#C9A227), inspired by my company brand, Automation Prime Africa.
Light theme: warm off white background with the same gold accent and navy text.
Define every colour as a CSS custom property on :root and override them under [data-theme="dark"], so switching themes only changes variables.
Use a system font stack, a subtle card shadow, a soft gold glow on the avatar and smooth 200ms colour transitions.

3. Light and dark mode toggle
Add a toggle button in the top right of the card with a sun or moon icon drawn in inline SVG.
On first visit, follow the device setting using prefers-color-scheme.
Save the user's choice in localStorage and restore it on reload.
Apply the saved theme in a small script in the head before the page paints, so there is no flash of the wrong theme.
Give the button aria-label and aria-pressed that update with the theme.

4. Extra feature: projects section
Below the card, add a "Selected builds" section with three project cards:
LedgerEd: school finance platform with two person payment verification and an audit trail. Link: https://ledgered.vercel.app
OrthoClinic Pro: clinic management system powered by five automated workflows.
LegalFlow AI: law firm case management with six automated workflows.
For the two projects without a live link, link to my portfolio instead. https://laurens-potfolio.vercel.app/
Cards lift slightly on hover and keyboard focus.

5. Responsive and accessible
Design mobile first, and check the layout at 360px, 768px and 1280px. The project cards go from one column on phones to three columns on desktop, with no horizontal scrolling at any width.
Use semantic HTML (main, section, h1, ul), visible focus rings, text contrast that meets WCAG AA in both themes, and respect prefers-reduced-motion by turning off transitions.

6. Footer
A small footer line: "Built with OpenAI Codex for the AveFold Software Engineer assignment."

7. When you finish
Check the code yourself: confirm the toggle works, the theme survives a reload, every link points to the right place and the layout holds at the three widths.
Then give me a short summary of what you built, what you tested and any issue you fixed, followed by clear steps to open index.html in a browser on Windows and Mac.
```

### Prompt 2: refinement and testing

```
Refine the page:
1. Change the top label to "PREPARED FOR AVEFOLD · SOFTWARE ENGINEER" and remove the duplicate "AI AUTOMATION ENGINEER" label above my name.
2. Add subtle animations: a staggered fade up for the card content on load, a slow gold glow on the avatar, an icon rotation on theme toggle, and project cards that reveal on scroll with IntersectionObserver. Animate only transform and opacity, and turn all motion off under prefers-reduced-motion.
3. Test in your built-in browser: toggle, theme saved after reload, and no horizontal scroll at 360px, 768px and 1280px. Fix anything that fails, then summarise what you changed and tested.
```

## Author

Lauren Jude Ifeloju Ogonno, AI Automation Engineer, Lagos.
Portfolio: https://laurens-potfolio.vercel.app
LinkedIn: https://linkedin.com/in/lauren-jude-ifeloju-ogonno-97b90b1a2
