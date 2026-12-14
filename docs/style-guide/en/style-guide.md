# ITERON Style Guide

**Version:** 0.1 (draft for review)
**Language:** English. Portuguese (Brazil) version, which is the source text: [`../pt-BR/guia-de-estilo.md`](../pt-BR/guia-de-estilo.md)
**Design tokens:** [`../tokens.json`](../tokens.json)

---

## 0. About this guide

### 0.1 Purpose
This guide defines how ITERON presents itself to the public: website, social media, presentations, documents and any other channel. The goal is that any team member can produce consistent, readable and accessible material without relying on a designer.

### 0.2 How to read it
- Rules use **MUST** (required), **SHOULD** (recommended) and **MAY** (optional).
- Each interface rule comes from an HCI (Human-Computer Interaction) principle, cited in brackets. For example, **[N4]** is Nielsen's heuristic 4. Section 1 lists the abbreviations.
- Colors, sizes and spacing live in `tokens.json`. If the two differ, `tokens.json` wins.
- Values marked **(proposed)** are suggestions the team has not validated yet. Section 6.3 lists open items.

### 0.3 Basis of this draft
This draft uses the four official logo files, the texts published on the project's LinkedIn page (identical to Instagram), and contrast ratios calculated with the WCAG 2.2 formula. The images in the posts were not available. The visual identity was inferred from the logos and the team should confirm it.

### 0.4 Language policy
Portuguese (Brazil) is the source language. This English version is a full translation adapted to read naturally, not word for word. When the two versions disagree, fix both in the same change.

---

## 1. Foundations

### 1.1 Purpose, audience and personality

**Purpose:** to explore, develop and contribute to the future of Brazilian aerospace technology. The project is building a hydrogen-propelled rocket with bypass cooling and vertical propulsive landing, and shares experiment data with partner institutions.

**Priority audiences** (confirm in section 6.3):
1. Students and prospective members.
2. Universities and partner institutions.
3. Sponsors and supporters.
4. Press and the scientific community.

**Brand personality** (confirm):

| Trait | Means | Does not mean |
|---|---|---|
| Rigorous | Correct technical information, with sources | Dense text full of jargon |
| Ambitious | A vision of the future, journey language | Promises without evidence |
| Approachable | Explain before abbreviating | Talking down to the reader |
| Collaborative | Credit partners and people | Impersonal text |

### 1.2 HCI principles adopted

Every visual, writing and interaction decision must be justifiable by at least one of these principles.

#### Nielsen's 10 heuristics

| ID | Heuristic | ITERON rule | How to check |
|---|---|---|---|
| N1 | Visibility of system status | Every submission, loading and booking shows its current state (sending, sent, pending confirmation, error). | Walk each flow and confirm feedback within 1 s. |
| N2 | Match between system and the real world | Use the audience's words. Explain "bypass" and "propulsive landing" at first mention. Use the date format of the language. | Text review by someone outside engineering. |
| N3 | User control and freedom | Every modal and menu closes with `Esc`. Animations can be paused. The language can be switched on any page. | Keyboard test. |
| N4 | Consistency and standards | A component has one look and one behavior. Same terms on every channel (section 3). | Review against this guide. |
| N5 | Error prevention | Fields with the right type and mask, constraints visible before typing, confirmation before sending a booking. | Test with invalid input. |
| N6 | Recognition rather than recall | Labels always visible. Never use the placeholder as the label. Same navigation on every page. | Visual inspection. |
| N7 | Flexibility and efficiency of use | Native keyboard shortcuts, a "Skip to content" link, forms that support autofill. | Keyboard and autofill test. |
| N8 | Aesthetic and minimalist design | One primary action per screen. No decoration that competes with content. | 5-second test (section 6.2). |
| N9 | Help users recognize, diagnose and recover from errors | Error messages say what happened and how to fix it, in plain language, next to the field. | Trigger each error. |
| N10 | Help and documentation | A short FAQ and a visible contact. Guidance where the question arises, not only on separate pages. | User testing. |

