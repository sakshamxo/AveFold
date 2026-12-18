# AveFold Software Engineer take-home assignment

I built a responsive profile card for **Saksham Soni, Full-Stack Engineer**. Visitors can explore my experience with React, Node.js, and TypeScript, switch between light and dark themes, and copy my email address.

## Run locally

Double-click [index.html](./index.html) to open it in a browser. The page uses plain HTML, CSS, and JavaScript in one file. It runs offline without a build step, package installation, or local server.

## Assignment brief

AveFold asked candidates to build a personal profile card within 48 hours of receiving the brief. The card had to show a name, professional role, and three technical skills, support light and dark modes, work on desktop and mobile, and include one additional functional feature.

I chose **Copy email** so visitors can use the address even if they don't have a default mail app configured. I used OpenAI Codex to generate the initial page, add features, and refine the implementation as the assignment required.

## Implementation decisions

- **Theme selection.** A script in the document head applies the saved theme before the first paint. Until the visitor makes a choice, the page follows changes to the system theme. The toggle still works when the browser blocks local storage.
- **Clipboard support.** The copy button tries the Clipboard API, then a temporary text field and `document.execCommand('copy')`. If both fail, the page selects the address and shows the keyboard shortcut for manual copying.
- **Stable layout.** Invisible copies of the possible messages reserve enough space for the longest wrapped skill detail and copy feedback at the current screen width. This keeps the card and its controls in place as messages change.
- **Interaction and accessibility.** Native buttons support keyboard and touch input. Skill buttons expose their expanded state, and live regions announce details and copy feedback. The landscape uses CSS transforms for motion. Card tilt runs only with a fine pointer that supports hover, and the page respects reduced-motion preferences.

## Manual test checklist

| What to try | Expected result |
| --- | --- |
| Open the page at 360px and 1440px widths. Expand skills and copy the address. | The card stays centered, text wraps without horizontal scrolling, and the controls stay in place. |
| With no saved preference, change the system theme. Then press **T** or use the theme button and reload. | The page follows the system until a manual choice is made. The choice persists when storage is available. |
| Use **Tab** to reach a skill, press **Enter**, choose another skill, then press **Escape**. Repeat by tapping a skill twice on mobile. | Focus is visible. Only one detail opens at a time. Escape or a second tap closes it. |
| Select **Copy email** twice and paste into a text editor. | The pasted address matches the displayed email. “Copied!” clears two seconds after the last successful copy. |
| Try copying in a browser that blocks both automatic copy methods. | The address is selected. The Ctrl+C or Cmd+C hint clears after four seconds. |
| Enable reduced motion and reload. | The landscape, tilt, and button animations stop. Theme, skill, and copy controls still work. |