#### Norman's principles
- **Affordance and signifier:** what is clickable looks clickable (a button with shape and label, an underlined link).
- **Feedback:** every action gets a visible, audible or textual response.
- **Constraints:** block the wrong path instead of warning afterward.
- **Mapping:** control position matches effect (for example, "Next" on the right, "Back" on the left).
- **Conceptual model:** visitors must understand, without a manual, that they are requesting a time slot and that the team will confirm it.

#### Laws and perception
- **Gestalt (proximity, similarity, continuity, figure and ground):** related items sit close together and share a style. The space between groups is larger than the space within them.
- **Fitts's law:** touch targets at least 44 × 44 px, with 8 px between them. Primary actions sit in areas that are easy to reach with a thumb on mobile.
- **Hick's law:** at most 5 to 7 items in the main menu. Break long tasks into steps.
- **Miller's law and cognitive load:** short text blocks, lists of up to 7 items, one idea per paragraph.
- **Aesthetic-usability effect:** a coherent look builds trust. It does not replace clarity.
- **Visual hierarchy:** size, weight and contrast signal reading order. One dominant element per screen.

#### Accessibility (WCAG 2.2, level AA as the minimum)
Organized as Perceivable, Operable, Understandable and Robust:
- **Perceivable:** text contrast of at least 4.5:1 (3:1 for large text, 24 px or larger, or 19 px bold). Interface components and graphics at least 3:1. Text alternatives for images. Captions and transcripts for video and audio. Information never conveyed by color alone.
- **Operable:** everything works by keyboard. Focus is always visible. No content flashes more than 3 times per second. Automatic motion longer than 5 s needs a pause control. Touch targets at least 44 px (WCAG 2.2 requires 24 px, and we adopt 44 px as the internal standard).
- **Understandable:** page language declared (`lang`). Clear labels and errors. Predictable behavior. The language changes only when the person chooses.
- **Robust:** semantic HTML, ARIA only when native HTML does not solve the problem, compatible with screen readers.

#### Inclusion and language
- The website and materials exist in Portuguese (Brazil) and English. No important content exists in only one language without a notice.
- Do not assume technical knowledge, a fast connection or a large screen.
- Respect system preferences: light or dark theme, reduced motion, font size.

---

## 2. Visual identity

### 2.1 Logo

**The symbol** is a stylized rocket under an arc that suggests an orbit or trajectory, with a smaller tip below. It conveys direction, ascent and the idea of "Iter" (journey). The **wordmark** "ITERON" is set in uppercase, bold italic.

**Available files** (in the repository root; they should be moved to `assets/brand/`):

| File | Content | When to use |
|---|---|---|
| `Logo_Transparencia.png` | Symbol + wordmark, yellow, transparent background | Default on dark backgrounds |
| `LogoPreta_1.png` | Symbol + wordmark, black, transparent background | Default on light backgrounds and one-color printing |
| `Logo_SomenteArte.png` | Symbol only, yellow, transparent background | Avatar, icon, favicon, watermark |
| `Logo.png` | Symbol + wordmark, yellow, opaque black background | When the black background must come with the logo, such as a square avatar |

**Rules**
1. **MUST** use yellow `#D4CD31` on dark backgrounds and black on light backgrounds. Yellow on white has a contrast of 1.67:1 and fails.
2. **MUST** keep the **clear space**: the free area around the logo equals the height of the wordmark letters (about 10% of the full logo height) **(proposed)**.
3. **Minimum size (proposed):** full logo 96 px wide on screen and 25 mm in print. Symbol only 24 px on screen and 8 mm in print. Below that, use the symbol alone.
4. **MUST NOT** stretch, rotate, recolor, add shadows, outlines or glows, or retype the wordmark in another font.
5. **MUST NOT** place the logo over photos without controlling contrast. Apply a dark overlay (at least 60% opacity) or use a plain area.
6. **Circular avatar:** the symbol fills almost the whole file width, so a circular crop cuts the arc. Use the symbol with at least 15% inner margin.

**Vector versions (SVG)** are in `assets/brand/svg/`, generated by tracing the official PNGs (99.65% area overlap with the originals). Each exists in yellow, black and white, and the viewBox is cropped tight, with no clear space (apply rule 2 in the layout):

| File | Content |
|---|---|
| `iteron-logo-{yellow,black,white}.svg` | Symbol + wordmark |
| `iteron-symbol-{yellow,black,white}.svg` | Symbol only |
| `iteron-logo-horizontal-{yellow,black,white}.svg` | Symbol on the left, wordmark on the right (**proposal**: the wordmark is 30% of the symbol height, with a 20% gap) |

The SVGs come from automatic tracing and **do not replace the designer's source file**. If a vector original exists (AI, CDR, PDF), it takes precedence.

### 2.2 Color

The brand has a single official color: the yellow-green **`#D4CD31`**, measured from the logo files. The rest of the palette is neutral so the yellow stands out.

**Proportion rule (proposed):** dark or light neutrals cover about 90% of the area. Yellow covers at most 10% and is reserved for what matters: the primary action, highlights, focus and the logo.

#### Dark theme (default)

| Token | Hex | Use | Contrast |
|---|---|---|---|
| `bg` | `#0B0B0C` | Page background | – |
| `surface` | `#18181B` | Cards, sections | – |
| `surface-raised` | `#222226` | Menus, modals | – |
| `border-subtle` | `#2E2E34` | **Decorative** dividers | 1.46:1. Never the only indicator of a boundary |
| `border-control` | `#6B6B64` | Field borders and secondary buttons | 3.67:1 on `bg` |
| `text` | `#F5F5F0` | Main text | 17.99:1 on `bg`, 16.20:1 on `surface` |
| `text-secondary` | `#B8B8B0` | Supporting text | 9.86:1 on `bg`, 8.88:1 on `surface` |
| `text-muted` | `#8E8E86` | Captions, metadata | 5.96:1 on `bg`, 5.37:1 on `surface` |
| `brand` | `#D4CD31` | Brand, primary action, focus, links | 11.78:1 on `bg`, 10.61:1 on `surface` |
| `on-brand` | `#0B0B0C` | Text on a yellow fill | 11.78:1 |
| `error` | `#FF7B7B` | Error | 7.84:1 on `bg`, 7.06:1 on `surface` |
| `success` | `#4ADE80` | Success | 11.29:1 on `bg`, 10.17:1 on `surface` |
| `info` | `#6CB6FF` | Information | 9.16:1 on `bg`, 8.24:1 on `surface` |

#### Light theme

| Token | Hex | Use | Contrast |
|---|---|---|---|
| `bg` | `#FFFFFF` | Page background | – |
| `surface` | `#F5F5F0` | Cards, sections | – |
| `border-control` | `#767670` | Field borders | 4.57:1 on `bg` |
| `text` | `#111111` | Main text | 18.88:1 |
| `text-secondary` | `#4A4A44` | Supporting text | 8.92:1 |
| `text-muted` | `#5C5C55` | Captions | 6.74:1 |
| `brand-text` | `#5F5B00` | Links and text highlights (darkened yellow) | 7.04:1 on white, 6.44:1 on `surface` |
| `brand-fill` | `#D4CD31` | **Fill** (button), never text | Black text on it: 11.78:1 |
| `error` | `#B42318` | Error | 6.57:1 |
| `success` | `#067647` | Success | 5.69:1 |
| `info` | `#1D5FB4` | Information | 6.27:1 |

**Usage rules**
1. **MUST** use only the contrast pairs listed above for text. Any other combination must be measured first (see 6.2).
2. **MUST NOT** use `#D4CD31` as text on a light background. Use `brand-text`.
3. **MUST** accompany every state color (error, success, warning) with an icon and text. Color alone is not enough **[WCAG 1.4.1]**.
4. In the light theme, yellow-filled buttons **MUST** have a 2 px black border, because yellow against white is only 1.67:1 and the button's edge must be perceivable.
5. The site **SHOULD** follow the system preference (`prefers-color-scheme`). With no preference, it uses the dark theme. People can toggle, and the choice is saved.
6. **Chart colors:** not defined. A palette of 5 to 6 colors distinguishable by people with color blindness is needed, plus a pattern or direct label (6.3).

### 2.3 Typography

The pair combines the technical character of the logo with readability for long text.

| Role | Family | Weights | Why |
|---|---|---|---|
| Headings, numbers, highlights | **Space Grotesk** | 500, 700 | Geometric with technical details. Matches the rigidity of the symbol without the weight of the wordmark. |
| Body text, interface | **Inter** | 400, 500, 700 | Designed for screens, highly legible at small sizes, full support for Portuguese and English. |

Both have open licenses (SIL OFL). Fallback: `system-ui, -apple-system, "Segoe UI", Roboto, sans-serif`. Code and technical data MAY use the system monospace font (`ui-monospace`), without downloading a third family.

**The logo wordmark is not a font in this guide.** It appears only as an image. No text may be set to imitate the wordmark.

**Italic:** the logo is slanted, but Space Grotesk has no italic. **MUST NOT** use synthetic italic (a slant forced by the browser). Visual motion comes from diagonal lines and trajectory curves, never from artificially slanted text.

**Type scale** (16 px base, ratio 1.25; values in `tokens.json`)

| Style | Size | Weight | Line height | Font |
|---|---|---|---|---|
| Display | 48 to 64 px (fluid) | 700 | 1.1 | Space Grotesk |
| H1 | 40 px | 700 | 1.15 | Space Grotesk |
| H2 | 32 px | 700 | 1.2 | Space Grotesk |
| H3 | 24 px | 500 | 1.3 | Space Grotesk |
| H4 | 20 px | 500 | 1.4 | Space Grotesk |
| Body | 16 px | 400 | 1.6 | Inter |
| Large body | 18 px | 400 | 1.6 | Inter |
| Caption | 14 px | 400 | 1.5 | Inter |

**Rules**
1. **MUST** use a minimum body size of 16 px. No informational text below 14 px.
2. **MUST** use `rem` units to respect the user's font setting. The layout must work with text enlarged to 200% **[WCAG 1.4.4]**.
3. **MUST** limit line length to 60 to 75 characters and align left. Avoid justified text.
4. **MUST NOT** set whole paragraphs in uppercase. Uppercase only for short labels.
5. Headings follow a logical order (H1, H2, H3) without skipping levels, with a single H1 per page **[N4, WCAG 1.3.1]**.
6. Fonts are **self-hosted** (for example, the Fontsource package) with `font-display: swap`. This avoids third-party requests and slow loading.

### 2.4 Grid, spacing and responsiveness

- **Base unit:** 4 px. Scale: 4, 8, 12, 16, 24, 32, 48, 64, 96, 128.
- **Breakpoints:** 480, 768, 1024, 1280 px. Design for mobile first.
- **Container:** maximum width 1200 px, with side margins of 16 px (mobile), 32 px (tablet) and 48 px (desktop).
- **Grid:** 4 columns on mobile, 8 on tablet, 12 on desktop.
- **Proximity (Gestalt):** the space between groups must be at least double the space within a group.
- **Reflow:** no content requires horizontal scrolling down to 320 px width **[WCAG 1.4.10]**.

### 2.5 Shape and elevation

The symbol is made of sharp edges and fine curves. The interface follows that:
- **Border radius:** 2 px (default), 4 px (cards and buttons), 8 px (modals). Avoid fully rounded shapes, except avatars.
- **Elevation:** in the dark theme, separate layers by surface color, not by shadow.
- **Trajectory lines** (thin yellow curves) MAY be a background graphic element. They are always decorative (`aria-hidden`) and never sit behind text without guaranteed contrast.

### 2.6 Icons
- 2 px stroke style, square corners, no fill, to match the logo.
- Sizes: 16, 20, 24 px. A 44 px touch area even for small icons.
- An icon that conveys meaning **MUST** have a text label or `aria-label`. A decorative icon **MUST** have `aria-hidden="true"`.

### 2.7 Images and video
- **Style:** real photos of the team, tests and components, in natural or workshop light. Avoid generic stock rocket images that are not the project.
- **Alt text:** describes the content and purpose, up to 125 characters. Decorative images use `alt=""`.
- **Text over images:** only over an area with an overlay that guarantees 4.5:1.
- **Video:** captions required, no autoplay with sound, accessible controls.
- **People:** publish photos only with permission. Always credit the author when there is one.
- **Weight:** WebP or AVIF on the site, in responsive sizes.

### 2.8 Motion
- **Purpose:** motion signals state and helps people understand changes. It is not decoration. The only suggested "brand" animation is drawing a trajectory (the arc) in highlight sections.
- **Durations:** 150 ms (micro-interactions), 250 ms (transitions), 400 ms (section entrances). Smooth ease-out.
- **`prefers-reduced-motion`:** **MUST** disable or reduce any animation that is not essential.
- **No** parallax by default, no flashing content, no auto-advancing carousels.

---

## 3. Voice and content

### 3.1 Tone of voice
Inspiring without exaggeration, technical without being obscure. It speaks in the first person plural ("our journey", "we are building"), in the tone of the current posts, and uses short sentences.

| Instead of | Write |
|---|---|
| "Revolutionary, unprecedented technology" | "A hydrogen-propelled rocket with vertical propulsive landing" |
| "Bypass cooling system" (no context) | "The bypass system routes part of the propellant to cool the engine" |
| "Big news coming soon!" | "Next test: [date]. See what we will measure." |

### 3.2 Writing rules
1. **Name spelling:** **ITERON**, uppercase, in all text. "ITERON Project" on first mention. The LinkedIn page header reads "Iteron Organization"; standardize it **(proposed)**.
2. **Language variant:** US English in this guide and on the site. In Portuguese, Brazilian spelling ("hidrogênio", not "hidrogénio"). One of the current posts uses European Portuguese spelling and should be corrected.
3. **Technical terms:** explain in one sentence at first mention. Example: "vertical propulsive landing: the rocket uses its own engine to land upright".
4. **Acronyms:** spell out the first time, followed by the acronym in parentheses.
5. **Verifiable claims:** phrases like "first in Brazil" **MUST** have a source or be revised. Readers distrust unsupported superlatives **[trust]**.
6. **Dates and numbers:** `March 12, 2026` in English and `12 de março de 2026` in Portuguese. SI units with a space (`10 km`, `20 °C`).
7. **Links:** link text describes the destination ("View partnerships"), never "click here".
8. **Buttons:** short verbs ("Book a meeting", "Send message").
9. **Error messages:** what happened and how to fix it. Do not blame the person. Example: "Enter a valid email, like name@example.com."
10. **Emojis:** at most 2 per post, not at the start of the text and not replacing words. Screen readers read out the emoji name. The ones in use today (🚀, 💛) are accepted, at the end.
11. **Hashtags:** 3 to 5, at the end, in CamelCase (`#AerospaceEngineering`) so screen readers read them correctly.
12. **Inclusive language:** prefer neutral terms ("the team", "team members") when clarity is not lost.

### 3.3 Languages
- **Portuguese is the source language.** English is translated to sound natural, not literal. This guide's Portuguese version complements this section.
- On the site, both versions share the same URL structure (`/pt/...` and `/en/...`).
- In posts, identify the language with text ("PT" and "EN"), not flags. Flags represent countries, not languages.

---

## 4. Website components and patterns

### 4.1 Structure and navigation
- **Main menu (max. 6 items):** The Project, Team, Partnerships, News, Events, Contact.
- Same position and order on every page **[N4]**.
- The current page is indicated visually and with `aria-current="page"`.
- **Language switcher** in the header, written in its own language ("Português", "English") and with `lang` on the link. Never redirect automatically after the choice. The first visit MAY suggest a language from the browser, without forcing it.
- A **"Skip to content"** link as the first focusable element.
- Footer with social links, contact, privacy policy and language.

### 4.2 Buttons and links

| Type | Appearance (dark theme) | Use |
|---|---|---|
| Primary | `#D4CD31` fill, `#0B0B0C` text, weight 700 | One main action per screen |
| Secondary | `border-control` border, `text` color | Complementary actions |
| Tertiary | `brand` text, underlined | Light actions, navigation |
| Inline link | `brand` color (`brand-text` on light) **and** underline | Always distinguishable without relying on color |

- Minimum height 44 px, horizontal padding 24 px.
- States: default, hover, focus (2 px `brand` ring, 2 px offset, `#111111` on light), active, disabled, loading. Disabled keeps the text readable and explains why when possible.
- The loading state shows text ("Sending…"), not only an icon **[N1]**.

### 4.3 Forms (contact and booking)
1. A **visible label** above each field. The placeholder gives an example, never the label **[N6]**.
2. Required fields marked with text ("required"), not only an asterisk.
3. Correct `type`, `inputmode` and `autocomplete` (`name`, `email`, `tel`).
4. Validate on leaving the field and on submit. Show the message next to the field, linked with `aria-describedby`, with an icon and text **[N9]**.
5. After a failed submit, focus moves to the error summary, which lists each problem with a link to the field.
6. Success is confirmed in a `role="status"` region and **by email**, with what happens next **[N1]**.
7. Spam protection that does not harm accessibility: a hidden honeypot field and a submission limit. Avoid image CAPTCHAs.
8. A short privacy notice (LGPD) next to the button: which data, what for and for how long.

### 4.4 Meeting booking
1. Show the steps (Choose a time, Your details, Confirmation) and the current position.
2. State the **time zone** and duration before the choice.
3. Say clearly that the slot is a **request** and that ITERON will confirm or suggest another **[conceptual model, N1]**. Show a "Pending confirmation" state after submitting.
4. A fallback without the calendar tool: an email link for people who cannot use it.

### 4.5 Public events
- A chronological list of upcoming events with date, time, time zone, place (or "online") and a link. Do not depend on a grid calendar, which works poorly on mobile and with screen readers.
- **Empty state:** "No events scheduled right now. Follow our social channels." and a button to them.
- An "Add to my calendar" button.
- Readable dates ("Fri, March 12, 2:00 to 3:30 PM") marked with `<time datetime>`.

### 4.6 Cards, tables and others
- **Team and partner cards:** photo or logo, name, role, links. The whole card is clickable, with a single main link.
- **Tables:** only for tabular data, with `<th scope>`, a caption and a stacked version on mobile.
- **"Journey" timeline:** an ordered list (`<ol>`) with date, title and description. The graphic trajectory is a separate ornament.
- **Modals:** only when essential. Trap focus inside, close with `Esc`, return focus to the trigger.

### 4.7 System states
- **Loading:** a content skeleton or an indicator with text. No blank screens.
- **404 error:** explain what happened, suggest next steps and offer search or a link home.
- **Offline:** say so and keep the content already loaded.
- **Success:** confirm the action, not only change the color.

### 4.8 Performance (part of usability)
- Goal: LCP under 2.5 s and CLS under 0.1 on mobile over 4G.
- Prioritize static HTML. JavaScript only where there is interaction.

---

## 5. Social media and other channels

### 5.1 Common principles
- The same identity (colors, fonts, logo, tone) on every channel **[N4]**.
- Each post has **one** central idea and **one** desired action (learn, follow, visit the site, take part).
- All material is accessible from the start: contrast, alt text, captions and plain language.

### 5.2 Dimensions (verify, platforms change)

| Piece | Dimension | Note |
|---|---|---|
| Instagram feed and carousel | 1080 × 1350 px (4:5) | Uses more of the phone screen |
| Instagram stories and reels | 1080 × 1920 px (9:16) | Leave about 250 px free at the top and bottom (platform interface) |
| Instagram avatar | 320 × 320 px | Shown as a circle, with 15% margin |
| LinkedIn post image | 1200 × 627 px or 1080 × 1080 px | – |
| LinkedIn page cover | 1128 × 191 px | Small text disappears on narrow screens. Use only the logo and a short phrase |

### 5.3 Graphic layout (1080 px width basis)
- **Margins:** 86 px (8%) on all sides.
- **Background:** `#0B0B0C` or `#18181B`. Yellow for emphasis.
- **Title:** Space Grotesk 700, at least 64 px, up to 12 words.
- **Supporting text:** Inter 400, at least 36 px, up to 30 words per screen.
- **Logo:** bottom right or top left corner, respecting clear space.
- **Carousel:** one idea per slide, a progress indicator (1/6), the first slide with the promise, the last with the action. Reading order must be obvious.
- **Text over photos:** a dark overlay that guarantees 4.5:1.
- **Never** use yellow text on a light background, or text inside an image as the only way to communicate something important.

### 5.4 Captions (Instagram and LinkedIn)
1. **First line:** the main message. It is what shows before "see more" (about 125 characters on Instagram and 140 to 210 on LinkedIn).
2. **Body:** short paragraphs, one blank line between them.
3. **Call to action:** just one ("Learn about the project at [link]").
4. **Hashtags:** 3 to 5, at the end.
5. **Alt text** filled in on the platform for each image.
6. **Language:** Portuguese by default. When there is an English version, it follows a separator line labeled "EN".
7. **Mentions:** whenever a partner or person is involved, tag their profile, with permission.

### 5.5 Video
- Burned-in captions or a caption file, with adequate contrast.
- The first 3 s make the topic clear. No important information only in the audio.
- Close with the logo and a call to action.

### 5.6 Presentations, documents and email
- **Slides:** dark or light background depending on context, at least 24 pt, one idea per slide, the logo on the first slide and a discreet footer.
- **Technical documents and reports:** white background, black text, `brand-text` or black for emphasis. Cover with the black logo.
- **Email:** simple layout with a logo header, maximum width 600 px, a 44 px tall button, plain-text version. Signature with name, role, ITERON and the site link.
- **One-color printing:** use the black logo.

---

## 6. Governance, verification and open items

### 6.1 Ownership and versioning
- **Guide owner:** to be defined (6.3).
- **Version:** `MAJOR.MINOR.PATCH`. A color or logo change is major. A new component is minor. A text fix is a patch.
- **How to propose a change:** open an issue or pull request in the repository with the problem, the proposal and the HCI justification (which principle supports it).
- **Change log** at the end of this document.

### 6.2 Verification before publishing

**Checklist for any piece**
- [ ] Logo in the correct version, with clear space and unaltered.
- [ ] Text contrast of at least 4.5:1 (3:1 if large), checked with a contrast checker.
- [ ] Font from the guide's families and sizes at the minimums.
- [ ] Plain language, technical terms explained, name spelled "ITERON".
- [ ] Alt text, captions or transcript present.
- [ ] One idea and one action.
- [ ] Information reviewed (dates, names, numbers, sources).
- [ ] Permission for images and for mentioning people and partners.

**Additional checklist for website pages**
- [ ] Fully navigable by keyboard alone, with focus always visible.
- [ ] Correct heading order, `lang` declared, skip link present.
- [ ] 200% zoom and 320 px width without loss of content.
- [ ] `prefers-reduced-motion` and `prefers-color-scheme` respected.
- [ ] Tested with a screen reader (NVDA or VoiceOver) on the main flows.
- [ ] Automated check (axe or Lighthouse) with no serious issues.
- [ ] Equivalent pages in PT and EN, with `hreflang` configured.
- [ ] Form tested with valid and invalid data.

**Recommended evaluations (low cost)**
- **Heuristic evaluation** using Nielsen's list (1.2) by 2 to 3 people, at every significant version.
- **5-second test:** show the home page for 5 s and ask "what is this project and what can I do here?".
- **Usability test** with 5 people from the audience (student, professor, sponsor) on the tasks "understand the project", "book a meeting" and "find the next event".

### 6.3 Open items and decisions

| # | Item | Status |
|---|---|---|
| 1 | Confirm priority audiences and brand personality | To confirm |
| 2 | Official spelling of the name (ITERON) and the LinkedIn name | Proposed |
| 3 | Approve the generated SVGs and the horizontal lockup. Locate the original vector file, if one exists | Generated, to validate |
| 4 | Stray marks in the corners of `Logo_Transparencia.png` | Checked: no pixels outside the symbol. The mark I saw was a viewer artifact |
| 5 | Validate logo clear space and minimum sizes | Proposed |
| 6 | Validate the type pair (Space Grotesk and Inter) | Proposed |
| 7 | Supporting palette for charts | To define |
| 8 | Check the Instagram post images against this guide | Awaiting screenshots |
| 9 | Source for the claim "first in Brazil" | To verify |
| 10 | Guide owner and decision channel | To define |
| 11 | Confirm platform dimensions, which change often | To verify |

### 6.4 Change log
- **0.1 (draft):** first version based on the official logos and the LinkedIn texts.
